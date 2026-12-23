# 统一对话体验与 main 功能对齐

## Why

原版对话将输入、历史、执行状态和插件生命周期集中在页面内。新版需要保留现有能力与权限边界，让会话切换、并发执行和断线恢复的结果可验证。

## What Changes

- 8.1 补充新版上下文用量与旧版视觉对齐，旧版仅修正浏览器语音按钮外观，不改变语音交互。

- 新版对话分四阶段优化底部单行操作栏、顶部操作、单次工具转后台控制和成功步骤聚合。减少配置占用的阅读空间，保留审批风险、运行状态和异常提示。范围见 [设计](design.md#新版会话操作区) 与 [任务第八节](tasks.md)。不修改后端接口、执行协议、任务归属、全局默认策略或旧版交互。

- 在同一聊天入口提供可回退的新版，保留 legacy 默认值和既有会话。
- 用稳定身份关联消息和工具实例，提供有界历史、结构化引用、可访问操作和首屏性能验收。
- 将 [原交接说明](../../../console/handoff/unified-conversation/README.md) 和 [续办清单](../../../console/handoff/unified-conversation/NEXT.md) 的工作范围归入 FC01–31。以 §789 为迁移点，按 [任务清单](tasks.md) 跟踪剩余现场验证。
- 排除新版草稿持久化、跨版本草稿交接、侧栏重写和默认版本切换。

## Capabilities

### New Capabilities

- `conversation-core` — 会话归属、执行恢复、历史与运行反馈
- `conversation-composer` — 指令、输入、附件、模型与结构化引用
- `conversation-rendering` — 富内容、消息操作与耗时
- `conversation-tools` — 审批、工作目录与后台任务隔离
- `conversation-plugins` — 插件建议和宿主扩展契约
- `conversation-interaction` — 响应式布局、焦点与欢迎页
- `conversation-performance` — 历史首屏可读时限与采样方法

### Modified Capabilities

无。仓库尚无对应主规格，本次首次登记现有行为和新增约束。

## Impact

涉及 console 的 ChatNext、conversation、conversation-host、插件宿主，以及后端会话历史、工具协调器和 shell 结果。保留旧客户端唯一匹配兼容性。此次迁移仅生成计划和证据，不部署服务、不改变 API 或运行配置。

补充：精简窄屏输入工具栏，避免展开设置时按钮移位，协调发送按钮与触控热区。

窄屏常驻上下文入口，避免查看用量时必须打开设置。

新版 Loop 展开面板对齐原版，保留新版收起入口与会话行为。

将停止本轮生成移到输入栏，保留追加指令能力。

按会话状态精简新版顶部，不改侧栏、旧版或输入栏。
