# Product Teardown Report Template

Adapt this template to the user's decision. Remove empty or low-value sections.

## 1. Executive summary

- One-sentence product thesis.
- Primary user and job-to-be-done.
- Core value mechanism.
- Most important strength, weakness, and opportunity.
- Overall confidence and major evidence constraint.

## 2. Scope and method

- Product, version or date, platform, account or plan, region, and tested scenario.
- Sources and direct-interaction coverage.
- What was not tested.

## 3. Positioning and value proposition

| Dimension | Finding | Evidence/confidence |
|---|---|---|
| Target user |  |  |
| Job-to-be-done |  |  |
| Promise |  |  |
| Substitute |  |  |
| Differentiation |  |  |

## 4. Primary value journey

| Stage | User intent/input | Product action | Output/state | Gate or failure | Evidence |
|---|---|---|---|---|---|

Call out the shortest path to value, first meaningful value, repair loops, and true terminal state.

## 5. Core mechanics

Explain the loop or system that turns inputs into value. Include a state diagram or flow only when it clarifies dependencies or branches.

For AI products, add an agent contract table:

| Actor/stage | Input | Tool/model | Output artifact | Done condition | Handoff | Human gate | Failure behavior |
|---|---|---|---|---|---|---|---|

Separate observed tooling from inferred architecture.

## 6. Information and asset model

Describe important entities and relationships: user, workspace, project, job, asset, version, history, permission, export, and billing object. Note what persists and what appears ephemeral.

## 7. Experience assessment

Cover onboarding, defaults, clarity, cognitive load, progress visibility, trust, controllability, revision, recovery, and accessibility only where evidence exists.

## 8. Business model and defensibility

| Question | Finding | Evidence/confidence |
|---|---|---|
| Monetization trigger |  |  |
| Packaging logic |  |  |
| Cost drivers |  |  |
| Retention mechanism |  |  |
| Growth loop |  |  |
| Defensibility |  |  |

Use ranges or qualitative logic when financial inputs are unavailable. Do not invent unit economics.

## 9. Friction and opportunities

| Rank | Evidence-backed problem | Affected user/stage | Root cause hypothesis | Recommendation | Impact | Confidence | Effort |
|---|---|---|---|---|---|---|---|

Each recommendation must explain the improvement mechanism. Distinguish a quick usability fix from a strategic product bet.

## 10. Evidence gaps and next tests

- Unresolved questions (`Qxx`).
- Hypotheses (`Hxx`) and the evidence needed to confirm them.
- Untested plans, roles, devices, regions, or failure cases.
- The next three investigations with the highest information value.

## Appendix: evidence index

| ID | Artifact/source | Observation | Supports | Limits |
|---|---|---|---|---|
