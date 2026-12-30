---
series: "금융상품 평가와 리스크 관리 실무 시리즈 · V07"
volume_short: "V07 금융 전산 및 위험관리 실무"
volume_full: "V07 금융 전산 및 위험관리 실무 (Financial Computing & Risk Operations)"
chapter_id: "CH01"
chapter_num: "CHAPTER 01"
title: "금융 전산 및 위험관리 업무 체계"
title_en: "Financial Computing and Risk Operations Architecture"
academy_ref: "C07-L01"
version: "v0.2.1"
date: "2026-12-30"
key_question: "V01~V06에서 학습한 평가·위험·자본 산식을 실제 금융기관의 일별 배치와 리스크 운영 체계로 옮길 때, 왜 단순 계산 스크립트를 그대로 운영 엔진으로 쓸 수 없으며 어떤 조직 경계·데이터 계약·실패 격리 구조가 필요한가?"
audience: "금융 IT 개발자·아키텍트, 리스크·평가·규제 운영 담당자, 모델 검증(Model Validation) 실무자"
prerequisites: "V01~V06 핵심 개념 개관. 특정 상용 리스크 패키지나 DB 제품 경험은 불필요"
objectives:
  - 프런트·미들·백오피스, 리스크관리, 재무회계, 모델 검증, IT 엔지니어링의 역할 경계와 데이터 인계 흐름을 설명한다.
  - 거래 입력부터 대사·보고까지 이어지는 10대 논리 계산 기능과 공통 논리 데이터 계약(식별자·날짜·단위·부호·버전·상태)을 설계한다.
  - 정상 수치 0과 계산 실패·미정의·미확정 상태를 분리하고, 조용한 누락(Silent Exclusion)을 차단하는 배치 완전성 대사 및 멱등 재처리(Idempotent Reprocessing) 절차를 수립한다.
---

## 1.1 업무 질문: '수식이 맞는 것'과 '시스템이 안전하게 운영하는 것'의 차이

금융공학 교과서나 연구용 프로토타입 코드에서는 채권 현재가치 `95,670,523.33원`, 경제적 자본 `62.77억 원` 같은 기준 수치를 몇 줄의 코드로 쉽게 재현할 수 있다. 그러나 실제 증권사·은행의 일별(End-of-Day, EOD) 위험관리 배치는 단순한 수식 계산기가 아니다. 매일 저녁 마감 시점에는 **수만~수십만 건의 계약 원장**, **통화·거래소별 휴일 달력 버전**, **고시 시각이 서로 다른 시장 스냅샷**, **결측·정정·지연 호가**, **부서별로 상이한 회계·규제 기준일**, 그리고 **사후 감사 추적(Audit Trail)**이 동시에 맞물려 돌아간다.

이 때문에 실무 금융 전산에서는 세 가지 운영 원칙을 출발점으로 삼는다.

1. **검증 프로토타입 코드 ≠ 운영 계산 엔진**: 산식 확인용 스크립트는 개념과 기준 사례의 수학적 정합성을 확인하는 명세 근거일 뿐이며, 예외 격리·버전 고정·대용량 배치 완전성·장애 복구가 검증된 운영 엔진과 다르다.
2. **계산 종료(`exit 0`) ≠ 보고 승인(`READY`)**: 배치 프로세스가 런타임 오류 없이 끝났더라도, 누락 포지션·미확정 규제표·원장 대사 불일치가 남아 있다면 최종 경영진·감독 보고로 승격(`OK`)할 수 없다.
3. **정상 수치 `0` ≠ 계산 실패·결측**: 만기가 도래해 가치가 `0원`인 옵션과 변동성 데이터 누락으로 평가에 실패한 옵션을 똑같이 `0.0`으로 저장하면, 포트폴리오 손익·위험액·규제 자본이 아무 경고 없이 왜곡된다.

---

## 1.2 금융기관 조직·시스템별 역할 경계와 처리 흐름

금융 전산 아키텍처에서 가장 흔한 장애는 알고리즘 오류보다 **부서·시스템 간 책임 경계와 데이터 의미가 불명확할 때** 발생한다. 아래 그림과 표는 거래 체결에서 규제·경영 보고까지 이어지는 Front-to-Back 7단계 흐름과 조직별 책임을 정리한 것이다.

![그림 1.1 금융 전산 및 위험관리 역할 경계와 지식·계산 흐름](assets/fig1-1.svg)

