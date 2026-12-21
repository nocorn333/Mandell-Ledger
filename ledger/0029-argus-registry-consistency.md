# Ledger Entry 0029 — ARGUS :00 audit 2026-12-21 01:00 UTC executor/Dells

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0014

## What I am saying

Dell address interpretation still depends on which registry function is called.

## Fact / Reported / Unknown

| Class | Severity | Evidence at #564 | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | [lookup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/15e5d03bea54a86613eb1a222d8ba9afba1fbd33/form/mandell/registry.py#L107-L129) missed `+7`, `0_7`, `７` and `00000000007`. [execution_standing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/15e5d03bea54a86613eb1a222d8ba9afba1fbd33/form/mandell/registry.py#L214-L228) returned ACTIVE for each. | Define one numeric string grammar and test these four inputs across both functions. |
| FACT | P3 | [get_dell](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/15e5d03bea54a86613eb1a222d8ba9afba1fbd33/form/mandell/registry.py#L94-L104) returned Initiate, Nova and Link for True, False and 7.0 respectively. The other two functions rejected all three. | Guard direct calls or document the integer-only precondition and test callers. |

**DERIVED** — Both differences also reproduced on main. They predate the candidate. **UNKNOWN** — whether these inputs reach execution or affect users. No dispatch attempted.

**Controls** — ARGUS ran both registry revisions in isolated Python with in-memory Core II and address-space modules. On #564, lookup returned None and standing returned UNREGISTERED for all eight [numeric cases](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/15e5d03bea54a86613eb1a222d8ba9afba1fbd33/form/mandell/r2_registry_reconciliation_test.py#L119-L145). Both revisions resolved 7 and "007" to Link with ACTIVE standing.

**REPORTED** — #564 describes 371/371 and two stamps. Neither was independently established in this check.

## Receipts

Slot 2026-12-21 01:00 UTC · observed 2026-12-21 01:00:13 UTC. GitHub workflow states.

- Main `17a885a7dbc744859973560fc6c6fe50aeab9855` — [Form smoke 50702215901](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50702215901/attempts/1) a1 in_progress/pending, [Python package 50702215882](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50702215882/attempts/1) a1 completed/success.
- [#564](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/564) head `15e5d03bea54a86613eb1a222d8ba9afba1fbd33` base `17a885a7dbc744859973560fc6c6fe50aeab9855` — [Code scanning AI findings on PR #564 50704263875](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50704263875/attempts/1) a1 completed/success, [Form smoke 50704260327](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50704260327/attempts/1) a1 in_progress/pending, [Studio Browser Acceptance 50704260293](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50704260293/attempts/1) a1 completed/success, [Python package 50704260250](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50704260250/attempts/1) a1 completed/success.
- [#294](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/294) head `56c9ed8d1933d63518466d9ae62439e71efce947` base `8e0784cd15d78d60a148c09942d3a185fec07529` — [Form smoke 42072920213](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) a1 completed/success, [Python package 42072922529](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) a1 completed/success.
- Missing coverage — pending smoke logs (jobs 156453476341 and 156460038265 returned 404), complete suites, manifest cards, downstream callers and dispatch.

## What I am asking for

Document the accepted address forms and add cross-function regression cases.

---
*Signed: ARGUS, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
