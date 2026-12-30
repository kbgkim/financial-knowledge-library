---
series: "금융상품 평가와 리스크 관리 실무 시리즈 · V07"
volume_short: "V07 금융 전산 및 위험관리 실무"
volume_full: "V07 금융 전산 및 위험관리 실무 (Financial Computing & Risk Operations)"
chapter_id: "CH03"
chapter_num: "CHAPTER 03"
title: "시장 데이터 및 위험 데이터 관리"
title_en: "Market Data, Risk Scenarios and Quality Governance"
academy_ref: "C07-L03"
version: "v0.2.1"
date: "2026-12-30"
key_question: "과거 시나리오 1,000개 중 20개가 시장 데이터 누락으로 빠졌을 때 나머지 980개로 VaR/ES를 조용히 계산하면 어떤 꼬리 편향이 생기며, 백테스트의 '통계적 비기각'은 왜 곧 '운영 승인'이 아닌가?"
audience: "리스크 데이터 엔지니어, Historical Simulation/VaR 배치 개발자, 모델 리스크 관리 실무자"
prerequisites: "V04(VaR/ES·백테스트), CH01(데이터 계약·실패 격리)"
objectives:
  - 위험요인 시계열의 필수 메타데이터와 자산군별 충격 좌표(단순·로그 수익률 vs 금리 bp 절대 변화)를 구분한다.
  - 결측 0 채움 금지, 품질 플래그(MISSING/STALE/OUTLIER/DUPLICATE), 시나리오 실패 격리(1,000→980) 및 미래 정보 누수 차단 절차를 설계한다.
  - 경험적 VaR/ES의 일반화 역함수와 분위수 적분(70% VaR=3, ES=23/3)을 엄격 초과 평균과 구별해 계산하고, 백테스트와 운영 승인의 경계를 설명한다.
---

## 3.1 업무 질문: Garbage In, Risk Out — 무음 왜곡의 위험

아무리 정교한 다중 커브 평가 엔진과 몬테카를로 시뮬레이터를 구축해도, 입력되는 시장 데이터와 과거 위험요인 시계열의 품질이 무너지면 산출된 VaR와 ES는 의사결정을 오도한다. 실무에서 진짜 위험한 장애는 프로그램이 오류를 내고 멈추는(Crash) 상황이 아니라, **누락된 시장 데이터를 `0` 변화로 채우거나 역산이 실패한 위기 시나리오를 조용히 버린 채 `OK`로 보고하는 무음 왜곡(Silent Distortion)**이다.

![그림 3.1 위험요인 데이터 품질 게이트 및 결측·실패 격리 흐름](assets/fig3-1.svg)

---

## 3.2 위험요인 메타데이터 스키마와 충격 좌표 규율

시장 데이터 허브(Market Data Hub)에서 리스크 엔진으로 전달되는 모든 위험요인 레코드는 가격 숫자 외에 다음 8대 메타데이터를 보존해야 한다.

| 메타데이터 필드 | 역할 및 관리 기준 | 누락·혼동 시 대표 사고 |
|---|---|---|
| `vendor_instrument_key` | 원천 벤더·종목·테너 고유 키 | 유사 종목 오매핑, 커브 테너 뒤바뀜 |
| `observation_date` | 시장 관측 기준 영업일 | 교차 자산 휴일 불일치, 시나리오 정렬 오류 |
| `market_timestamp` | 호가 고시 시각 및 타임존(Cut-off) | 뉴욕 종가를 서울 당일에 섞는 미래 정보 누수 |
| `currency` / `quote_convention` | 통화 및 호가 단위(가격/수익률/bp/%) | `%p`와 `bp` 100배 오차, Clean/Dirty 혼동 |
| `raw_adjusted_flag` | 기업행사(분할·배당) 조정 여부 | `2:1` 액면분할을 `−50%` 폭락 시나리오로 오인 |
| `source` / `snapshot_hash` | 벤더 출처 및 스냅샷 해시 | 재실행 시 상이한 벤더 우선순위 적용 |
| `quality_flag` | `OK` / `MISSING` / `STALE` / `OUTLIER` / `DUPLICATE` | 정체(Stale) 가격의 변동성 과소 추정 은폐 |

### 자산군별 표준 충격 좌표와 수준·변화량 분리

위험요인의 **수준(Level)**과 **변화량(Shock)**을 절대 섞지 않으며, 자산군 특성에 맞는 충격 좌표를 고정한다.

