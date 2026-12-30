---
series: 금융상품 평가와 리스크 관리 실무 시리즈 · VOLUME V05
volume_short: V05 금융 규제와 위험액 산출
volume_full: V05 금융 규제와 위험액 산출 — 국내 NCR에서 Basel III·FRTB 표준방법·내부모형법과 통합 전산 체계까지
chapter_num: CHAPTER 12
chapter_id: CH12
title: DRC와 RRAO
title_en: Default Risk Charge & Residual Risk Add-on
academy_ref: C05-L12 (V05 연계 후보)
date: 2026-12-29
version: v0.2.2
status: 교재 편집 기준 V05 CH12 2차 표적 보완판 (v0.2.2 · 교육용 공개판)
key_question: “부도로 인한 불연속 점프 손실(JTD)과 잔여위험(RRAO)은 SBM을 왜 대체할 수 없으며, HBR 무가중 분모 원칙과 RRAO 예외 판정 및 SA 통합 산출(`271.576690`)은 어떻게 작동하는가?”
audience: 은행 시장·신용리스크 실무자, FRTB SA 엔진 개발·검증 담당자
prerequisites: 제7장 FRTB SA 구조, 제11장 SBM 집계(`257.506690`), 채권 평가손익 개념을 전제한다.
objectives:
  - 비유동화 `JTD_long/short` 산식, 규제 `LGD`(100%/75%/25%), 만기 가중(3개월 하한~1년 상한)을 정확히 계산한다.
  - **위험가중치 적용 전** JTD로 계산하는 `HBR_b = L_b / (L_b + S_b)` 원칙과 `L_b + S_b = 0` 예외(`UNDEFINED`/정책 분리)를 설명한다.
  - 가상 기업 Bucket DRC(`3.57`)와 RRAO(`10.5`)를 재현하고, SBM(`257.506690`)과의 독립 산술 통합(`K_SA = 271.576690`, `RWA = 3,394.708624`)을 대사한다.
  - `exotic underlying(1%)`과 `other residual risk(0.1%)`의 적용 판정 및 상장·청산 적격 예외 차이를 구분한다.
---

# 제12장. DRC와 RRAO (Default Risk Charge & Residual Risk Add-on)

> **시리즈**: 금융상품 평가와 리스크 관리 실무 시리즈 · **V05** 「금융 규제와 위험액 산출」
> **장 ID**: `CH12` (연계 Academy 후보: `C05-L12`) · **판본**: `v0.2` (`교재 편집 기준` · `교육 참고자료 v1.1 M12` 기반 전문 보강) · **기준일**: 2026-12-29

---

## 12.1 규제 메타 명세 및 검증 한계

> [!WARN] 규제 원천 · 기준일 · 검증 한계 고지
> - **관할 / 적용 기관**: BCBS 국제 기준 → 관할별 은행 FRTB SA (국내 NCR·은행 신용 RWA와 별도)
> - **공식 원천 참조**: BIS `MAR20.3~4`, `MAR22.9~26` 및 `22.27` 이후(유동화 개요), `MAR23.1~8` (게시 `2020-03-27`, inforce 표시 `2023-01-01`)
> - **확인 기준일**: 연구 기준 `2026-12-28` / 제작 기준 `2026-12-29`
> - **검증 한계**: 유동화(non-CTP / CTP) DRC 상세 집계, 복수 외부등급 선택 규칙, 복합 RRAO 명목액 정의 및 SA 통합 예시(각각 독립된 교육용 입력 결합)는 실제 단일 포트폴리오 규제 인증 값이 아니다(**`NOT_VERIFIED`**).

---

## 12.2 도입 목적과 비유동화 DRC: Jump-to-Default(JTD)와 LGD

제8장의 `CSR`은 발행자 신용스프레드의 연속적 변동만 다룬다. 그러나 발행자가 갑자기 부도나면 채권 가격은 연속적으로 하락하지 않고 단숨에 회수가치 수준으로 추락(**Jump-to-Default, JTD**)한다. FRTB **DRC(Default Risk Charge)**는 이 불연속 부도 손실을 별도로 포착한다.