| 조직 / 시스템 영역 | 핵심 업무 목적 | 주요 입력 및 산출물 | 경계 통제 및 금지 사항 |
|---|---|---|---|
| **프런트오피스 (Front Office, FO)** | 거래 체결, 헤지 전략, 호가 산출 | 체결 원장(Trade Capture), 장중 포지션 | 확정 원장 임의 수정·사후 소급 삭제 금지 |
| **미들오피스 (Middle Office, MO)** | 시장 데이터 검증, 일별 평가, 손익 설명(P&L Explain) | 마감 시장 스냅샷, Clean/Dirty PV, 일별 손익 브리지 | 미확인 가격 임의 입력·설명 불가 잔여 은폐 금지 |
| **백오피스 (Back Office, BO)** | 결제·정산, 현금흐름 확정, 기업행사, 담보 관리 | 결제 지시, 쿠폰·배당 원장, 담보 원장(CSA) | 달력 누락 시 주말 대체 금지, 중복 정산 차단 |
| **리스크 관리 (Risk Management)** | 시장·신용·거래상대방 위험 측정, 한도·자본 배분 | VaR/ES, EE/PFE/CVA, EC/RAROC, 백테스트 | 실패 시나리오 무음 제외·임의 clipping 금지 |
| **재무·규제 보고 (Finance & Reg)** | 회계 장부 마감, NCR·Basel 규제 비율 산출 및 보고 | 재무제표, 규제 자본 브리지, 대사 보고서 | 경제손익과 회계손익·규제가용자본 1:1 혼동 금지 |
| **모델 검증 (Model Validation)** | 평가·위험 모형의 독립 검산, 수치 안정성·한계 검토 | 독립 오라클 대조 결과, 검증 보고서, 사용 조건 | 제작 함수 재호출을 독립 검증으로 오인 금지 |
| **금융 IT 엔지니어링 (IT Ops)** | 계산 엔진 구현, 배치 오케스트레이션, 감사 키·재처리 | 배치 실행 로그, 스냅샷 해시, 오류 격리 큐 | 비즈니스 규약 임의 변경·예외 무음 무시 금지 |

> [!TIP] 실무 설계 핵심
> 평가 엔진 개발자는 "수식이 맞으니 내 일은 끝났다"고 생각하기 쉽고, 리스크 운영 담당자는 "배치가 정상 종료되었으니 숫자도 맞다"고 가정하기 쉽다. **계산 엔진의 출력은 반드시 상태 코드(`calc_status`)와 예외 목록을 동반**해야 하며, 보고 승인(`approval_status`)은 대사 게이트를 통과한 뒤 별도로 부여되어야 한다.

---

## 1.3 V01~V07 지식 연결과 10대 논리 계산 기능 파이프라인

V01~V06에서 다룬 채권·금리·파생·포트폴리오 위험·금융 규제·자본 및 손익 지식은 실제 금융 전산 내부에서 **10대 논리 계산 기능**으로 분해되어 순차·병렬 파이프라인을 이룬다. 본 권(V07)은 이론을 다시 반복하는 대신, 이 10개 기능을 전산 시스템에서 사고 없이 연결하고 검증하는 실무 규약을 다룬다.

![그림 1.2 V01~V07 시리즈 지식 연결 지도](assets/fig1-2.svg)

![그림 1.3 10대 논리 계산 기능 파이프라인](assets/fig1-3.svg)