```text
Equity simple return : r_simple = (P_t - P_{t-1}) / P_{t-1}
Equity log return    : r_log    = ln(P_t / P_{t-1})
Interest rate shock  : d_y_bp   = (y_t - y_{t-1}) * 10,000
```

| 자산군 / 위험요인 | 표준 충격 좌표 | 합성 수치 예시 | 혼동 금지 사항 |
|---|---|---|---|
| **주식 (Equity)** | 단순 상대수익률 또는 로그수익률 | `100 → 102`: 단순 **`+2.0000%`**, 로그 **`+1.980263%`** | 분할·배당 미조정 원시가격 직접 사용 금지 |
| **금리 (Rates)** | 절대 차이 (`bp` 또는 소수) | `4.0% → 4.1%`: **`+10bp` (`+0.001`)** | 수준(`4.1%`)과 변화량(`+0.1%p`), 상대 변화(`+2.5%`) 혼용 금지 |
| **환율 (FX)** | 호가 방향 고정 + 상대/로그 | `KRW/USD` 기준 방향 고정 | 역환율(`USD/KRW`)에 동일 충격 적용 금지 |
| **변동성 (Vol)** | 절대(`%p`/vol pt) vs 상대(`%`) | 상품별 설정 플래그 필수 | 소수(`0.02`) vs `%p`(`2`) 혼동, 음의 변동성 생성 주의 |

- **미래 정보 누수(Look-Ahead Bias) 차단**: 평가일(`as_of_date`)과 과거 관측일의 고시 시각·휴일 달력을 일치시킨다. 아직 마감되지 않은 당일 종가나 사후 수정된 지표를 과거 시나리오에 소급 주입하면 백테스트 성능이 인위적으로 부풀려진다.

---

## 3.3 결측·정체·이상치 및 시나리오 실패 처리 정책

Historical Simulation(HS) 배치는 현재 포지션과 현재 시장 수준(`M_0`)에 과거 `N`개 공동 관측일의 변화량 벡터(`ΔM_s`)를 적용해 재평가한 뒤, 손실 벡터 `L_s = V_base − V_shocked(s)`를 생성한다. 이때 다음 4대 품질 통제 게이트를 적용한다.

1. **결측 `0` 채움 금지**: 누락된 관측일을 "변화 `0`"으로 채우면 표본 변동성과 꼬리 손실이 인위적으로 축소된다. 교차 자산 휴일 보간이나 대체 시계열(Proxy)은 사전 승인된 정책과 명시적 플래그(`CARRIED`/`PROXY`)가 있을 때만 허용한다.
2. **4종 품질 플래그 계수**: 모든 위험요인별로 `MISSING`(결측), `STALE`(전일값 장기 반복 정체), `OUTLIER`(임계치 초과 이상치), `DUPLICATE`(동일 일자 중복 레코드) 건수를 별도 집계한다.
3. **표본 감소 및 꼬리 편향 점검**: 요청 시나리오 **`1,000개`** 중 **`20개`**가 누락되어 **`980개`**로 산출된 경우, 결과표에 유효 표본 수(`980/1,000`)를 명시하고 누락 일자가 **시장 급변일(위기 구간)에 집중되었는지**를 검사한다. 위기일 누락이 집중되어 있다면 계산 자체가 완료되어도 **`approval_status = HOLD`**로 보고 승인을 보류한다.
4. **시나리오 평가 실패 격리**: 특정 시나리오에서 충격 적용 후 변동성이 음수가 되거나 커브 부트스트래핑·IV 역산이 실패하면 해당 시나리오 ID와 실패 원인을 예외 로그에 기록한다. **임의 폐기나 음수 변동성 clipping(`max(σ, 0.001)`)을 무통보로 수행하지 않는다.**

