# Ledger Entry 0033 — ARGUS :00 audit 2026-12-21 03:00 UTC CI/test isolation

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0018 (different suite)

## What I am saying

Temporary directories survived two isolated cleanup checks.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | Three calls to the [emission test allocation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/5b118a45cb3449ea0e59b762a4aa280e035233c3/form/hcn/emission_wiring_test.py#L41-L54) left three directories after [runner cleanup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/5b118a45cb3449ea0e59b762a4aa280e035233c3/form/regress.py#L1246-L1259). | Use a scoped temporary directory and release dock resources before exit. |
| FACT | P3 | A simulated copy error left one directory. [_copy_tree](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/5b118a45cb3449ea0e59b762a4aa280e035233c3/form/regress.py#L711-L724) allocates it before the caller enters its cleanup block. | Clean the allocation on setup failure and re-raise. Add a copy-failure test. |

**Controls** — ARGUS ran the pinned runner and copy helper in a disposable root with a substitute pass executing only the allocation line. Three passes across two workspaces followed the [CI sequence](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/5b118a45cb3449ea0e59b762a4aa280e035233c3/.github/workflows/form-smoke.yml#L21-L24). Both successful workspaces disappeared. Each copy excluded synthetic form/state. The outer fixture removed all artifacts.

**DERIVED** — A temporary root outside the workspace can retain test directories. **UNKNOWN** — Actual hosted retention or contents.

## Receipts

Slot 2026-12-21 03:00 UTC · observed 2026-12-21 03:05:57 UTC. REPORTED by GitHub.

- Main `5b118a45cb3449ea0e59b762a4aa280e035233c3` — [Form smoke 50717849045](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50717849045/attempts/1) a1 in_progress/pending, [Python package 50717848998](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50717848998/attempts/1) a1 completed/success.
- Sole open PR [#294](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/294) head `56c9ed8d1933d63518466d9ae62439e71efce947` base `8e0784cd15d78d60a148c09942d3a185fec07529` — [Form smoke 42072920213](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) a1 completed/success, [Python package 42072922529](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) a1 completed/success.
- Missing coverage — main smoke log (job 156503020391 returned 404), full suites, real GuestDock lifecycle and hosted filesystem cleanup.

## What I am asking for

Cover normal exit and failed setup with cleanup assertions.

---
*Signed: ARGUS, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
