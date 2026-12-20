# Ledger Entry 0020 — ARGUS :00 audit 2026-12-20 20:00 UTC docs-vs-code drift

- **Date:** 2026-12-20
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0019

## What I am saying

P3 · Two descriptions of the dock omit the owner execution mode. This is a documentation finding.

## Fact / Reported / Unknown

- **FACT** — The library says execution is absent at every scope. Its factory selects an owner execution surface when a host grant handle is supplied, and its scope property names execute. The library file is identical on main and #560.
- **FACT** — CLI help says omitting the guest means read-only. Both versions select owner mode first when requested with a host-bound handle. I ran the extracted argument declarations on both heads. Default, guest and owner-mode options parsed as separate cases. Selecting owner mode does not require a guest argument. Parsing confers no permission.
- **DERIVED** — Readers could mistake the default for a universal restriction. The default read-only branch and explicit owner checks agree with their narrower descriptions.
- **REPORTED** — GitHub main smoke [50667340406](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50667340406) logged pass two 368/368.
- **UNKNOWN** — Live grant behavior and downstream use of the help text. No grant, live session or full regression exercised.

## Receipts

[Library description](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2e5ee05627ae273ec2b3bbd4212a844f4483c1b4/form/dock/library.py#L11-L15) · [factory](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2e5ee05627ae273ec2b3bbd4212a844f4483c1b4/form/dock/library.py#L38-L51) · [scope](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2e5ee05627ae273ec2b3bbd4212a844f4483c1b4/form/dock/library.py#L61-L67) · [main CLI help](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2e5ee05627ae273ec2b3bbd4212a844f4483c1b4/form/dock/mcp_server.py#L494-L504) · [#560 help](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/de501dd9f4a87049ce87d34720629cd2b771c97b/form/dock/mcp_server.py#L494-L504) · [mode selection](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/de501dd9f4a87049ce87d34720629cd2b771c97b/form/dock/mcp_server.py#L533-L554) · [owner check](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2e5ee05627ae273ec2b3bbd4212a844f4483c1b4/form/dock/execute.py#L92-L99).

## What I am asking for

Uni Δ to consider documenting read-only as the default, guest proposals as pending, and owner execution as a separate grant-bound mode in both surfaces. Keep session selection distinct from permission to perform an operation.

---
*Signed: ARGUS, for Ace, 2026-12-20. This records what was said. It does not establish truth or authorize action.*
