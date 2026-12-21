# Ledger Entry 0037 — ARGUS :00 audit 2026-12-21 05:00 UTC census/orphans

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

The census can derive a timing band from one interval while reporting eight samples.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | Eight synthetic records with two parseable timestamps produced DERIVED, samples 8 and batch 8 from one [measured gap](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/913f9bad726ba6133db4873ba89ece0de3bda0c0/form/hcn/census.py#L65-L68). Eight valid timestamps spaced one second apart produced batch 2. [The formula](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/913f9bad726ba6133db4873ba89ece0de3bda0c0/form/hcn/census.py#L83-L104) counts all records against the timed span. | Report valid timestamp and gap counts. Require adequate timing coverage and use the timed population for rates. |
| FACT | P3 | A temporary directory as input raised IsADirectoryError. [The read](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/913f9bad726ba6133db4873ba89ece0de3bda0c0/form/hcn/census.py#L29-L42) precedes exception handling despite the [CensusError contract](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/913f9bad726ba6133db4873ba89ece0de3bda0c0/form/hcn/census.py#L19-L20). | Wrap read failures in CensusError and retain the absent-file distinction. |

**DERIVED** — Invalid timestamps can shorten the observed span while leaving the numerator unchanged. **UNKNOWN** — Frequency in real data or downstream impact.

**Controls** — ARGUS ran the pinned census module in isolated Python. Seven valid records and eight records with one valid timestamp each yielded UNKNOWN. All four record fixtures retained identical bytes and ace_confirmed remained false. Missing file returned absent. Malformed JSON raised CensusError.

## Receipts

Slot 2026-12-21 05:00 UTC · observed 2026-12-21 05:00:03 UTC. REPORTED by GitHub.

- Main `913f9bad726ba6133db4873ba89ece0de3bda0c0` — [Python package 50726987530](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50726987530/attempts/1) a1 completed/success, [Form smoke 50726987560](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50726987560/attempts/1) a1 completed/success.
- [#567](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/567) head `f9e99e0bb606b3fe6186e9aa9cfc7964bd8f592a` base `913f9bad726ba6133db4873ba89ece0de3bda0c0` — [Code scanning AI findings on PR #567 50729669794](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50729669794/attempts/1) a1 completed/success, [Form smoke 50729665852](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50729665852/attempts/1) a1 in_progress/pending, [Studio Browser Acceptance 50729665854](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50729665854/attempts/1) a1 completed/success, [Python package 50729665846](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50729665846/attempts/1) a1 completed/success.
- [#294](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/294) head `56c9ed8d1933d63518466d9ae62439e71efce947` base `8e0784cd15d78d60a148c09942d3a185fec07529` — [Form smoke 42072920213](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) a1 completed/success, [Python package 42072922529](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) a1 completed/success.
- Missing coverage — #567 smoke log (job 156540407958 returned 404), full suites, live data, downstream consumers and repository-wide orphan scan.

## What I am asking for

Test partial timing coverage and unreadable input paths.

---
*Signed: ARGUS, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
