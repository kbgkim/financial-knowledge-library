---
series: "금융상품 평가와 리스크 관리 실무 시리즈 · V07"
volume_short: "V07 금융 전산 및 위험관리 실무"
volume_full: "V07 금융 전산 및 위험관리 실무 (Financial Computing & Risk Operations)"
chapter_id: "CH04"
chapter_num: "CHAPTER 04"
title: "금리 커브·멀티커브·담보부 평가"
title_en: "Multi-Curve Interest Rate Pricing and Collateralized Discounting"
academy_ref: "C07-L04"
version: "v0.2.1"
date: "2026-12-30"
key_question: "변동금리 이자율스왑(IRS) 평가에서 왜 단일 커브 체계를 버리고 전망(Projection) 커브와 할인(Discount) 커브를 별도 ID로 분리해야 하며, 확정 Fixing과 Projection·Discount·Market Quote Bump는 어떻게 다르게 동작하는가?"
audience: "금리 파생상품 평가 엔진 개발자, 커브·시장데이터 운영 담당자, 금리 리스크 실무자"
prerequisites: "V01 CH06(Spot/Forward/Par), V02 CH06(커브 민감도), CH02(일정·Day Count)"
objectives:
  - 전망(Projection) 커브와 할인(Discount) 커브의 역할을 분리하고 담보부(CSA) vs 비담보 거래의 할인 정책 차이를 설명한다.
  - 가상 반기 2회 스왑의 변동·고정 PV, Par Swap Rate(4.492228%), 확정 첫 Fixing 대체(4,237,000원)를 단계별로 계산하고 검산한다.
  - Projection Bump(+9,650원 vs 고정 시 +4,750원), Discount DF Bump, Market Quote Bump(부트스트래핑 수반)의 차이와 커브 데이터 계약을 설계한다.
---

## 4.1 업무 질문: 왜 평가 엔진은 커브 ID를 두 개 이상 요구하는가

과거 단일 커브(Single-Curve) 시대에는 하나의 무위험 할인계수 곡선(Discount Curve)만으로 미래 변동금리의 선도금리(`F_i`)를 추정하고 동시에 모든 현금흐름을 현재가치로 할인했다. 그러나 2008년 글로벌 금융위기 이후 은행 간 신용·유동성 스프레드(Tenor Basis: 3M vs 6M 등)가 확대되고, 장외파생상품의 일별 담보 정산(Credit Support Annex, CSA)이 보편화되면서 단일 커브 가정은 시장 가격을 설명할 수 없게 되었다.

현대 금리 평가 전산에서는 반드시 **두 종류의 커브 ID**를 독립된 데이터 계약으로 관리한다.

1. **전망 커브 (Projection / Forwarding Curve)**: 변동금리 레그(Floating Leg)의 미확정 미래 Fixing 금리(`F_i`)를 산출하는 기준 곡선(예: KRW CD 91일, USD SOFR 3M, EUR EURIBOR 6M).
2. **할인 커브 (Discounting Curve)**: 변동·고정 양 레그의 현금흐름을 평가일 현재가치로 할인하는 곡선(`DF_disc`).
   - **담보부 거래(Collateralized)**: CSA 약정에 명시된 담보 통화와 담보 이자율(예: 익일물 지표금리 `OIS`)에 부합하는 할인 커브를 선택한다. 단, 모든 담보부 거래에 단일 `OIS` 커브를 기계적으로 일괄 적용해서는 안 되며, 다통화 담보(Cheapest-to-Deliver)나 비표준 이자 약정을 계약별로 확인해야 한다.
   - **비담보 거래(Uncollateralized)**: 기관 평가 정책에 따른 할인 커브와 거래상대방 신용·조달 가치조정(`CVA/FVA`, 제5장)을 분리 검토한다.
   - **베이시스(Basis) 변동성**: 서로 다른 기준금리·만기 구간 간 베이시스는 고정 상수가 아니라 독립적인 시장 위험요인이다.

![그림 4.1 멀티커브 구조 및 담보부 평가](assets/fig4-1.svg)

---

## 4.2 커브 데이터 계약과 멀티커브 스왑 평가 산식

평가 엔진이 커브 서버(Curve Engine)로부터 인계받는 커브 객체는 단순 `(만기, 금리)` 배열이 아니라 다음 메타데이터를 포함해야 한다.

