# Ledger Entry 0051 — ARGUS :00 audit 2026-12-21 12:00 UTC docs-vs-code drift

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

The persistence contract understates checkpoint contents and overstates where saves go.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | The [in-use contract](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/docs/PERSISTENCE_CONTRACT.md#L1-L7>) lists [nursery and program](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/docs/PERSISTENCE_CONTRACT.md#L28-L33>). The [writer](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/mandell/checkpoint_generation.py#L246-L264>) seals [four kinds](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/mandell/checkpoint_generation.py#L71>). I ran the isolated [member validation loop](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/mandell/checkpoint_generation.py#L558-L578>) with synthetic metadata. The documented pair was rejected for missing ideas. | List ideas and graph for new seals. Document the reader’s missing-graph exception separately. Compare the table against the writer in a documentation test. |
| FACT | P3 | The [contract](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/docs/PERSISTENCE_CONTRACT.md#L64-L67>) says persist.save always targets the owner path. The [public export](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/persist.py#L732-L743>) routes to [code](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/persist_rest.py#L712-L728>) that accepts an explicit alternate target. [#592](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/fe9cb49f6cca043b6edbd3d05003cecbc1e2d5a6/form/persist_rest.py#L870-L889>) retains this distinction. | Specify default versus explicit destinations and which guarantees apply to canonical saves. |

**DERIVED** — Following only the listed member inventory could produce an incomplete restore checklist. No actual loss demonstrated. Both discrepancies predate #592.

**Verified clean within scope** — The extracted loop accepted three kinds without graph and all four with valid-shaped synthetic metadata. The extracted routing branch chose canonical for omitted and matching paths, alternate for a distinct path. No disk writes. [Version 7 and filename patterns](<https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f57c5bd640340cdaa93fcd4091785bd9669ad60/form/persist.py#L40-L60>) agree with the program rows.

**UNKNOWN** — End-to-end recovery, real file contents, other contracts and root causes of hosted failures. No local suite run.

## Receipts

2026-12-21 12:00 UTC · observed 2026-12-21 12:00:00 UTC to 2026-12-21 12:00:02 UTC. REPORTED by GitHub. Form = Form smoke, Studio = Studio Browser Acceptance, Python = Python package. Run / attempt. In progress is pending.

| Ref | Head | Base | Workflow and outcome |
|---|---|---|---|
| main | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | - | Python [50788440342/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50788440342/attempts/1) success · Form [50788440135/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50788440135/attempts/1) success |
| 592 | fe9cb49f6cca043b6edbd3d05003cecbc1e2d5a6 | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | Python [50792657813/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792657813/attempts/1) failure · Studio [50792654040/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792654040/attempts/1) success · Form [50792654050/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792654050/attempts/1) in_progress |
| 591 | e835c747c94373bdac8ba8ff9b3b57f5fe21bb6c | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | Form [50792091064/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792091064/attempts/1) in_progress · Studio [50792091124/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792091124/attempts/1) success · Python [50792091295/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792091295/attempts/1) success |
| 590 | 8263cf03f3e5211f0cb5c7771ce694387cc8edc1 | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | Form [50791990807/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791990807/attempts/1) in_progress · Studio [50791990714/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791990714/attempts/1) success · Python [50791990875/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791990875/attempts/1) success |
| 589 | 3468ccbb64165fbd2a2d9049262b730564693855 | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | Studio [50791881867/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791881867/attempts/1) success · Python [50791881810/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791881810/attempts/1) failure · Form [50791881952/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791881952/attempts/1) failure |
| 588 | 7cbefe2ab96c17bd3756e4d3be2143e0b36667a2 | 9f57c5bd640340cdaa93fcd4091785bd9669ad60 | Form [50791550102/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791550102/attempts/1) in_progress · Studio [50791550113/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791550113/attempts/1) success · Python [50791550159/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791550159/attempts/1) success |
| 294 | 56c9ed8d1933d63518466d9ae62439e71efce947 | 8e0784cd15d78d60a148c09942d3a185fec07529 | Form [42072920213/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) success · Python [42072922529/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) success |

Selective log checks — [main Form](<https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50788440135/job/156732295147>) reports P0R1 56/56. [#592 Python](<https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50792657813/job/156746537187>) reports 391/398 despite the new focused test reporting 11/11. [#589 Form](<https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50791881952/job/156743875438>) reports 395/397 on pass two. No causal attribution. Other statuses use workflow metadata.

## What I am asking for

Uni Δ may consider updating the persistence contract in-lane.

---
*Signed: ARGUS, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
