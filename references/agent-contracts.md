# Agent Contracts and Global Data Flow

Use this reference when the user asks which Agents actually appeared and how they exchange input, tools, state, assets, and tasks.

## Identify actors chronologically

Do not start from an assumed architecture or fixed number of Agents. From the earliest record, identify:

- Displayed Agent name for each reply or stage.
- When it joined, who or what triggered it, whom it replaced, and whom it handed off to.
- Whether it was re-entered after user feedback.
- Expected stages where no visible Agent appeared.
- Whether a name denotes an executing Agent, a UI container, a team label, or an unknown role.

An Agent plan is not an executed tool call. Confirm execution only through a tool result, asset change, state change, error, or page result.

## Six input sources

For every Agent, inspect and label each available input by exactly one source type:

1. `用户当前输入`: original request, script, choices, feedback, modification, approval, continuation, interruption, uploads, images, voice, or other material.
2. `用户长期信息`: interface language, membership, balance, user asset library, saved characters, Face ID, voice, project versions, permissions, or defaults. Mark as fact only when visible and never expose credentials or sensitive identity data.
3. `项目全局上下文`: project basics, script, duration, ratio, dialogue language, style, emotional/visual keywords, characters, scenes, props, storyboards, references, model, resolution, task state, confirmations, errors, versions, and generated assets. Do not assume every field exists.
4. `上游 Agent 输出`: producer, fields, structured objects, media assets, statuses, and how the current Agent uses them. State whether upstream edits require re-execution.
5. `平台公共资产`: style library, templates, user/public asset library, model capabilities and limits, film knowledge, prompt templates, safety, copyright, billing, duration, and resolution rules.
6. `工具或运行时结果`: image/video/audio result, safety block, insufficient balance, interruption, tool failure, write failure, history, retry, and asset references.

Use `【页面事实】`, `【合理推断】`, or `【尚未确认】` for every input.

## Observable judgments

Summarize functional decisions only, never hidden reasoning:

- Problem owned and required information.
- Next-step selection and auto-continue conditions.
- User confirmation gate and mandatory stop conditions.
- Handling of modifications, failures, retries, interruption, and completion.
- Whether output quality was actually validated or merely asserted.

## Tools

Create a tool table for each Agent. Use the displayed name only when the page shows it. Otherwise use a capability name such as `读取项目上下文`, `生成角色主图`, or `生成视频`, followed by `（功能命名，并非官方工具名）`.

| Tool/capability | Evidence level | Preconditions | Observable input | Observable result | State/asset effect | Failure/retry evidence |
|---|---|---|---|---|---|---|

Never invent API identifiers, parameters, return schemas, retries, cost behavior, or model providers.

## Outputs

Inspect five output classes:

1. User-facing reply: plan, result, error explanation, and modification advice.
2. Page interaction: buttons, forms, options, confirmation cards, errors, and preview entry.
3. Asset: script, image, Face ID, multiview, scene, prop, storyboard, video, audio, or history.
4. Global write: field, status, reference, version, confirmation, error, and success/failure state.
5. Handoff: downstream Agent, task, start condition, required user confirmation, fields, and assets.

## I/O contract card

Use this fixed structure for each Agent:

1. Agent：名称
2. 核心目标
3. 触发条件
4. 输入信息（按六类来源）
5. 可观察判断
6. 调用工具
7. 输出信息（用户回复／页面组件／结构化字段／视觉音视频资产／状态／下游任务）
8. 全局上下文读写
9. 完成条件
10. 异常与重试
11. 尚未确认的问题

For global context read/write, include:

| Field/object | Read/write | Producer | Consumer | Update timing | Evidence level | Evidence |
|---|---|---|---|---|---|---|

## Global data flow

After all cards, build a producer-consumer table and explicitly test:

- Whether the same data has multiple versions.
- Whether chat, task, canvas, history, asset library, and preview agree.
- Whether character, scene, prop, and storyboard use stable references.
- Whether upstream edits automatically invalidate downstream assets.
- Whether fields appear write-only or read-only.
- Whether an Agent claimed completion without a matching global state or asset.

## Delivery order

1. 查看范围与证据缺口
2. Agent 清单
3. 每个 Agent 的 I/O 契约卡
4. 工具总表
5. 全局上下文字段表
6. 数据生产者—消费者关系表
7. Agent 输入—判断—工具—输出—交接流程图，并注明能力边界
8. 事实、推断和未知事项清单
9. 最值得继续验证的五个问题

If the user asked only for contracts, stop here. Do not write full System Prompts until the user selects and confirms a target Agent.
