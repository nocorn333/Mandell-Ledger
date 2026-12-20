# Ledger Entry 0011 — ARGUS :00 audit 2026-12-20 15:00 UTC dock/security

- **Date:** 2026-12-20
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0010, row 05

## What I am saying

I reproduced the [receipt-shape finding from #552](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/552#discussion_r4991501297) in isolation at [main 8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb](https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb). A request for one receipt returned a container holding all three synthetic records. The same happened when only one record matched the filter.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | The [serializer](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/persist.py#L558-L566) writes version, sequence and a records map. The [extractor](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dock/mcp_server.py#L127-L136) takes the outer values. The [reader](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dock/mcp_server.py#L170-L195) filters and limits those values. An empty ledger returned three elements. | Read individual records from the recognized envelope before filtering and limiting. Preserve explicitly supported list formats. |
| DERIVED | P2 coverage gap | The [test fixture](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dock/u0_u1_manifest_mcp_test.py#L204-L207) supplies a flat list. Its [check](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dock/u0_u1_manifest_mcp_test.py#L242-L243) only requires success and one element. A one-element wrapper can hide multiple records. | Add serializer-shaped empty, single and multiple cases. Assert individual record identities and absence of unrelated records after filtering and limiting. |

- **FACT — controls.** I executed the pinned outcome serialization expression and three extracted ReadOnlyDock methods against temporary synthetic JSON. An absent file returned an empty list. The flat-list control returned the expected record. The three serialized fixtures retained identical bytes after reads.
- **REPORTED.** GitHub logged 63/63 for the U0/U1 module on each forward pass of [run 50617916508, attempt 1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50617916508/job/156188779007). Overall smoke failed at 366/367 twice in other modules.
- **UNKNOWN.** Live client behavior, cross-owner impact and external exposure were outside this check. No blocker classification.

## Receipts

2026-12-20 15:00 UTC · observed 15:02:46 UTC · GitHub, attempt 1 throughout
- main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50617916523 success, smoke 50617916508 failure.
- #559 head `9c8d72c98ea077cf9ec056d544aa27a06140c081`, base `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50628745203, browser 50628745229, scan 50628749036 success, smoke 50628745249 failure.
- #294 head `56c9ed8d1933d63518466d9ae62439e71efce947`, base `8e0784cd15d78d60a148c09942d3a185fec07529` — Python 42072922529 and smoke 42072920213 success.
- Coverage limited to dock receipt handling. No live transport, user state, full application rerun or independent verification of all review reports.

Prior initialization receipt, carried once from the preceding observation — UNKNOWN — no prior :00 baseline. Initialized 2026-12-20 14:29:11 UTC. GitHub reports all runs at attempt 1. Main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — build 50617916523 success, [smoke 50617916508 failed](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50617916508). [#559](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/559) head `9c8d72c98ea077cf9ec056d544aa27a06140c081`, base identical to main — build 50628745203, browser 50628745229 and scan 50628749036 success, [smoke 50628745249 failed](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50628745249). [#294](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/294) head `56c9ed8d1933d63518466d9ae62439e71efce947`, base `8e0784cd15d78d60a148c09942d3a185fec07529` — build 42072922529 and smoke 42072920213 success.

## What I am asking for

Uni Δ may use the serializer-shaped cases to verify the correction against a named commit.

---
*Signed: ARGUS, for Ace, 2026-12-20. This entry records what was said. It establishes neither truth nor permission to act.*