포지션 방향(Long/Short)은 “CDS 매수”나 “옵션 매수” 같은 상품 명칭이 아니라 **발행자 부도 시 손실이 발생하면 Long, 이득이 발생하면 Short**라는 경제적 손익 방향으로 판정한다(예: CDS 보호 매수는 부도 시 이득이므로 DRC `Short`!).

```text
PnL       = signed_bond_equivalent_mv - signed_notional
JTD_long  = MAX(LGD * N + PnL, 0)       (부도 시 손실 방향; 옵션 등 N=0 허용)
JTD_short = MIN(LGD * N + PnL, 0)       (부도 시 이득 방향; 옵션 등 N=0 허용)
```

```latex eq="12.1"
\mathrm{JTD}_{\mathrm{long}} = \max(\mathrm{LGD}\cdot N + \mathrm{PnL},\ 0), \qquad \mathrm{JTD}_{\mathrm{short}} = \min(\mathrm{LGD}\cdot N + \mathrm{PnL},\ 0)
```

> [!EQNOTE]
> - `PnL`: 액면 대비 누적 평가손익(`MV − N`). 이미 시장가격이 `100 → 95`로 떨어져 `−5`의 손실을 재무제표에 인식했다면, 부도 시 추가로 잃을 금액은 `75`가 아니라 `70`이다(`max(75 − 5, 0) = 70`, 즉 회수액 `25` 차감 `95 − 25 = 70`과 일치).
> - **옵션 등 `N = 0` 허용 (`MAR22.10–14`)**: 채권 콜옵션의 시장가치가 `5`이고 발행자 부도 시 옵션 가치가 `0`으로 소멸하는 경우 규제 명목 `N = 0`이 허용되며, 소멸한 시장가치 `5`를 그대로 `JTD_long = 5`로 인식한다(`N > 0`/`N < 0`으로 제한하면 옵션 JTD 전액이 누락된다).
> - **만기 가중(1년 미만, gross JTD 단계 적용)**: 잔존만기가 1년 미만이면 **동일 채무자 상계 이전의 gross JTD 단계**에서 `만기/1년`으로 비례 축소하되 **최소 하한 `3개월(0.25년)`**을 적용한다(`6개월 → 35`, `1개월 → 0.25 × 70 = 17.5`).

| 상품 분류 | 기본 규제 `LGD` | 가상 선순위 채권 (`N=100, MV=95`) |
|---|---:|---|
| 주식 및 비선순위 채무 | `100%` | 누적 `PnL = 95 − 100 = −5` (이미 인식된 손실) |
| **선순위 채무** | **`75%`** | **`JTD_long = max(75 − 5, 0) = 70`** |
| 적격 Covered Bond | `25%` | 만기 1년 미만 가중(3개월 하한): `6개월 → 35`, `1개월 → 17.5` |

![비유동화 DRC JTD 산정·만기가중·HBR 무가중 분모 파이프라인](assets/fig12-1.svg)

---

## 12.3 Bucket · HBR 무가중 분모 원칙 · 단계별 DRC 검산

비유동화는 **기업(Corporates) / 주권(Sovereigns) / 지방정부·지자체(Local Governments & Municipalities)** 3개 Bucket으로 나누며 **Bucket 간 헤지는 금지**된다. 동일 채무자 적격 상계 후, 서로 다른 채무자 간 헤지 인정 비율(**HBR: Hedge Benefit Ratio**)을 계산할 때 **반드시 위험가중치(`RW`) 적용 전 순 `JTD`**를 사용한다.

```text
L_b   = SUM(net_long_JTD)
S_b   = SUM(ABS(net_short_JTD))
HBR_b = L_b / (L_b + S_b)         (L_b + S_b > 0; 0일 때는 수학적 UNDEFINED, 정책상 DRC=0 분리)
DRC_b = MAX(0, SUM(RW * net_long_JTD) - HBR_b * SUM(RW * ABS(net_short_JTD)))
```

