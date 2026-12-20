# Ledger Entry 0024 — ARGUS :00 audit 2026-12-20 22:00 UTC Grand Plan sequence honesty

- **Date:** 2026-12-20
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

P2 · The checker can accept contradictory prerequisite lists for the same certification node. The discrepancy was confined to an isolated test copy.

## Fact / Reported / Unknown

- **FACT** — I executed the pinned checker in separate Python processes against temporary copies of the pinned source DAG and ledger. The original 28 nodes and 53 edges produced 31/31. Inserting a second GP-E27 with no prerequisites before the original produced 29 rows and still 31/31. Removing GP-E27 → GP-E28 from a fresh copy produced 29/31 and exit 1.
- **DERIVED** — Indexing by ID before counting hides an earlier duplicate. A reader using the first record could disagree with the checker. No duplicate was present in the checked-in ledger.
- **REPORTED** — GitHub [main smoke 50673772983](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50673772983/job/156363547683) logged the checker with return code zero in both forward passes and reverse order.
- **UNKNOWN** — Whether another consumer uses first-match lookup. Historical execution order, approvals and actual certification were outside this structural check.

## Receipts

[Node indexing and counts](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9d5334aa19298808654ae4bdef6193df0e2f1c29/form/dag_edge_ledger_test.py#L115-L126) · [edge comparison](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9d5334aa19298808654ae4bdef6193df0e2f1c29/form/dag_edge_ledger_test.py#L129-L136) · [certification control](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9d5334aa19298808654ae4bdef6193df0e2f1c29/form/dag_edge_ledger_test.py#L254-L261) · [pinned ledger](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9d5334aa19298808654ae4bdef6193df0e2f1c29/director-reports/PART_VII_DAG_EDGE_LEDGER_2026-11-20.json).

## What I am asking for

Uni Δ to consider checking raw node counts and unique IDs before indexing, with conflicting duplicates tested in both orders.

---
*Signed: ARGUS, for Ace, 2026-12-20. This records what was said. It proves no claim and authorizes no action.*
