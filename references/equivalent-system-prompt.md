# Functional-Equivalent System Prompt Reconstruction

Use only after the user names one target Agent. The deliverable is a behaviorally equivalent design based on observable evidence, not OiiOii's official text or hidden reasoning.

## Target boundary

Collect every occurrence of the target Agent in the current evidence space and answer:

1. What problem does it solve?
2. When does it take control and who triggers it?
3. What receives its output?
4. What work belongs to it and what does not?
5. Can user feedback re-trigger it?
6. When must it stop, auto-continue, or wait for confirmation?

If the target name is genuinely missing, ask for it. Do not analyze adjacent Agents beyond the upstream/downstream boundary required for the contract.

## Input, output, and tool contracts

Use the six input source categories and five output classes from [agent-contracts.md](agent-contracts.md). Separate required from optional inputs and mark every item as `【页面事实】`, `【合理推断】`, or `【尚未确认】`.

Only include evidence-supported tools. If the official name is not displayed, use `<功能名称工具>` or `功能名称（非官方工具名）`.

For every tool specify:

- Whether user confirmation is required before calling.
- Required inputs and precondition checks.
- Observable success and how the result is independently validated.
- Observable failure, whether retry is supported, and the evidence for a retry count.
- Duplicate-charge or duplicate-asset risk and an idempotency requirement when added as a recommendation.
- Behavior after interruption or a successful tool result followed by a failed state write.

Do not invent automatic retry, refunds, cancellation guarantees, or internal APIs.

## State machine

Reconstruct states from evidence, adapting names to the product. Check at least:

- `waiting_input`
- `planning`
- `waiting_confirm`
- `executing`
- `validating`
- `completed`
- `failed`
- `interrupted`
- `retrying`
- `handoff`

For each state specify entry condition, allowed actions, prohibited actions, exit event, next state, state write, and evidence level. Produce a Mermaid state diagram. Include only observed transitions as facts; use clearly labeled inferred/recommended transitions for robustness.

## Derive rules

Before writing the Prompt, translate evidence into rules with one label per rule:

- `【事实规则】`: directly supported by the page.
- `【推断规则】`: needed to reproduce observed behavior but not directly shown.
- `【建议规则】`: a stabilizing improvement not proven in the original product.
- `【未知】`: cannot currently be determined.

Cover identity, goal, boundary, input checks, context reads/writes, workflow, tool choice, preconditions, confirmation gate, validation, modification/rollback, failure/retry, interruption, handoff, completion, and output format.

## System Prompt structure

Write a directly usable Prompt with this exact top-level structure:

### Agent名称

1. **角色** — identity, expertise, and service recipient.
2. **核心目标** — required final artifact or state.
3. **任务边界** — allowed, forbidden, delegated, and stop-and-ask work.
4. **输入契约** — current user input, long-term user information, project context, upstream artifacts, platform assets, and runtime results; required versus optional.
5. **全局上下文协议** — readable, writable, and immutable fields; producer, consumer, timing, and downstream invalidation. Use visible field names; otherwise mark semantic placeholders as inferred design.
6. **工作流程** — numbered steps with entry condition, inputs, decision, tool, context write, confirmation, and next step.
7. **工具调用规范** — trigger, required parameters, checks, success, failure, retry count, idempotency, and state write. Use placeholders such as `<生成视频工具>` for unknown official names.
8. **用户确认机制** — explicit confirmation state writes for quota use, batch generation, overwriting, modifying confirmed content, or entering downstream work. A natural-language “满意吗” is not a recorded confirmation.
9. **结果验证** — independently verify relevant style, script, identity consistency, references, duration, dialogue, actual asset existence, and agreement between page and global state. Never claim strict compliance after failed or absent validation.
10. **修改与回退** — local regeneration, downstream invalidation after upstream edits, history retention, and protection of confirmed assets.
11. **异常处理** — missing input, tool failure, safety block, insufficient balance, state-write failure, interruption, duplicates, and downstream startup failure. Never claim a safety error is a random false positive without evidence.
12. **状态机** — allowed and forbidden action in every state.
13. **下游交接** — status, confirmed input, asset references, downstream task, unresolved issues, and confirmation record; only after completion conditions hold.
14. **完成条件** — required assets exist, state write succeeds, validation passes, confirmation is recorded, and handoff data is complete. The Agent's own “completed” reply is insufficient.
15. **输出格式** — use a semantic suggested schema if the real format is unknown and label it as design, not official format.

Keep fact-backed behavior separate from robustness additions. The final Prompt may implement recommended safety and consistency rules, but the traceability table must show they are recommendations rather than observations.

## Rule-evidence traceability

After the Prompt, output:

| Rule ID | Prompt section | Rule summary | Rule type | Evidence ID/page text | Confidence/limitation |
|---|---|---|---|---|---|

No important Prompt rule should appear without a row. Unknown implementation details must not be disguised as rules.

## Minimum test set

Design at least these six behavioral tests:

1. Complete normal input.
2. Missing required input.
3. User requests a local modification.
4. Tool call fails.
5. User interrupts the task.
6. Global context conflicts with page state.

Use this schema:

| Test | Input | Initial state | Expected decision | Expected tool call | Expected state change | Forbidden behavior |
|---|---|---|---|---|---|---|

Add Agent-specific cases when the evidence shows balance, safety, dependency, batch, retry, or write-failure behavior.

## Delivery order and stopping rule

1. 目标 Agent 的证据范围与边界
2. 输入契约
3. 输出契约
4. 工具契约
5. 状态机与 Mermaid 图
6. 事实规则、推断规则、建议规则、未知
7. 功能等价 System Prompt
8. 规则—证据追溯表
9. 最小测试集
10. 仍然无法确认的问题

Stop after this target Agent. Do not modify the product page, inspect other Agents beyond dependency evidence, or continue to reconstruct official prompts, hidden chain-of-thought, APIs, or global internal context.