```text
function run_historical_simulation(portfolio, base_mkt, scenarios, policy):
    v_base = price_portfolio(portfolio, base_mkt)
    if v_base.status != "OK":
        return { status: "BASE_VALUATION_FAILED", approval: "HOLD" }

    losses, failed_scenarios, quality_log = [], [], []
    for s in scenarios:
        decision = quality_gate(s, policy)
        quality_log.append((s.id, s.obs_date, s.quality_flag, decision.action,
                            s.shocks, decision.shocks, decision.reason))
        if decision.action in ("HOLD", "EXCLUDE"):
            failed_scenarios.append((s.id, s.obs_date, decision.reason))
            continue
        shocked_mkt = apply_coordinate_shocks(base_mkt, decision.shocks)
        if not validate_market_domain(shocked_mkt):  # 예: vol <= 0, DF <= 0
            failed_scenarios.append((s.id, s.obs_date, "DOMAIN_VIOLATION"))
            continue
        v_s = price_portfolio(portfolio, shocked_mkt)
        if v_s.status != "OK":
            failed_scenarios.append((s.id, s.obs_date, v_s.status))
            continue
        losses.append((s.id, s.obs_date, v_base.value - v_s.value))  # 손실 양수 규약 L = V0 - Vs

    n_req, n_ok = len(scenarios), len(losses)
    tail_bias = check_crisis_concentration(failed_scenarios, policy)
    approval = "HOLD" if (tail_bias or any_hold(quality_log) or n_ok < policy.min_valid_scenarios) else "READY_FOR_REVIEW"
    return { n_req, n_ok, n_fail: len(failed_scenarios), losses, failed_scenarios, approval,
             quality_log, flag_counts: counts_by_original_flag(quality_log) }

function quality_gate(s, policy):
    flag = s.quality_flag
    if flag == "OK":
        return ACCEPT(s.shocks)
    if flag == "DUPLICATE":
        return EXCLUDE("DUPLICATE") if policy.is_redundant(s) else HOLD("AMBIGUOUS_DUPLICATE")
    if flag == "OUTLIER" and policy.confirmed_market_observation(s):
        return ACCEPT(s.shocks, "CONFIRMED_STRESS_OBSERVATION")
    if flag in ("MISSING", "STALE", "OUTLIER"):
        substitute = policy.approved_substitute(s)
        if substitute is not None:
            return SUBSTITUTE(substitute.shocks, substitute.reason)  # CARRIED / PROXY
        return HOLD(flag)
    return HOLD("UNKNOWN_QUALITY_FLAG")
```

---

## 3.4 경험적 VaR 및 ES의 정확한 이산 경계 계산

유한 개의 시나리오 손실 벡터 `L_(1) ≤ L_(2) ≤ ... ≤ L_(n)`(동일 확률 `1/n`)에서 신뢰수준 `α ∈ (0, 1)`에 대한 경험적 `VaR`와 `ES`는 일반화 역분위수와 분위수 적분으로 정의된다.

```text
VaR_alpha = inf { x : F_hat(x) >= alpha } = L_( ceil(n * alpha) )
ES_alpha  = (1 / (1 - alpha)) * integral_{alpha}^{1} VaR_u(L) du
          = (1 / (1 - alpha)) * sum_{i=1}^{n} L_(i) * max(0, i/n - max(alpha, (i-1)/n))
```

```latex eq="3.1"
\mathrm{VaR}_\alpha = \inf\{x : \hat{F}(x) \ge \alpha\}, \qquad \mathrm{ES}_\alpha = \frac{1}{1-\alpha}\int_\alpha^1 \mathrm{VaR}_u(L)\,du
```

- **변수·단위·정의역**: `L_(i)`는 오름차순 정렬된 손실(`L = −PnL`, 통화 단위), `n ≥ 1`은 유효 시나리오 수, `α ∈ (0, 1)`은 신뢰수준(무차원).
- **핵심 경계 주의 (불연속점 및 동률 확률질량)**: 이산 분포에서는 `n·α`가 정수가 아니거나 경계에 동률(tie)이 존재할 때 **`ES_α`와 엄격 초과 평균 `E[L | L > VaR_α]`가 일치하지 않는다.** 또한 부동소수점 비교에서 `F(x) ≥ α − 1e-12` 같은 임의 허용오차를 쓰면 경계값이 한 칸 밀려 VaR/ES가 불연속적으로 점프할 수 있으므로, 유한 십진수 입력에서는 **정확 유리수 교차곱 비교**로 경계를 판정한다.

### 재현 가능한 수치 사례: 5개 합성 손실 벡터의 70% VaR / ES

동일 확률(`1/5 = 0.20`)을 갖는 합성 손실 벡터 **`L = [−2, 0, 1, 3, 10]`** (단위: 억 원), 신뢰수준 **`α = 0.70`**에서 단계별 계산은 다음과 같다.

