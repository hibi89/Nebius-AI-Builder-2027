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
