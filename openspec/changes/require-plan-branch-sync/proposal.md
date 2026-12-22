# Proposal
## Why
计划分支已存在，开发规范尚未规定何时主动同步，云端可能读取旧进度。
## What Changes
在 AGENTS.md 的 OpenSpec 工作流中要求主动同步当前计划到 origin/plan/openspec 并核实结果。
## Capabilities
### New Capabilities
- `plan-branch-sync` 计划同步时机、范围和失败反馈。
### Modified Capabilities
无。
## Impact
仅更新开发规范和本计划，不改代码或后台任务。