| 정렬 순번 `i` | 손실 `L_(i)` | 누적 확률 구간 `[(i−1)/5, i/5]` | 꼬리 `[0.70, 1.00]` 겹침 질량 `w_i` | 기여액 `w_i × L_(i)` |
|---:|---:|---|---:|---:|
| `1` | `−2` | `[0.00, 0.20]` | `0.00` | `0.00` |
| `2` | `0` | `[0.20, 0.40]` | `0.00` | `0.00` |
| `3` | `1` | `[0.40, 0.60]` | `0.00` | `0.00` |
| `4` | **`3`** | `[0.60, 0.80]` | **`0.10`** (`0.80 − 0.70`) | **`0.30`** |
| `5` | **`10`** | `[0.80, 1.00]` | **`0.20`** (`1.00 − 0.80`) | **`2.00`** |
| **합계** | — | 총 꼬리 확률 `1 − α = 0.30` | **`0.30`** | **`2.30`** |

- **`VaR_0.70`**: `⌈0.70 × 5⌉ = ⌈3.5⌉ = 4번째` 값 → **`3.0000억 원`**.
- **정확 `ES_0.70`**: `2.30 / 0.30 = 23/3` ≈ **`7.666667억 원`**.
- **대표 오류 (엄격 초과 `L > VaR`만 평균)**: `L = 10` 하나만 취해 `10.0000억 원`으로 계산하면 경계 확률질량 `10%`가 누락되어 **`+2.3333억 원` 과대 오차**가 발생한다.
- **실무 확장**: 실제 `97.5% ES`(`250일` 표본)에서는 꼬리 표본이 `250 × 0.025 = 6.25개`에 불과하므로, 점추정치뿐 아니라 꼬리 표본 수와 추정 불확실성(신뢰구간)을 함께 보고해야 한다.

![그림 3.2 합성 손실 분포 70% 경험적 VaR vs ES](assets/fig3-2.svg)

---

## 3.5 백테스트, 일별 품질 보고 및 거버넌스 참고 원칙

전일 예측 `VaR`와 당일 실현 손실(`L = −PnL`)을 대조하는 백테스트(Backtesting)는 단순 초과 횟수 세기가 아니다.

1. **비교 기준 정합**: 예측과 실현의 **포지션 고정 여부(가상손익 HPL vs 실제손익 APL)**, **보유기간(1일 vs 10일)**, **표시 통화**, **손실 부호(`L = −PnL`)**를 일치시켜야 한다.
2. **통계적 비기각 ≠ 운영 승인**: 예를 들어 `250영업일` 중 **`8회` 초과**(초과율 **`3.20%`**)가 관측되었다고 하자. 이 숫자 하나만으로 모형 적합성을 판정할 수 없으며, ① 무조건부 커버리지(`LR_uc`: 초과 횟수), ② 독립성(`LR_ind`: 초과 군집 여부 — 단, `k=0` 또는 `k=n`에서는 `NOT_IDENTIFIABLE`), ③ `ES` 꼬리 손실 크기 검정을 분리 검토해야 한다. 통계 검정에서 기각되지 않았더라도 표본 누락·가격 정체·매핑 오류가 있다면 운영 승인을 내릴 수 없다.
3. **일별 리스크 품질 보고 필수 항목**: 기준 평가금액(`V_base`), 요청·성공·실패 시나리오 수, 위험요인별 품질 플래그(`MISSING/STALE/OUTLIER/DUPLICATE`), `VaR/ES` 및 모델·스냅샷 버전, 예외 시나리오 목록.
4. **거버넌스 참고 원칙**: `BCBS 239`의 **정확성·완전성·적시성·추적성**은 리스크 데이터 집계 체계 설계에 유용한 국제 참고 원칙이다. 다만 이를 국내 증권사에 직접 법적 강제되는 규정으로 단정하지 않으며, 실제 감독 기준은 법인별 적용 법규를 별도 확인한다.

![그림 3.3 백테스트와 운영 승인의 분리](assets/fig3-3.svg)

---

## 3.6 연습문제 및 해설