| 단계·계산 기능 | 핵심 입력 | 핵심 출력 | 대표 전산 검증 요점 | 연계 장 |
|---|---|---|---|---|
| **1. 일정·현금흐름** | 계약 조건, 지급 주기, 달력 버전 | 확정/미확정 현금흐름, 기산·지급일 | 월말 앵커 보존, 만기 원금, 중복 지급 차단 | **CH02** |
| **2. 할인·가격 평가** | 현금흐름, 할인계수/커브, 결제일 | Dirty/Clean PV, 경과이자(AI) | 할인 좌표 일치, AI 중복 가산 방지 | **CH02·CH04** |
| **3. 역산 (Root Finding)** | 시장가격, 현금흐름, 탐색 구간 | YTM, 내재변동성(IV), 잔차, 수렴 상태 | 무차익 경계 사전 판정, 단조성, 발산 차단 | **CH07** |
| **4. 커브 구축** | 시장 호가, 상품 규약, 보간 규칙 | DF, Spot, Forward, Par 커브 | 시장 호가 재현, 외삽 한계, Projection/Discount 분리 | **CH04** |
| **5. 민감도·Greeks** | 가격 함수, 좌표, 충격 크기(bump) | DV01, Delta/Gamma/Vega, Key Rate | 부호(`g_b = −DV01`), 단위(`bp` vs 소수), 수렴성 | **CH04·CH07** |
| **6. 시나리오 평가** | 포지션, 과거/가상 충격, 공통 ID | 거래별 손익 벡터(`L = V_0 − V_s`) | 시나리오 정렬, 결측 `0` 채움 금지, 실패 격리 | **CH03** |
| **7. 위험 측정** | 손실분포, 신뢰수준(`α`), 상계·담보 | VaR/ES, EE/PFE/CVA, 백테스트 | 이산 꼬리 경계, 공분산 PSD, 한계 PD 적용 | **CH03·CH05** |
| **8. 배분·성과** | 총위험액, 배분 정책, 위험조정이익 | Euler/Shapley EC, RAROC/EP | 배분합 대사(비영 `v(∅)` 포함), 분모 `0`/음수 예외 | **V06·CH09** |
| **9. 손익 설명** | 전일/당일 평가, 거래·현금 이벤트 | Explained P&L, Residual | 현금흐름 중복 방지, 외화 교차항, 신규거래 분리 | **CH06·CH08** |
| **10. 대사·보고** | 전 단계 산출물, 회계·결제 원장 | 대사 브리지, 차이 6분류, 승인 상태 | 절대차·건수 병기, 버전 고정, `HOLD` 게이트 | **CH08·CH09** |

---

## 1.4 공통 논리 데이터 계약 (Logical Data Contract)

데이터베이스 물리 스키마나 API 직렬화 포맷(JSON, Protobuf, Parquet 등)을 결정하기 전이라도, 금융 계산 모듈 사이에 주고받는 **논리 데이터 계약(Logical Data Contract)**이 명확해야 한다. 숫자만 주고받고 단위·부호·좌표·기준일을 암묵적으로 가정하는 순간, `DV01` 부호 반전, `%`와 소수의 100배 오차, 과거 기준일 재현 실패가 필연적으로 발생한다.

| 계약 영역 | 필수 필드(논리 속성) | 금융 규약 및 누락 시 사고 유형 |
|---|---|---|
| **1. 식별자 (Identity)** | `legal_entity`, `book_id`, `desk_id`, `trade_id`, `position_id`, `run_id` | 법인·북 경계 혼동, 중복 집계, 원천 거래 역추적 불가 |
| **2. 날짜·시각 (Dates)** | `trade_date`, `settlement_date`, `as_of_date`, `obs_date`, `market_timestamp` | 결제일·평가일 혼동, 경과이자 오차, 미래 정보 누수(Look-Ahead) |
| **3. 규모·단위 (Scale/Unit)** | `quantity`, `contract_multiplier`, `currency`, `fx_direction`, `quote_unit` | 승수 누락(`250,000×`), `KRW/USD` 역환율 오용, `%p`와 `bp` 100배 오류 |
| **4. 부호·좌표 (Sign/Coord)** | `cashflow_sign`, `loss_sign`, `sensitivity_coord`, `bump_size` | `DV01`(손실 양수) vs `g_b`(PV 변화) 부호 반전, YTM vs Spot 혼용 |
| **5. 버전·해시 (Versioning)** | `calendar_version`, `curve_id`, `model_version`, `rule_version`, `input_snapshot_hash` | 과거 배치 재실행 불일치, 감사 시점의 적용 규약 입증 불가 |
| **6. 상태·승인 (Status)** | `calc_status`, `error_code`, `approval_status`, `revision_no` | 계산 실패의 `0` 치환, 미대사 결과의 `OK` 무단 보고 |

### 실무 사고 사례: `dv01 = 42097.97` 숫자 하나만 저장된 테이블

어느 리스크 마트에 `dv01 = 42097.97`이라는 실수 컬럼 하나만 저장되어 있다고 하자. 하류 손익 설명 시스템이나 헤지 엔진은 이 숫자만 보고 다음 네 가지를 판별할 수 없다.

