# 同步主线并保留统一对话的任务归属

## Why

当前分支与 upstream/main 从 287dde136 分叉。上游新增 8 个提交，其中 #9207 改变后台任务生命周期，直接合并会在 4 个文件产生冲突，停止会话时还可能误取消其他工具。

## What Changes

- 将 upstream/main 的 d11325444 集成到基于 a992723dc 的本地候选分支，保留双方功能和测试。
- 协调前台工具停止、持久任务取消、嵌套委派及结果通知，验证预算去重和旧客户端行为。
- 检查其他上游变更及自动合并结果，完成回归和评审后再决定是否发布。

## Capabilities

### New Capabilities
- `conversation-task-ownership`: 规定前台工具、转后台的工具实例和持久 Agent 任务之间的停止与投递边界。

### Modified Capabilities

无已归档规格变更。

## Impact

涉及后端 Console 路由、频道、Agent 工具、任务存储及协调器，前端涉及插件 SDK 和现有对话入口。保留 legacy 默认值。原 unified-conversation 的 FC24、FC31 独立待验，本计划不代签、不归档、不推送。