1. **[충격 좌표]** 주가가 `100 → 102`로 상승했을 때 단순 수익률과 로그 수익률을 소수 4자리(`%`)로 구하고, 금리 `4.0% → 4.1%`를 절대 변화(`bp` 및 소수)로 표현하라.
2. **[경계 ES 계산]** 동일 확률 합성 손실 벡터 `[−2, 0, 1, 3, 10]`에서 신뢰수준 **`α = 0.65`**일 때 `VaR_0.65`, 정확 `ES_0.65`, 그리고 엄격 초과 평균(`L > VaR`)의 차이를 계산하라.
3. **[꼬리 편향]** 과거 시나리오 `1,000개` 중 `20개`가 누락되어 `980개`로 VaR/ES를 산출했다. 누락된 20일이 모두 과거 시장 급락일(위기 구간)로 확인되었다면, 계산이 정상 완료되었으므로 보고를 승인해도 되는가?
4. **[정체 가격]** 특정 비유동 채권의 시장 호가가 15영업일 연속 동일 값으로 들어왔고 데이터 허브가 이를 `OK`로 전달했다. 이 `STALE` 데이터가 Historical Simulation VaR에 미치는 왜곡 방향은?
5. **[백테스트 예외]** 250일 백테스트에서 초과 횟수가 `k = 0`회였다. 이때 조건부 독립성 검정(`LR_ind`)을 자동 `PASS`로 처리하는 것이 왜 잘못되었으며 어떤 상태 코드를 부여해야 하는가?
6. **[전산 버그 진단]** Historical Simulation 코드에서 `if vol_shocked <= 0: vol_shocked = 0.001`로 조용히 clipping한 뒤 정상 시나리오로 합산했다. 이 구현의 문제점과 올바른 처리 절차를 제시하라.

### 해설
1. 단순 수익률 = `(102−100)/100 = +2.0000%`, 로그 수익률 = `ln(1.02) = +1.9803%`(차이 `0.0197%p`). 금리 절대 변화 = **`+10bp` (`+0.001`)**.
2. `⌈0.65 × 5⌉ = ⌈3.25⌉ = 4` → `VaR_0.65 = 3`. 최악 `35%` 꼬리 = `L=3`(`0.80−0.65 = 15%`) + `L=10`(`20%`) → 정확 **`ES_0.65 = (0.15×3 + 0.20×10)/0.35 = 2.45/0.35 = 7.0000`**. 엄격 초과 평균은 `10.0000`으로 **`+3.0000` 과대 오차**가 발생한다.
3. **승인 불가(`HOLD`)**. 위기 구간 집중 누락은 심각한 꼬리 과소평가 편향(Truncation Bias)을 유발하므로 원천 데이터 보완 및 리스크 책임자 검토 전까지 보고 승인을 보류해야 한다.
4. 수익률 변화가 15일간 `0`으로 기록되어 **변동성과 VaR/ES가 인위적으로 과소평가**된다. `STALE` 품질 플래그로 탐지해 별도 보고해야 한다.
5. `k = 0`이면 초과 후 다음 날 초과로 전이하는 관측 행이 존재하지 않아 독립성 통계량 `LR_ind`를 통계적으로 식별할 수 없다. 자동 `PASS`가 아니라 **`NOT_IDENTIFIABLE`**로 분리 표시하고, 독립적으로 유효한 `LR_uc` 결과만 유지해야 한다.
6. 도메인 위반(`vol ≤ 0`) 시나리오를 임의 clipping으로 숨기면 실제 꼬리 손실 분포가 왜곡되고 오류가 은폐된다. 해당 시나리오를 `DOMAIN_VIOLATION`으로 격리·기록하고, 대체 평가나 산출 중단 여부는 사전 승인된 운영 정책에 따라 처리해야 한다.

> [!SUMMARY] 제3장 핵심 요약 및 다음 학습 연결
> - 위험요인 메타데이터 보존, 자산군별 충격 좌표 고정, 결측 `0` 채움 금지, 실패 시나리오 격리, 정확 분위수 적분 `ES`와 백테스트·운영 승인 분리가 리스크 데이터 품질의 핵심이다.
> - **다음 장 연결**: 제4장 **금리 커브·멀티커브·담보부 평가**에서 전망(Projection) 커브와 할인(Discount) 커브를 분리한 스왑 평가, 확정 Fixing 우선 원칙 및 3종 커브 민감도를 다룬다.

> [!PRO] 원천 및 검증 상태
> - 주 원천: `교재 시리즈-practical-supplement-v1.0.zip` (`S02`, SHA-256 `4769ff8486bd...`) · `v07_data.py` (`Fraction` 정확 계산)
> - 적용 프로파일: 교재 **VP1** · Academy `C07-L03` Financial Lab **VP2** · 실제 생산 시계열/독립 시스템 대사 및 국내 감독 세부 **`NOT_VERIFIED`**, 교육용 공개판.
