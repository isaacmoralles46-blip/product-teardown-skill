# Evidence and Inference Method

Use this method when reconstructing a product from hands-on use, screenshots, recordings, exports, or incomplete documentation.

## Evidence register

Keep a compact register with these fields:

| Field | Meaning |
|---|---|
| ID | Stable identifier: `E01`, `E02`, ...; screenshots may also keep `S01`, `S02`, ... |
| Time | Observation or capture time, including timezone when relevant |
| Surface | Page, screen, modal, API response, export, or document |
| Trigger | User or system action that produced the state |
| Observation | What is directly visible or returned |
| Supports | Claim, transition, or contract supported by the evidence |
| Limits | What the evidence does not prove |

Use `H01`, `H02`, ... for hypotheses and `Q01`, `Q02`, ... for unresolved questions. Link each hypothesis to supporting evidence and assign confidence:

- High: directly observed repeatedly or confirmed by first-party documentation.
- Medium: strongly implied by several consistent signals.
- Low: plausible but supported by one weak or indirect signal.

Never present a hypothesis as a discovered implementation detail.

For page-based teardowns, attach one of the exact conclusion labels to every material claim:

- `【页面事实】`: directly visible page text, component, asset, state, error, or operation result.
- `【合理推断】`: a bounded conclusion derived from named evidence; state what would falsify it.
- `【尚未确认】`: insufficient, contradictory, inaccessible, or implementation-hidden evidence.

In each evidence row, quote or transcribe the minimum decisive page text and include visible button names, Agent names, asset names, error text, and screenshot IDs. Do not replace precise evidence with a narrative summary.

## State reconstruction

For each important stage, capture:

- Entry condition and required inputs.
- Visible controls and available choices.
- Action taken and immediate response.
- Artifact or state produced.
- Completion criterion and downstream handoff.
- Revision, cancellation, error, timeout, or recovery behavior.
- Persistence: whether the result appears in history, assets, projects, or versions.

Represent the journey as transitions when useful:

`state + trigger -> next state + artifact + confirmation`

A CTA only proves that an action is offered. A progress state only proves work is pending. A preview is not necessarily a saved or exported result. A warning or empty library can contradict an apparent success state and must be reported.

Inspect the surfaces together rather than treating chat as the sole truth source:

- Chat text and displayed Agent identity.
- Buttons, forms, selectors, confirmation cards, and disabled controls.
- Character, scene, prop, storyboard, image, video, and audio cards.
- Canvas connections, current task, asset history, project versions, and library entries.
- Error, insufficient-balance, safety, failure, cancellation, retry, preview, editing, and download states.

When the surfaces disagree, record every visible state and use only the narrow conclusion shared by the evidence. Never silently prefer the Agent message, task panel, canvas, asset library, or preview.

## AI and agent contract reconstruction

For every visible or inferred automated actor, record:

| Field | Question |
|---|---|
| Role | What responsibility does this actor own? |
| Inputs | Which user intent, configuration, context, and upstream artifacts enter? |
| Tools/models | What is visibly named, or what capability is only inferred? |
| Output | What artifact or state is produced? |
| Done condition | What proves this stage is complete? |
| Handoff | Which actor or stage consumes the output? |
| Human gate | Where can a user approve, edit, retry, or stop? |
| Failure behavior | What blocks progress and how is it repaired? |

Look for orchestration evidence in role labels, stage changes, tool traces, inherited settings, generated assets, dependency warnings, and confirmation gates. Do not infer a multi-agent architecture merely from anthropomorphic labels.

Public “planning complete” or “thinking complete” text may support a summary of visible functional judgment. It never supports hidden chain-of-thought, an undisplayed tool call, or an internal implementation claim.

## Screenshot discipline

Capture only high-signal states. Prefer one image that proves a transition or contradiction over many decorative screens. Preserve original images without cropping or annotation; create derived annotated copies only when explicitly useful.

Recommended filename:

`<stage>-<sequence>_E<id>_<short-description>.<ext>`

Example: `04-01_E07_scene-multiview-blocker.png`.

An evidence index should map filename, original source, stage, observation, supported claim, and limitations. Cross-reference the same evidence ID in journey maps, agent contracts, and conclusions.

## Contradictions and gaps

When signals conflict, preserve both and explain the narrowest valid conclusion. Examples include:

- A generated preview exists, but the asset history is empty.
- A stage says complete, but required audio or export artifacts are missing.
- Documentation promises a feature that is unavailable in the tested plan or region.

Do not smooth contradictions into a single story. They are often the most valuable product findings.