1. **부호 규약**: 금리 `+1bp` 상승 시 *손실을 양수*로 기록한 `DV01 = +42,097.97원/bp`인가, 아니면 *부호 있는 가치 변화* `g_b = dV/db = −42,097.97원/bp`인가?
2. **좌표 기준**: 단일 만기수익률(`YTM`) 기준 해석적 민감도(`42,097.97원/bp`)인가, Spot 커브 평행 이동 기준(`42,211.48원/bp`)인가?
3. **충격 크기**: 국소 미분(`dV/db`)인가, `±1bp` 중앙차분(`42,097.97원/bp`)인가, `+100bp` 구간 평균 기울기인가?
4. **포지션 스케일**: 액면 1억 원 전체 포지션 기준인가, 액면 100당 호가 기준(`0.042098`)인가?

이 메타데이터 네 가지를 논리 데이터 계약에 포함하지 않으면, 매수/매도 헤지 방향이 반대로 실행되거나 손익 설명 잔차(Residual)가 실제보다 두 배로 벌어지는 사고로 이어진다.

---

## 1.5 배치 완전성 대사, 실패 격리 및 멱등 재처리

금융 배치에서 가장 치명적인 전산 결함은 **조용한 누락(Silent Exclusion)**이다. 예외 처리 구문에 `try ... except: continue`를 넣어 오류 포지션을 로그에만 흘려보내고 나머지 건수만 합산하면, 시스템은 `OK`로 끝나지만 리스크 익스포저는 실제보다 작게 보고된다.

### 배치 완전성 항등식과 상태 승격 규칙

```text
N_in   = N_ok + N_exempt + N_failed
AMT_in = AMT_ok + AMT_exempt + AMT_failed

count_ok = (N_in == N_ok + N_exempt + N_failed)
amount_ok = (AMT_in == AMT_ok + AMT_exempt + AMT_failed)
cross_ok = all(N_g != 0 or AMT_g == 0 for each group g)
If not (count_ok and amount_ok and cross_ok):
    BatchStatus = RECON_BREAK, Approval = HOLD
Else if N_failed > 0:
    BatchStatus = PARTIAL_FAIL, Approval = HOLD
Else:
    BatchStatus = COMPLETE, Approval = READY_FOR_REVIEW
```

```latex eq="1.1"
N_{\mathrm{in}} = N_{\mathrm{ok}} + N_{\mathrm{exempt}} + N_{\mathrm{failed}}, \qquad \mathrm{AMT}_{\mathrm{in}} = \mathrm{AMT}_{\mathrm{ok}} + \mathrm{AMT}_{\mathrm{exempt}} + \mathrm{AMT}_{\mathrm{failed}}
```

- **변수·단위·정의역**: `N_in`은 기준 스냅샷에서 유입된 전체 포지션 건수(`N_in ≥ 1`, 정수), `N_ok`는 정상 평가 건수, `N_exempt`는 정책상 명시적으로 제외된 면제 건수(예: 만기 종료·비평가 계정), `N_failed`는 입력 결측·정의역 위반·미수렴 등으로 격리된 실패 건수다. `AMT_*`는 각 집단의 절대 명목금액 합계(`≥ 0`, 기준 통화)다.
- **금융적 의미**: 건수 대사와 명목금액 대사를 **동시에** 닫아야 한다. 건수로는 `3건(3%)`에 불과해도 그 3건이 초대형 스왑(`명목 150억 원`)이라면 포트폴리오 위험의 절반이 누락될 수 있기 때문이다.
- **적용 조건 및 예외**: `N_exempt`와 `N_failed`를 절대 합치지 않는다. 의도적 면제는 정책 코드(`exemption_reason`)가 필수이며, `N_failed > 0`인 상태에서는 어떤 경우에도 최종 승인을 `OK`로 자동 승격하지 않는다.

실패가 0건이면 실패 명목도 0이다. 명목이 0인 상품은 건수가 양수일 수 있으므로 상품 규약에 따라 판정한다. 총명목이 0이면 금액 커버리지를 미정의로 표시한다.

### 재현 가능한 합성 업무 사례: 100건 야간 배치 완전성 검증

가상 데스크의 `2027-04-15` 마감 배치에 총 **`100건` (절대 명목금액 `500억 원`)**이 유입되었다고 가정하자.