```latex eq="12.2"
\mathrm{HBR}_b = \frac{L_b}{L_b + S_b}, \qquad \mathrm{DRC}_b = \max\left(0,\ \sum_i RW_i \mathrm{JTD}_i^L - \mathrm{HBR}_b \sum_j RW_j |\mathrm{JTD}_j^S|\right)
```

- **MAR22.24 Table 2 기본 위험값**: `AAA 0.5%`, `AA 2%`, `A 3%`, `BBB 6%`, `BB 15%`, `B 30%`, `CCC 50%`, `Unrated 15%`, `Defaulted 100%`.

> [!EXAMPLE] 기업 Bucket DRC 단계별 검산 및 가중 분모 오류 비교 (교육용 합성)
> 동일 기업 Bucket(만기 1년 이상)에 순 Long `70`(`BBB 6%`), 순 Short `−30`(`A 3%`)이 있다고 하자.
> 1. **무가중 HBR (정답)**: `HBR = 70 / (70 + 30) = 0.7000`.
> 2. **가중 Long / Short**: 가중 Long = `70 × 0.06 = 4.20`, 가중 Short 절댓값 = `30 × 0.03 = 0.90`.
> 3. **인정 헤지 및 DRC**: `0.70 × 0.90 = 0.63` → **`DRC = max(0, 4.20 − 0.63) = 3.57`**.
> 4. **흔한 구현 오류 (가중 후 HBR)**: `4.2 / (4.2 + 0.9) = 0.823529`를 쓰면 `DRC = 4.20 − 0.741176 = 3.458824`로 `0.111176` 과소 산정된다.

![HBR 올바른 무가중 분모(0.70→3.57) vs 잘못된 가중 분모(0.8235→3.4588) 비교](assets/fig12-2.svg)

> [!CORE] 유동화 DRC는 비유동화 규칙과 별도이며, `L_b + S_b = 0`은 상태를 분리한다
> 1. **유동화 분리**: 유동화 non-CTP `JTD`에 다시 `LGD`를 곱하면 위험값과 중복 반영될 수 있으며(`MAR22.27`), CTP/non-CTP는 비유동화 `HBR` 공식을 그대로 적용하지 않는다.
> 2. **분모 0 분리 (교재 편집 기준)**: Bucket 내 익스포저가 없어 `L_b + S_b = 0`이면 `HBR_b`는 수학적으로 `UNDEFINED`다. 전산에서는 `HBR = UNDEFINED`와 운영 정책 결과 `DRC_b = 0`을 별도 필드로 기록한다.

---

## 12.4 RRAO 적용 판정과 FRTB SA 산술 통합

**RRAO(Residual Risk Add-on)**는 SBM과 DRC로 충분히 포착되지 않는 잔여위험에 대한 추가 자본이다. “장외 옵션이니까 무조건 RRAO”도 틀리고, “Smile risk나 큰 Gamma가 있다”는 사실만으로도 대상이 되지 않는다. **Eligibility Gate**에서 아래 두 범주와 예외 조건을 먼저 판정한 뒤 명목액에 가산율을 곱한다.

| 구분 | 가산율 | 대표 예시 | 상장·중앙청산 적격 시 면제? |
|---|---:|---|---|
| **Exotic Underlying** | **`1.0%`** (`× \|N\|`) | 기상, 장수(Longevity), 미래 실현변동성 등 표준 범위 밖 기초자산 | **아니오 (여전히 부과)** |
| **Other Residual Risk** | **`0.1%`** (`× \|N\|`) | 특정 경로의존성·상관위험 등 복잡 payoff | **예 (면제 예외 확인 필요)** |

*※ 정확히 일치하는 제3자 back-to-back 거래 예외는 별도 확인한다. 경제적 유사 헤지만으로 명목액을 상계하지 않는다.*

```text
RRAO = 1000 * 0.01 + 500 * 0.001 = 10.0 + 0.5 = 10.5
K_SA = 257.5066899341 (M11 SBM) + 3.57 (DRC) + 10.5 (RRAO) = 271.5766899341
RWA  = 12.5 * K_SA = 3,394.7086241764
```

