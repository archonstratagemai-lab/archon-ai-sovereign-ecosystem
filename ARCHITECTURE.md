# Architecture

## Principles

1. **Complete sovereignty.** Offline full-function core on owner hardware; online may enhance, never gate.
2. **Human governs, AI operates.** Operators draft and propose. Sending, publishing, spending, deleting, and customer delivery require explicit human approval.
3. **Proof before claims.** Every claim carries evidence, limits, a falsifier, and a review date. Partial is labeled partial.
4. **Clean-room building.** Study replicable mechanics, build original implementations. No copied branding, copy, code, or assets.
5. **Exit always possible.** Data exports, backups, and offline operation are designed in, not added later.

## Layers

```mermaid
flowchart TD
    Owner[Human owner: approvals, kill switch] --> Gate[Approval gate]
    Gate --> Ops[AI operators: read, draft, propose]
    Ops --> Core[Offline core: local models, files, simulators]
    Ops --> Multi[Multimodal surfaces: text, voice, video, virtual, interactive]
    Core --> Ledger[Proof Ledger: evidence, limits, falsifiers]
    Multi --> Ledger
    Ledger --> Owner
    Online[Online services: optional enhancement only] -.-> Ops
```

## Multimodal surfaces

- **Text:** operator drafts, knowledge base answers, audit and research documents
- **Voice:** mentor narration, voice readout, captions on every lesson
- **Video:** short-form and long-form lesson/content pipelines with approve-before-post
- **Virtual:** phone-usable virtual training chamber with tap-to-travel stations, no headset required
- **Interactive:** working simulators with rubrics and Socratic feedback, not passive reading

## Data rule

Personal and business lanes stay separate. Secrets, keypairs, tokens, and member/customer records never enter public repositories.