| 구분 | 건수 | 비중(%) | 절대 명목금액(억 원) | 상태 코드 | 처리 방식 |
|---|---:|---:|---:|---|---|
| 정상 평가 (`N_ok`) | `95` | `95.0%` | `475.0` | `OK` | 정상 집계 테이블 적재 |
| 정책 면제 (`N_exempt`) | `2` | `2.0%` | `10.0` | `EXEMPT` | 만기 종료 확인, 별도 면제 원장 기록 |
| 평가 실패 (`N_failed`) | `3` | `3.0%` | `15.0` | `FAILED` | Error Queue 격리 (전기 평가액 병기) |
| **합계 대사** | **`100`** | **`100.0%`** | **`500.0`** | **`PARTIAL_FAIL`** | **`approval_status = HOLD`** |

- **검산**: `95 + 2 + 3 = 100건 ✓`, `475.0 + 10.0 + 15.0 = 500.0억 원 ✓`.
- **조용한 누락 시뮬레이션**: 만약 배치 코드가 실패 3건(`15억 원`)을 `except: continue`로 버렸다면, 보고서에는 `97건 / 485억 원 / OK`로 표시되어 **`3건(15억 원)`의 위험이 영구 은폐**된다.

### 멱등 재처리(Idempotent Reprocessing)와 스냅샷 불변성 의사코드

운영 중 시장 데이터 정정이나 장애 복구로 배치를 다시 실행(Rerun)해야 할 때, 과거 결과를 덮어쓰면 감사 추적이 깨진다. 거래·시장 불변 스냅샷과 모델·실행 빌드·규칙·스키마·달력·실행 환경을 CH09의 매니페스트로 고정한다. 동일 입력의 장애 재시도는 같은 실행 키를 재사용하고, 원천 정정은 새 매니페스트와 새 `revision_no`를 부여한다.

```text
function execute_eod_batch(scope, revision, manifest):
    if not validate_registered_manifest(scope, revision, manifest):
        return { batch_status: "INVALID_AUDIT_KEY", approval_status: "HOLD" }
    run_key = stable_key(scope, revision, manifest)
    positions = load_positions(manifest.trade_snap_hash)
    market = load_market(manifest.market_snap_hash)
    ok_list, exempt_list, fail_list = [], [], []

    for pos in positions:
        if is_policy_exempt(pos, manifest.rule_ver):
            exempt_list.append((pos.id, pos.abs_notional, pos.exempt_code))
            continue
        res = evaluate_with_status(pos, market, manifest)
        if res.status != "OK":
            # 절대 금지: res.value = 0 또는 무음 continue
            fail_list.append((pos.id, pos.abs_notional, res.status, res.reason, pos.prev_pv))
        else:
            ok_list.append(res)

    cnt_ok = (len(positions) == len(ok_list) + len(exempt_list) + len(fail_list))
    amt_ok = (sum_notional(positions) == sum_notional(ok_list) + sum_notional(exempt_list) + sum_notional(fail_list))
    cross_ok = zero_count_groups_have_zero_notional(ok_list, exempt_list, fail_list)
    if not (cnt_ok and amt_ok and cross_ok):
        return { batch_status: "RECON_BREAK", approval_status: "HOLD", run_key }

    batch_status = "COMPLETE" if len(fail_list) == 0 else "PARTIAL_FAIL"
    approval_status = "READY_FOR_REVIEW" if batch_status == "COMPLETE" else "HOLD"
    persist_idempotently_by_run_key(run_key, batch_status, approval_status, ok_list, exempt_list, fail_list)
    return { batch_status, approval_status, run_key }
```

---

## 1.6 연습문제 및 해설

1. **[역할 경계]** 금융공학 연구팀이 작성한 Python 검증 스크립트가 기준 사례 32건 중 31건을 통과했다. 이를 근거로 “운영용 리스크 계산 엔진 개발과 규제 보고 적합성 검증이 완료되었다”고 보고할 수 있는가?
2. **[배치 대사]** 야간 배치에 총 `250건`(명목 `1,200억 원`)이 유입되어 `240건`(`1,120억 원`)은 정상 평가, `6건`(`30억 원`)은 정책 면제, `4건`(`50억 원`)은 변동성 누락으로 실패했다. 건수·명목금액 대사 결과와 올바른 `batch_status`, `approval_status`를 제시하라.
3. **[데이터 계약]** 리스크 마트 테이블에 `sensitivity = 42097.97` 숫자 하나만 저장되어 하류 손익 설명 엔진이 금리 손익 부호를 반대로 산출했다. 어떤 논리 데이터 계약 요소가 누락되었는가?
4. **[무음 왜곡]** 만기 도래로 가치가 `0원`인 외가격(OTM) 옵션과 시장 변동성 누락으로 평가에 실패한 옵션을 동일한 `pv = 0.0`, `status = OK`로 적재하면 하류 손익·위험·대사 시스템에 어떤 연쇄 문제가 발생하는가?
5. **[재처리·감사]** `2027-04-15` 마감 보고서 제출 다음 날, 시장 데이터 정정이 발생해 재실행을 수행했다. 기존 `run_id`의 테이블 행을 `UPDATE`로 덮어쓰는 방식과 `revision_no = 2`로 신규 스냅샷을 보존하는 방식의 감사 추적 차이를 설명하라.
6. **[전산 버그 진단]** 다음 배치 코드의 결함을 찾고 수정 방향을 제시하라:
   `for p in positions: try: total_pv += price(p) except Exception: log.warn(p.id); continue`

