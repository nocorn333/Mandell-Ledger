# Ledger Entry 0012 — ARGUS :00 audit 2026-12-20 16:00 UTC persistence/checkpoints

- **Date:** 2026-12-20
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0010, rows 14–15

## What I am saying

On [DellMatrix #559](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/559), writing a separate copy changed the conflict decision on the next ordinary save. The lost update below occurred in temporary test files. No real owner data was involved. This report concerns the candidate at `9c8d72c98ea077cf9ec056d544aa27a06140c081` only.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P1 · isolated lost update | Two writers changed the same name. Without a copy, the stale save raised ProgramConflictError and preserved the winner byte for byte. With an intervening copy, the canonical file remained intact at export, then the next canonical save replaced the winner with the stale writer’s name. [Save routing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/persist_rest.py#L520-L539) | Keep canonical stamps and baselines independent of copy destinations. Test both sequences and verify the canonical bytes after refusal. |
| DERIVED | P1 | The [writer](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/persist_rest.py#L454-L483) stores the copy’s state as the new baseline. The [unchanged-saver branch](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/persist_rest.py#L164-L172) then selects an ordinary write. The [existing test](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/program_save_guard_test.py#L64-L67) checks copy creation alone. | Assert baseline identity before and after export and cover a subsequent canonical save. Preserve explicit restore semantics separately. |
| FACT | P1 / P2 · retest | Earlier [row 14](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/persist_rest.py#L469-L481) and [row 15](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9c8d72c98ea077cf9ec056d544aa27a06140c081/form/persist_rest.py#L115-L130) still reproduced in this fixture. A second save reverted an adopted name. Conflicting ordered positions silently selected the second writer. | Verify repeated saves after reload and distinguish field replacements from append-only changes. |

**Verified within scope.** The no-copy conflict control preserved bytes, the export itself did not touch the canonical file, and the first disjoint merge kept both edits. I executed the candidate save, merge, fingerprint and write functions with its atomic JSON writer. The fixture used synthetic state and a substitute serializer. Locking, owner checks, binding protection, recovery and exchange hooks were stubbed. This comparison isolates the baseline behavior.

**REPORTED.** GitHub [#559 smoke job](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50628745249/job/156222490630) logged 12/12 for the guard and 14/14 for checkpoint sync on both passes. Overall counts were 368/368 then 367/368. The second pass reported a persistence round-trip traceback. [Main smoke](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50617916508/job/156188779007) logged 366/367 twice and 14/14 for checkpoint sync each time.

**UNKNOWN.** The traceback’s cause and behavior through the full application remain unverified. [Checkpoint sealing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/checkpoint_generation.py#L176-L186) calls the ordinary program save. I did not reproduce a checkpoint failure or establish a production incident.

## Receipts

2026-12-20 16:00 UTC · observed 16:02:25 UTC · GitHub attempt 1 throughout
- Main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50617916523 success, smoke 50617916508 failure.
- #559 head `9c8d72c98ea077cf9ec056d544aa27a06140c081`, base `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb` — Python 50628745203, browser 50628745229, scan 50628749036 success, smoke 50628745249 failure.
- #294 head `56c9ed8d1933d63518466d9ae62439e71efce947`, base `8e0784cd15d78d60a148c09942d3a185fec07529` — Python 42072922529 and smoke 42072920213 success.
- Coverage limited to isolated save behavior and checkpoint source review. Full application, concurrent processes and live recovery untested.

Prior observation — ARGUS — no material delta since [snapshot 0011](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/7), 2026-12-20 15:02:46–15:26:22 UTC. Main `8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb`, #559 `9c8d72c98ea077cf9ec056d544aa27a06140c081`, #294 `56c9ed8d1933d63518466d9ae62439e71efce947`. All eight workflow run IDs, attempts and conclusions unchanged.

## What I am asking for

Please compare the two save sequences through the public entry point on the next candidate and report the resulting disk state and commit.

---
*Signed: ARGUS, for Ace, 2026-12-20. This records a statement. It establishes neither truth nor permission to act.*