| 커브 속성 | 역할 | 누락·불일치 시 사고 |
|---|---|---|
| `curve_id` / `curve_role` | 고유 식별자 및 역할(`PROJECTION` vs `DISCOUNT`) | 전망·할인 커브 혼용으로 Basis Risk 소실 |
| `currency` / `index_tenor` | 기준 통화 및 지표 테너(3M, 6M, OIS) | 3M 스왑에 6M 전망 커브 오매핑 |
| `as_of_date` / `snapshot_hash` | 시장 기준일 및 입력 호가 스냅샷 해시 | 과거 평가 재현 불가 |
| `interpolation` / `extrapolation` | 보간(Log-Linear DF, Cubic Spline 등) 및 외삽 규약 | 장기 만기 외삽 발산 또는 음의 선도금리 발생 |
| `day_count` / `compounding` | 커브 내부 연분수 및 복리 규약 | 커브 연분수와 상품 발생 연분수 혼동 |

### 멀티커브 이자율스왑(IRS) 평가 산식

고정 레그와 변동 레그의 발생 기간이 동일하고 원금 교환이 없는 단일 통화 이자율스왑(Plain Vanilla IRS)에서, 전망 커브의 의사 할인계수(Projection Pseudo-DF) `P_p(t)`와 할인 커브의 할인계수 `D_i = DF_disc(t_pay,i)`를 분리한 평가식은 다음과 같다.

```text
F_i           = (P_p(t_{i-1}) / P_p(t_i) - 1) / alpha_i
PV_float      = sum_{i=1}^{n} N * alpha_i * (F_i + s) * D_i
PV_fixed      = sum_{i=1}^{n} N * alpha_i * K * D_i
PV_recv_float = PV_float - PV_fixed
Annuity (A)   = sum_{i=1}^{n} N * alpha_i * D_i
Par_K (K*)    = PV_float / Annuity
```

```latex eq="4.1"
F_i = \frac{P_p(t_{i-1})/P_p(t_i) - 1}{\alpha_i}, \qquad K_* = \frac{\sum_{i=1}^{n} \alpha_i (F_i + s) D_i}{\sum_{i=1}^{n} \alpha_i D_i}
```

- **변수·단위·부호·정의역**:
  - `N > 0`: 명목원금(통화 단위), `α_i > 0`: `i`번째 이자 발생 연분수(무차원).
  - `F_i`: 전망 커브에서 도출된 `i`구간 단순 선도금리(연율 소수), `s`: 계약 스프레드(소수), `K`: 약정 고정금리(소수).
  - `D_i > 0`: 지급일 `t_pay,i`에 대응하는 할인 커브의 할인계수(무차원).
  - `PV_recv_float > 0`이면 변동 수취·고정 지급 포지션의 평가이익, 음수이면 평가손실이다.
- **확정 Fixing 우선 원칙 및 OIS 복리 경계**:
  - 이미 `fixing_date ≤ as_of_date`인 과거 확정 구간은 전망 커브의 `F_i`를 사용하지 않고 **확정 Fixing 테이블의 실제 고시 금리**를 대입한다(누락 시 `MISSING_FIXING` 차단).
  - `OIS` 기반 일별 복리(Compounded RFR) 스왑은 영업일별 익일물 금리, `Lookback`, `Lockout`, `Observation Shift` 규약을 별도 구현해야 하며, 위 단순 선도금리 예제로 대체할 수 없다.
  - 원금 교환이 수반되는 **통화스왑(Cross-Currency Swap, CCS)**은 FX Basis와 이종 통화 할인 커브가 추가로 필요하므로 본 단일 통화 사례의 적용 범위 밖이다.

---

## 4.3 재현 가능한 수치 사례: 반기 2회 단일 통화 스왑 평가

*계약 및 시장 조건*: 명목원금 `N = 100,000,000원`, 반기 2회 지급(`α₁ = α₂ = 0.5`), 약정 고정금리 `K = 4.5%`(`0.045`), 스프레드 `s = 0`, 전망 커브 선도금리 **`F₁ = 4.0%`, `F₂ = 5.0%`**, 할인 커브 할인계수 **`D₁ = 0.98`, `D₂ = 0.95`**.

### 단계별 현금흐름 및 현재가치 계산

| 회차 | 연분수 `α` | 할인계수 `D_i` | 변동 쿠폰(원) | **변동 PV**(원) | 고정 쿠폰(원) | **고정 PV**(원) | 순 PV (Receive Float) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1회 (`F₁=4.0%`) | `0.5` | `0.98` | `2,000,000` | **`1,960,000`** | `2,250,000` | **`2,205,000`** | `−245,000` |
| 2회 (`F₂=5.0%`) | `0.5` | `0.95` | `2,500,000` | **`2,375,000`** | `2,250,000` | **`2,137,500`** | `+237,500` |
| **합계** | — | — | `4,500,000` | **`4,335,000`** | `4,500,000` | **`4,342,500`** | **`−7,500`** |

