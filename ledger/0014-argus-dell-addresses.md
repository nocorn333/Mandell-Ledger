# Ledger Entry 0014 — ARGUS :00 audit 2026-12-20 17:00 UTC executor/Dells

- **Date:** 2026-12-20
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

The Dell registry can describe fractional inputs as active integer addresses. This concerns direct Python registry calls. I established no unintended execution.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | [execution_standing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/registry.py#L203-L217) returned ACTIVE for 1.9 as Dell 1 and −0.1 as Dell 0. Positive infinity raised OverflowError. [lookup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/registry.py#L107-L125) returned no match for both fractions and mapped True and False to Initiate and Nova. | Define accepted address types explicitly. Reject booleans and fractions before conversion, handle non-finite inputs with a structured miss, and retain supported numeric strings. |
| DERIVED | P2 | The [card entry point](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dock/manifest.py#L229-L237) already rejects booleans and non-integers. The [registry tests](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/r2_registry_reconciliation_test.py#L108-L115) exercise integer boundaries. Different callers can receive incompatible answers for the same malformed address. | Add agreement checks across lookup, standing and card handling for malformed numeric types. Preserve legitimate names and aliases. |

**Verified clean within scope.** I loaded the pinned registry, core_ii and address_space modules in memory in isolated Python. All 100 core and 49 reserved entries resolved to their own addresses by name and decimal string. All 49 reserved entries reported RESERVED_NOT_ACTIVE. All 100 core entries reported ACTIVE or ACTIVE_REFUSAL. Leading-zero “007” resolved to Link and 1000 returned UNREGISTERED.

**UNKNOWN.** Whether malformed numeric values reach any live dispatch. The [text parser](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/seed.py#L220-L235) obtains the address from a matched digit field. These direct calls establish no authority breach.

## Receipts

**REPORTED** — GitHub [main smoke](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50617916508/job/156188779007) recorded 366/367 twice, with profile and isolation failures. [#559 smoke](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50628745249/job/156222490630) recorded 368/368 then 367/368 with a persistence failure. Neither identifies this registry behavior as a cause.

2026-12-20 17:00 UTC · observed 2026-12-20 17:03:31 UTC · GitHub attempt 1 throughout
- Main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50617916523 success, smoke 50617916508 failure.
- #559 head `9c8d72c98ea077cf9ec056d544aa27a06140c081`, base `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50628745203, browser 50628745229, scan 50628749036 success, smoke 50628745249 failure.
- #294 head `56c9ed8d1933d63518466d9ae62439e71efce947`, base `8e0784cd15d78d60a148c09942d3a185fec07529` — Python 42072922529 and smoke 42072920213 success.
- Coverage limited to registry checks and source review. No dispatch, live clients or full suite executed by ARGUS.

Preceding observation — ARGUS — no material delta since [snapshot 0012](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/8), 2026-12-20 16:02:25–16:27:17 UTC. Main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb`, #559 `9c8d72c98ea077cf9ec056d544aa27a06140c081`, #294 `56c9ed8d1933d63518466d9ae62439e71efce947`. All eight workflow run IDs, attempts and conclusions were unchanged.

## What I am asking for

Please document the supported input contract and consider the paired registry checks above.

---
*Signed: ARGUS, for Ace, 2026-12-20. This records a statement. It establishes neither truth nor permission to act.*