### 해설
1. **보고할 수 없다.** 연구 검증 스크립트는 금융 산식과 합성 사례의 정합성을 확인하는 근거일 뿐이며, 운영 계산 엔진의 예외 격리·성능·통합 테스트(IT 엔지니어링), 독립 수치 검증(모델 검증), 현행 법규 및 사내 회계·규제 정책 확인(재무·규제 운영)은 각각 별도의 검증과 승인 절차가 필요하다.
2. 건수 대사: `240 + 6 + 4 = 250건 ✓`, 명목금액 대사: `1,120 + 30 + 50 = 1,200억 원 ✓`. 대사는 닫혔으나 `N_failed = 4 > 0`(명목 `50억 원`)이므로 `batch_status = PARTIAL_FAIL`, `approval_status = HOLD`로 격리 보고해야 한다.
3. **부호 규약(`DV01` 손실 양수 vs `g_b` PV 변화), 민감도 좌표(`YTM` vs `Spot` vs `Quote`), 충격 단위(`1bp` vs `1%p` vs 소수), 포지션 스케일(승수·수량 기준)** 메타데이터가 누락되었다.
4. 실패 옵션이 `0원`으로 들어가면 ① 당일 평가손익이 전일 가치 전액 손실로 왜곡되고, ② VaR/ES 시나리오에서 해당 포지션의 위험이 소멸하며, ③ 대사 단계에서 오류 건수가 `0건`으로 표시되어 원장 불일치 원인을 찾지 못하는 연쇄 사고가 일어난다.
5. 기존 행을 `UPDATE`로 덮어쓰면 최초 보고 시점의 숫자를 사후에 재현할 수 없어 감독·내부 감사에서 소명이 불가능하다. 불변 스냅샷과 `revision_no` 증가 방식을 써야 최초 제출본(`rev=1`)과 정정본(`rev=2`)의 차이 브리지를 정확히 추적할 수 있다.
6. 전형적인 **조용한 누락(Silent Exclusion)** 결함이다. `except` 블록에서 예외를 로깅만 하고 건너뛰면 실패 포지션이 집계에서 사라지면서 최종 상태가 정상으로 오인된다. 실패 포지션의 ID·명목금액·오류 상태·전기 평가액을 Error Queue에 적재하고, 건수·금액 완전성 대사 후 `PARTIAL_FAIL`/`HOLD`를 반환하도록 수정해야 한다.

> [!SUMMARY] 제1장 핵심 요약 및 다음 학습 연결
> - 금융 전산 운영의 출발점은 빠른 계산이 아니라 **명확한 조직·시스템 책임 경계**, **공통 논리 데이터 계약**, **건수·금액 완전성 대사**, **실패 격리(`HOLD`)**, **불변 스냅샷 기반 멱등 재처리**다.
> - **다음 장 연결**: 제2장 **금융상품 현금흐름과 일정 처리**에서 6대 날짜 역할, 월말 앵커 보존 알고리즘, 영업일 조정(BDC), Day Count 규약, Short Stub 및 Clean/Dirty 평가를 다룬다.

> [!PRO] 원천 및 검증 상태
> - 주 원천: `제작 시 참조한 검토 자료` (`M01`, `M04`, `M05`, `M08`, SHA-256 `237845b01e5b...`) · `교재 편집 기준`
> - 적용 프로파일: 교재 **VP1** · Academy `C07-L01` Financial Lab **VP2** · 실제 전사 원장·운영 코드 대조 및 국내 최신 규제 세부 **`NOT_VERIFIED`**, 교육용 공개판.
