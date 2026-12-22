# Proposal
## Why
云端需要共享计划，公开代码分支需保持独立，避免维护重复的代码快照。
## What Changes
在 Fork 的孤儿分支 plan/openspec 发布脱敏计划和根规范，通过独立工作树定时同步。保留原私有备份。
## Capabilities
### New Capabilities
- `private-spec-sync` 独立维护计划及开发规范。
### Modified Capabilities
无。
## Impact
新增公开分支、同级工作树、两个本地软链接及用户定时任务。代码分支不变。
