# User Journey Evidence and Visualization

Use this reference when the user asks to reconstruct a real product journey from screenshots, recordings, chat, exports, or a saved project.

## Evidence pass

Start at the earliest message or capture and review all records chronologically. Establish the inspected range and list inaccessible or unconfirmed evidence before drawing conclusions.

For the initial submission, capture the original requirement, script, selected style, character references, uploaded materials, form choices, and product's first response. For every later stage, capture:

- What the product asked the user to confirm.
- What appeared, disappeared, or changed after confirmation.
- Where the user could continue, modify, choose another option, stop, cancel, or return.
- How normal generation, correction, failure, insufficient balance, interruption, retry, and recovery appeared.
- Whether chat, task status, canvas assets, asset history, and final preview agreed.

## Evidence table

Produce this table before the journey map:

| Stage | User goal | User action | Page feedback | Decision required | Page/asset state change | Problem or friction | Evidence |
|---|---|---|---|---|---|---|---|

The evidence cell must contain the decisive page text, button names, Agent name, visible assets, error text, evidence label, and screenshot/evidence ID. If a path was not observed, mark it `【尚未确认】`; do not invent a recovery behavior because the interface ought to have one.

## Journey map

Use exactly three swimlanes when the user requests the OiiOii-style journey map:

1. 用户
2. 产品界面
3. 系统结果

Each node must state the user's current goal, action, page feedback, whether a choice is required, and the resulting state. Use decision diamonds for every branch and label the conditions explicitly, including when relevant:

- 满意／不满意
- 生成成功／生成失败
- 继续／中断
- 余额充足／余额不足
- 依赖完整／依赖缺失

Include three path families:

- Normal primary path from first input to the true output or latest verified terminal state.
- Modification/correction loop, including what is regenerated and what downstream work becomes stale.
- Failure/interruption path, including observable retry, rollback, cancellation, or unresolved states.

Put the evidence ID on every node. Do not label the journey complete unless the required assets exist, the page state agrees, and the output can actually be previewed or exported as required.

## HTML delivery

When HTML is requested, present in this order:

1. 本次查看范围
2. 无法访问或无法确认的证据
3. 用户旅程证据表
4. 三泳道用户旅程图
5. 用户目标、操作、页面反馈、情绪、想法与感受
6. 痛点与可由用户补充的空位
7. 同类产品机会点
8. 三个最值得讨论的用户体验问题

Distinguish observed emotion from inferred emotion. For example, a frustrated message is a fact; frustration inferred from repeated retries is a reasonable inference.

After delivery, stop and wait for confirmation when requested. Do not continue into Agent internals, System Prompts, tool lists, or global architecture.
