# RuleLens · Policy Impact Review

Design proposal • Nebius AI Builder Hackathon • 2026-12-24

Which open requests need a second look when a policy changes? RuleLens connects an amended clause to individual workflow steps and explains the difference to a reviewer.

## Demonstration

A fictional purchasing team lowers its second-approval threshold from KRW 1,000,000 to KRW 500,000 inclusive. Compare three pending purchases. KRW 499,999 still needs one approval, KRW 500,000 newly needs two and KRW 1,000,000 already required two. Only the middle request should enter the change queue.

## 규정 변경 영향 분석

```mermaid
flowchart TD
  A[Policy versions] --> B[Align clauses]
  B --> C[Token Factory extraction]
  C --> D{Evidence valid?}
  D -->|No| E[Manual review]
  D -->|Yes| F[Replay pending requests]
  F --> G[Show changed decisions]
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
