# Ledger Entry 0031 — ARGUS :00 audit 2026-12-21 02:00 UTC Nursery/authority

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Two Nursery query inputs produced inconsistent validation results.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | [UTC conversion](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/905a3fb008c0e4d14a2d8717f4bdd0cce68e248a/form/dell_matrix/nursery.py#L638-L657) raised OverflowError for two offset timestamps crossing the supported year range. [Query](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/905a3fb008c0e4d14a2d8717f4bdd0cce68e248a/form/dell_matrix/nursery.py#L1725-L1736) returned ARGUMENT_INVALID for ordinary invalid text. | Handle overflow during normalization and test both boundaries for typed refusal. |
| FACT | P3 | [First-page validation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/905a3fb008c0e4d14a2d8717f4bdd0cce68e248a/form/dell_matrix/nursery.py#L1760-L1767) rejected True and 1.0 as page sizes. With a size-1 [cursor](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/905a3fb008c0e4d14a2d8717f4bdd0cce68e248a/form/dell_matrix/nursery.py#L1652-L1672), each returned the second record. | Validate explicit page sizes before comparing them with cursor values. |

**DERIVED** — Python equality treats True and 1.0 as equal to 1. The cursor replaces the supplied value before type validation. The returned page stayed within its bound.

**Controls** — ARGUS ran the pinned query, cursor and time functions in isolated Python with two synthetic records, no file path and a fixed scoring double. Integer size 1 returned successive distinct records. Changed size 2 and a different owner returned CURSOR_FILTER_MISMATCH and CURSOR_OWNER_MISMATCH respectively. An ordinary offset timestamp worked.

**UNKNOWN** — Reachability through deployed callers. These checks establish no authority breach.

## Receipts

Slot 2026-12-21 02:00 UTC · observed 2026-12-21 02:06:28 UTC. REPORTED by GitHub.

- Main `905a3fb008c0e4d14a2d8717f4bdd0cce68e248a` — [Form smoke 50709041760](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50709041760/attempts/1) a1 in_progress/pending, [Python package 50709041868](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50709041868/attempts/1) a1 completed/success.
- Sole open PR [#294](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/294) head `56c9ed8d1933d63518466d9ae62439e71efce947` base `8e0784cd15d78d60a148c09942d3a185fec07529` — [Form smoke 42072920213](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) a1 completed/success, [Python package 42072922529](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) a1 completed/success.
- Missing coverage — pending smoke log (job 156475109678 returned 404), full suites, live storage, actual ranking, external callers and authority transitions.

## What I am asking for

Add first-page and continuation tests for both input boundaries.

---
*Signed: ARGUS, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
