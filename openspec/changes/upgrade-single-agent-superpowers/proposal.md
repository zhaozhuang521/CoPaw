# Proposal

## Why

项目技能落后于上游，直接安装又会引入违反项目规范的委派步骤。

## What Changes

以 Superpowers v7.1.0 为基线升级已有技能，删除 dispatching-parallel-agents 和 subagent-driven-development，其余保留单代理功能。

## Capabilities

### New Capabilities
- `single-agent-skills`: 项目技能只在当前会话执行，遵循 OpenSpec 审批和项目规范。

### Modified Capabilities
无。

## Impact

仅限项目本地 Superpowers 技能。保留启动配置、第三方链接和全局技能，不改应用代码。