1. **스왑 순 PV (Receive Float)**: `4,335,000 − 4,342,500` = **`−7,500원`**.
2. **연금계수(Annuity)**: `A = 100,000,000 × 0.5 × (0.98 + 0.95)` = **`96,500,000원`**.
3. **공정 고정금리 (Par Swap Rate, `K*`)**: `K* = 4,335,000 / 96,500,000 = 867 / 19,300` ≈ **`4.492228%`**.
   - **검산**: `(K* − K) × A = (4.49222798% − 4.50000000%) × 96,500,000 = −0.00777202% × 96,500,000 = −7,500.00원 ✓`.
4. **확정 1회차 Fixing (`3.8%`) 적용 시나리오**:
   - 1회차 Fixing이 `3.8%`로 이미 확정되었다면, 1회 변동 쿠폰 = `100,000,000 × 0.5 × 0.038 = 1,900,000원`, 1회 변동 PV = `1,900,000 × 0.98 = 1,862,000원`.
   - 변동 PV 합계 = `1,862,000 + 2,375,000` = **`4,237,000원`** (미확정 대비 `−98,000원`).
   - 스왑 순 PV = `4,237,000 − 4,342,500` = **`−105,500원`**.

![그림 4.2 가상 반기 스왑 현금흐름·PV 비교](assets/fig4-2.svg)

---

## 4.4 3종 커브 민감도(Bump) 구분 및 평가 의사코드

멀티커브 환경에서 "금리 `+1bp` 민감도(DV01)"라고만 부르면 **어느 커브를 어떻게 충격했는지**가 모호해진다. 실무에서는 다음 3가지 Bump 방식을 명확히 분리하고 대사한다.

| 민감도 방식 | 조작 대상 및 메커니즘 | 위 반기 스왑 `+1bp` 결과 및 특징 |
|---|---|---|
| **1. Projection Node Bump** | 전망 커브 선도금리 노드만 `+1bp` (`D_i` 고정) | 미확정 시: `1억 × 0.5 × 0.0001 × (0.98 + 0.95) = +9,650원`<br>1회 확정 시: 2회차만 영향 → `1억 × 0.5 × 0.0001 × 0.95 = +4,750원` |
| **2. Discount DF Bump** | 할인계수(`D_i`)만 독립 충격 (`F_i` 고정) | 각 회차 순현금흐름 부호(`−245k`, `+237.5k`)에 따라 상쇄·상이한 방향 발생 |
| **3. Market Quote Bump** | 원천 시장 호가(예금·선물·스왑) `+1bp` 충격 후 **커브 재구축(Bootstrapping)** | 부트스트래핑 `Jacobian`을 통해 전망·할인 노드가 연쇄 이동하므로 단순 노드 Bump와 다름 |

![그림 4.3 Projection Bump vs Discount Bump vs Market Quote Bump](assets/fig4-3.svg)

```text
function price_multicurve_irs(swap, proj_curve, disc_curve, fixing_store, as_of_date):
    if proj_curve.id == disc_curve.id and swap.requires_dual_curve:
        log_warning("SINGLE_CURVE_FALLBACK_DETECTED")
    pv_float, pv_fixed, annuity = 0, 0, 0
    for leg in swap.periods:
        if leg.pay_date <= as_of_date:
            continue  # 이미 지급 완료된 과거 현금흐름 제외
        df_d = disc_curve.df(leg.pay_date)
        if not (is_finite(df_d) and df_d > 0):
            return { status: "DOMAIN_VIOLATION", reason: "INVALID_DISCOUNT_FACTOR" }
        if leg.fixing_date <= as_of_date:
            rate_flt = fixing_store.get(swap.index_id, leg.fixing_date)
            if rate_flt is None:
                return { status: "MISSING_FIXING", reason: leg.fixing_date }
        else:
            rate_flt = proj_curve.forward(leg.accr_start, leg.accr_end, swap.dc_float)
        pv_float += swap.notional * leg.alpha_flt * (rate_flt + swap.spread) * df_d
        pv_fixed += swap.notional * leg.alpha_fix * swap.fixed_rate * df_d
        annuity  += swap.notional * leg.alpha_fix * df_d
    par_k = pv_float / annuity if annuity > 0 else None
    return { status: "OK", pv_float, pv_fixed, pv_swap: pv_float - pv_fixed, par_k }
```

---

## 4.5 구현 전 필수 확인 체크리스트

커브·스왑 평가 모듈을 신규 상품에 연결하기 전 다음 8개 항목을 사전 확정한다.
1. 상품 `quote convention`(예금 단리, 선물 볼록성 조정, 스왑 고정/변동 주기·Day Count).
2. `fixing calendar`, `payment calendar`, `payment lag` 및 이미 지급된 현금흐름 제외 기준.
3. 커브 구축 입력 상품 구성 및 보간(Interpolation)·외삽(Extrapolation) 규약.
4. 담보 약정(CSA) 통화·이자율과 할인 커브 ID 매핑 정책.
5. 전망 커브 ID와 할인 커브 ID의 독립 버전 관리 및 스냅샷 해시 일치.
6. 전체 재평가(Full Revaluation) 결과와 Projection/Discount/Quote 민감도 합계 대사.

