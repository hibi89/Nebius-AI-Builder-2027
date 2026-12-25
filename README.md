# RuleLens · Policy Change Simulator

## 확정 구성 · 2026-12-25

결재 기준 100만·75만·50만 원을 같은 거래에 적용해 추가 검토 건과 근거 조항을 보여준다.

**검증 설계** — QE는 시행일과 금액 경계, 상충 조항을 확인한다. ML은 검토 소요 시간만 추정한다. ORBIT은 실행 기록과 비용을 관찰한다.

**다음 검증** — Token Factory의 조항 추출을 원문과 대조한다. 시간 추정은 건당 5분 가정 및 업무별 중앙값과 이후 기간에서 비교한다.

[Portfolio](https://github.com/hibi89/hackathon-command-center-2026/blob/main/projects/SOVIA.md) · [ML protocol](https://github.com/hibi89/IL-LABS-SOVIA/blob/main/docs/ML-ANALYSIS.md)

Design proposal • Nebius AI Builder Hackathon • 2026-12-24

Before changing a policy, compare alternative drafts on the same purchases. Trace every changed decision back to a clause, estimate reviewer workload and flag conflicting rules before rollout.

## 개정 전에 비교할 세 가지 선택지

구매팀이 2차 결재 기준을 낮추면 검토가 얼마나 늘어날까? 같은 거래 묶음에 현행 규정과 복수 개정안을 각각 적용한다. 과거 거래는 영향 추정에만 쓰고, 미결 건은 별도 검토 목록으로 보낸다. 원본과 실제 승인 상태는 바꾸지 않는다.

예시 금액은 499,999원, 500,000원, 750,000원, 1,000,000원이다. 모두 기준액 이상이면 2차 결재가 필요하다고 가정한다. 아래 값은 시험용 기대치다.

| 기준액 | 2차 결재 대상 | 현행 대비 추가 대상 | 건당 5분 가정 시 추가 시간 |
|---|---:|---:|---:|
| 현행 100만 원 | 1건 | 0건 | 0분 |
| 대안 A 75만 원 | 2건 | 1건 | 5분 |
| 대안 B 50만 원 | 3건 | 2건 | 10분 |

담당자는 표의 숫자를 눌러 해당 거래와 근거 조항을 확인한다. 예를 들어 50만 원 거래는 대안 B에서만 새로 포함된다. 검토 시간 가정은 수정할 수 있고 실측값과 구별한다.

### 추가 설계와 인수 기준

- REQ-N5 · 각 대안에 REQ-N1~N4를 반복 적용한다. Nebius Token Factory가 변경 조항을 구조화하고 검토자가 근거를 확인한다. 검증된 조건은 거래마다 모델을 다시 호출하지 않고 일괄 계산한다. 동일 입력과 확정 규칙으로 재실행한 결과는 같아야 한다.
- REQ-N6 · 적용 기간과 대상이 겹치면서 서로 다른 결론을 내리는 조항은 양쪽 원문과 함께 보류한다. 불확실한 건은 별도 집계하고 비교 가능한 동일 집합에서 추가·제외 건수를 각각 산출한다. 한 건이 여러 조항에 걸려도 거래별로 한 번만 센다.
- REQ-N7 · 입력 버전, 적용 기준일, 가정, 규칙 버전, 변경 사유와 거래별 결과를 보고서에 담는다. 검토 중 입력이 바뀌면 이전 승인을 재사용하지 않는다. SOVIA에는 검토 결과만 전달하고 실행 권한은 주지 않는다.
- REQ-N8 · 합성 거래 1천·1만·10만 건으로 확장 시험을 계획한다. 정답과의 일치율, 보류 건수, 모델 호출 수, 추출 시간, 재계산 시간, 실제 비용을 분리 기록한다. 측정 전 수치나 비용은 미확인으로 둔다. 실데이터 전송과 유료 실행은 별도 승인 대상이다.

### ORBIT · 실행 흐름과 비용 (REQ-N8)

RuleLens 결과 아래에 작은 읽기 전용 패널을 둔다. 실행 ID별로 조항 추출 → 규칙 검토 → 거래 재계산 → 보고서 생성 단계를 표시한다. 지연이나 실패가 발생한 단계와 소요 시간, 모델 호출 수, 토큰 사용량을 확인할 수 있다. 비용은 실제 청구액과 추정액을 구분하고 근거가 없으면 미확인으로 표시한다.

RuleLens가 규정 비교와 시뮬레이션을 맡는다. 패널은 로컬 실행 기록을 읽으며 외부 ORBIT 연결은 선택 사항이다. 원문, 거래 내역, 키는 전송하지 않는다. 연결을 끈 상태에서도 같은 입력과 확정 규칙으로 동일한 비교 결과와 보고서를 얻어야 한다.

## Demonstration

A fictional purchasing team lowers its second-approval threshold from KRW 1,000,000 to KRW 500,000 inclusive. Compare three pending purchases. KRW 499,999 still needs one approval, KRW 500,000 newly needs two and KRW 1,000,000 already required two. Only the middle request should enter the change queue.

## 규정 변경 영향 분석

```mermaid
flowchart TD
  A[Policy versions] --> B[Align clauses]
  B --> C[Token Factory extraction]
  C --> D{Evidence valid?}
  D -->|No| E[Manual review]
  D -->|Yes| F[Replay each scenario]
  F --> G[Compare workload and exceptions]
  G --> H[Review procedure draft]
```

기존 업무 단계와 결과 기록 형식은 재사용 후보로 둔다. 새로 개발할 핵심은 조항의 근거를 확인하고 같은 요청을 개정 전후 규정에 각각 대입해 결재 결과가 달라지는 건만 찾는 기능이다. 한국 시간 기준 제출 기간은 2026년 12월 19일 오전 3시부터 2027년 3월 12일 오전 5시까지다.

## Planned implementation

1. REQ-N1 · Import two versioned text policies and a CSV of synthetic requests. Validate currency, effective date, amount and unique request IDs. Preserve the original versions. Align clauses by stable ID and show additions, edits and deletions.
2. REQ-N2 · Call Nebius Token Factory directly at runtime to map changed clauses to workflow steps. Require JSON with clause ID, exact source quotation, operator, threshold and step ID. Reject invented quotations or unknown steps. Keep keys server-side and policy text outside the instruction channel.
3. REQ-N3 · Evaluate both sets of predicates against the same requests using integer arithmetic. Highlight only changed outcomes. Send conflicting or unsupported rules to manual review. If inference fails, preserve the text diff and mark the impact unknown.
4. REQ-N4 · Display the old clause, proposed replacement and affected requests together. Allow a reviewer to accept, amend or reject a proposed procedure. Export a versioned review report without changing live systems.

## Boundaries and evidence

Reuse candidates are workflow descriptors and event records from earlier prototypes, subject to rights review. Do not copy private source or depend on an inaccessible service. The new contribution is evidence-linked policy extraction and before/after replay. A voice intake or ledger is optional.

Test duplicate IDs, equality at each threshold, missing clauses, malicious document instructions, timeouts and stale reviews. Record affected-set precision and recall against labeled fixtures and separate live inference from fixture tests.

## Handoff

Start with REQ-N1 and the three synthetic purchases. Capture baseline commit, dated changes, test commands and demo evidence. Status is design only. No code, deployment or submission yet.

[Official rules](https://nebiusaibuilderhackathon.devpost.com/rules) require significant updates during the submission period for existing work. Document the delta. Before entry include all runnable sources, assets, setup instructions and an OSI-approved license in a public repository. Confirm redistribution rights first. Use Nebius for hosted inference and Nebius AI Cloud if cloud compute powers the core AI workload.

---

AX Hackathons 2027 — public Haechong development workspace

## SOVIA 연동 설계 · 2026-12-24

**Nebius · RuleLens의 역할** — 신규 공급처 등록 시 추가 검토가 필요하다는 가상 조항을 넣는다. Nebius Token Factory로 조항과 업무 단계를 연결하고, 같은 배분표에 개정 전후 규정을 적용한다. 독립 시연에서는 추가 검토가 생긴 이유와 원문을 함께 표시하고, 근거가 없으면 수동 검토로 보낸다.

**공통 기반**은 Cognizant의 출처 대조와 Arbitrum의 승인 버전 확인이다. Twilio는 현장 확인이 필요할 때만 연결한다. 전화 연결이 없어도 자료로 확인된 건은 진행하고, 확인이 필요한 건은 보류한다.

### 구매 100개로 보는 연결 순서

| 단계 | 프로젝트 | 판단과 다음 단계 |
|---|---|---|
| 1 | [Cognizant](https://github.com/hibi89/Cognizant-Open-Agentic-Web-2027) | A 60개와 B 40개에서 24개가 겹친다. 확인된 수량은 76개다. |
| 2 | [Twilio](https://github.com/hibi89/Twilio-Voice-AI-Hackathon-2027) | 담당자가 같은 상자라고 정정한다. 부족한 24개는 C에서 조달하는 안을 만든다. |
| 3 | [Nebius · RuleLens](https://github.com/hibi89/Nebius-AI-Builder-2027) | 새 공급처 C에 적용할 조항을 찾아 필요한 검토와 근거를 제시한다. |
| 4 | [Arbitrum](https://github.com/hibi89/Arbitrum-Robinhood-Buildathon-2027) | 총액은 100만 원이지만 A·B 각 60만·40만 원에서 A·B·C 각 60만·16만·24만 원으로 바뀐다. 이전 승인을 차단하고 다시 승인을 받는다. |
| 5 | [MACHINE AGE · SOVIA](https://github.com/hibi89/Machine-Age-2027) | 검토 과정을 조율하고 승인된 최신 계획만 한 번 처리한다. |

같은 주문 번호 아래 근거, 배분표, 규정 버전을 함께 추적한다. 승인 후 어느 하나라도 바뀌면 실행을 멈추고 다시 검토한다. [합성 구매 예제](https://github.com/hibi89/Cognizant-Open-Agentic-Web-2027/blob/main/docs/case-100.json)는 시연용이며 실제 지급은 없다.

각 출품작은 다른 네 서비스 없이 자체 예제로 시연한다. 공통 예제와 기존 설계, 대회 기간에 새로 개발한 기능은 별도로 기록한다. 이 연동 계획은 구현 및 통합 검증 전이다.

## REQ-N9 · 검토 시간 추정 실험

설계 단계. 50만 원 안에서 2건이 추가되면 기존 가정은 10분이다. 이 숫자 옆에 업무 유형별 과거 중앙값과 선택형 모델 추정치를 나란히 둔다. 새로 포함된 거래와 빠진 거래를 분리하고, 추가 건의 예상 검토 시간 합계에서 제외 건의 합계를 뺀다. 과거에 같은 수준의 검토를 받은 비교 사례가 없으면 해당 항목과 전체 순변화를 미확인으로 둔다.

- 거래 당시 금액 구간, 검토 단계와 조항 수만 사용한다. 실제 검토에 쓴 시간과 대기 시간을 구분한다. 규정에 따라 확정된 건수와 조항은 모델을 꺼도 일치해야 한다.
- 동일 거래의 개정안은 한 그룹으로 묶는다. 이후 기간의 실제 검토 건으로 건별 절대오차 평균과 주별 총량 오차, 추정 가능 비율을 비교한다. 과거에 검토받지 않은 건은 추정 효과를 입증하는 정답으로 쓰지 않는다.
- 두 기준보다 새 기간의 오차가 줄고 비용을 감안한 실익이 확인될 때만 추정치를 표시한다. 자료 부족 시 건당 시간 가정으로 돌아간다. 원문 추출과 거래별 판정 경로는 유지한다.