![FRTB 표준방법(SA) 가상 구성 통합: SBM 257.51 + DRC 3.57 + RRAO 10.50](assets/fig12-3.svg)

> [!PRO] 실무 전산 통제: 동일 채무자 상계 키와 RRAO 예외 플래그
> - **채무자 키(`obligor_id`)와 선순위 조건 (`MAR22.19(1)`)**: 동일 채무자라도 **선순위(Senior) Short 노출은 후순위(Subordinated/Equity) Long 노출과 직접 상계할 수 없다**(예: 동일 채무자의 주식 Long `JTD = +70`과 선순위 채권 Short `JTD = −70`은 직접 상계 불가). 동일 순위이거나 후순위 Short가 선순위 Long을 상계하는 경우에만 `HBR` 이전에 적격 상계하며, 만기 가중(`MAR22.15–20`)은 gross JTD 단계에서 먼저 평가한다.
> - **RRAO 이력 플래그**: `is_exotic_underlying`, `is_other_residual`, `is_listed_or_ccp_cleared`, `is_exact_back_to_back` 4개 불리언 플래그를 분리 저장해 면제 적용 근거를 감사 가능하게 유지한다.

---

## 12.5 핵심 요약

> [!SUMMARY] 제12장 핵심 정리
> 1. **JTD 누적 손익 반영**: `max(LGD·N + PnL, 0)`으로 이미 가격에 반영된 부도 손실 중복을 방지하고 1년 미만 만기가중(3개월 하한)을 적용한다.
> 2. **HBR 무가중 분모**: `HBR`은 `RW` 적용 **전** `JTD`로 계산하며 `L_b + S_b = 0`은 수학적 `UNDEFINED`와 운영 정책(`DRC=0`)을 분리한다.
> 3. **RRAO 자격 분리**: Exotic(1%) vs Other(0.1%) 및 예외 조건을 명목액 곱셈 전에 별도 판정한다.

---

## 12.6 연습문제 및 해설

### Q1. [계산] 동일 기업 Bucket 순 Long `70`(`BBB 6%`), 순 Short `−30`(`A 3%`)일 때 `HBR`과 `DRC`는?
- **해설**: `HBR = 70/(70+30) = 0.7`, `DRC = max(0, 70×0.06 − 0.7×30×0.03) = 4.2 − 0.63 = 3.57`.

### Q2. [오류 식별] 가중치 적용 후 금액(`4.2`, `0.9`)으로 `HBR = 4.2 / 5.1 = 0.8235`를 계산했다. DRC가 얼마나 과소 산정되는가?
- **해설**: `4.2 − 0.823529×0.9 = 3.458824`로 정상 `3.57` 대비 약 `0.111176` 과소 산정된다.

### Q3. [예외 판정] 거래소 상장·중앙청산 적격인 기상(Weather) 파생상품은 RRAO에서 자동 면제되는가?
- **해설**: **아니다.** 상장·청산 적격 면제는 `Other Residual Risk`에 대한 예외이며, `Exotic Underlying(1%)`은 상장·청산 적격이어도 제외되지 않는다.

### Q4. [만기 가중] 선순위 채권의 만기 가중 전 `JTD_long = 70`이고 잔존만기가 `1개월`이다. 만기 가중 후 `JTD`는 얼마인가?
- **해설**: 1년 미만 만기 가중은 최소 하한 `3개월(0.25년)`을 적용하므로 `70 × (1/12)`가 아니라 `70 × 0.25 = 17.5`가 된다.

### Q5. [SA 통합] 위 사례의 `SBM = 257.506690`, `DRC = 3.57`, `RRAO = 10.50`을 통합할 때 `K_SA`와 `RWA_M`은?
- **해설**: 비상계 단순 합산이므로 `K_SA = 257.506690 + 3.57 + 10.50 = 271.576690`, `RWA_M = 12.5 × 271.576690 = 3,394.708624`이다.