---

## 4.6 연습문제 및 해설

1. **[확정 Fixing]** 4.3절 반기 스왑에서 1회차 변동금리가 **`4.2%`**로 이미 확정되었다면, 변동 레그 PV 합계와 스왑 순 PV(Receive Float)를 계산하라.
2. **[확정 구간 민감도]** 1회차 변동금리가 이미 확정된 상태에서 **전망 커브 두 노드**를 모두 `+1bp` 올렸다(`D_i` 고정). 스왑 PV 변화량은 `+9,650원`인가, `+4,750원`인가? 이유를 설명하라.
3. **[커브 분리 필요성]** "할인계수 `D₁=0.98, D₂=0.95`가 고정이면 전망 커브를 별도 관리하지 않고 할인 커브 하나에서 선도금리를 뽑아도 위험 관리에 문제없다"는 주장의 오류를 지적하라.
4. **[Par Rate 검산]** 4.3절 스왑에서 고정금리 `K`를 `4.492228%`로 약정했을 때 스왑 순 PV가 `0원`이 되는 이유를 Annuity 식과 연결해 설명하라.
5. **[지급 완료 현금흐름]** 평가일(`as_of_date`)이 1회차 지급일 다음 날로 넘어갔는데, 평가 루프가 `pay_date ≤ as_of_date` 필터를 누락해 1회차 현금흐름을 계속 할인 합산했다. 어떤 평가·대사 오류가 발생하는가?
6. **[Bump 방식 차이]** 시장 스왑 호가(Market Quote)에 `+1bp`를 주어 커브를 재구축한 민감도와, 이미 구축된 전망 노드에만 `+1bp`를 더한 민감도가 일치하지 않는 이유를 설명하라.

### 해설
1. 1회 변동 쿠폰 = `100,000,000 × 0.5 × 0.042 = 2,100,000원`, 1회 PV = `2,100,000 × 0.98 = 2,058,000원`. 변동 PV 합계 = `2,058,000 + 2,375,000` = **`4,433,000원`**. 순 PV = `4,433,000 − 4,342,500` = **`+90,500원`**.
2. **`+4,750원`**이다. 1회차 금리는 이미 확정되어 전망 커브 변동의 영향을 받지 않으므로, 미확정된 2회차(`D₂ = 0.95`)만 `+1bp` 영향을 받는다(`1억 × 0.5 × 0.0001 × 0.95 = +4,750원`).
3. 단일 커브로 강제하면 변동금리 지표(CD/EURIBOR 등)와 담보 할인금리(OIS) 사이의 **Tenor/CSA Basis Risk**가 완전히 사라져, 실제 시장에서 발생하는 베이시스 손익을 측정하거나 헤지할 수 없다.
4. `PV_swap = PV_float − K × A = (K* − K) × A`이므로, `K = K*`이면 이론상 변동 레그 PV와 고정 레그 PV가 정확히 상쇄되어 개시 시점 가치가 `0원`이 된다.
5. 이미 현금 계좌로 입금(또는 출금)된 쿠폰이 평가액(PV)에 중복 잔존하여 **현금 원장과 평가 원장 간 이중 계상(Double Counting)** 대사 불일치가 발생한다.
6. Market Quote Bump는 예금·선물·스왑 호가에서 부트스트래핑을 다시 수행하므로, 커브 구성 노드들이 `Jacobian` 변환을 통해 연쇄적으로 이동하며 할인 커브와 전망 커브 간 상호작용까지 반영되기 때문이다.

> [!SUMMARY] 제4장 핵심 요약 및 다음 학습 연결
> - 멀티커브 평가의 3대 핵심은 **Projection/Discount 커브 ID 분리**, **확정 Fixing 우선 적용(`MISSING_FIXING` 차단)**, **3종 Bump(Projection·Discount·Market Quote) 구분**이다.
> - **다음 장 연결**: 제5장 **거래상대방 신용위험과 CVA·PFE**에서 파생상품의 법적 상계집합(Netting Set), 담보 경감 7요소, 미래 노출 프로파일(`EE/EPE/PFE`), 단방향 `CVA`와 한계 PD 오류 차단을 다룬다.

> [!PRO] 원천 및 검증 상태
> - 주 원천: `교재 시리즈-practical-supplement-v1.0.zip` (`S03`, SHA-256 `4769ff8486bd...`) · `v07_data.py`
> - 적용 프로파일: 교재 **VP1** · Academy `C07-L04` Financial Lab **VP2** · 실제 CSA/OIS 부트스트래핑/시장 호가 검증 **`NOT_VERIFIED`**, 교육용 공개판.
