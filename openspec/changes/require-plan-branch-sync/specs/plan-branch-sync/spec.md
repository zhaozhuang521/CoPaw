# Spec Delta
## Purpose
让参与项目的开发代理在创建或修订计划、更新进度和完成归档时主动同步当前需求，使云端能读取最新记录，并保持代码分支与其他需求的改动独立。
## ADDED Requirements
### Requirement: Proactive plan synchronization
Agents SHALL publish current plan changes to origin/plan/openspec and verify the remote result.
#### Scenario: 计划变更
- **WHEN** 计划创建或修订通过校验、任务进度更新或完成归档
- **THEN** 无需用户提醒，检查公开内容后同步本次变更并核对远端，不夹带无关改动
#### Scenario: 无法安全同步
- **WHEN** 存在敏感内容、远端冲突或推送失败
- **THEN** 保留本地变更并报告原因，不强推或声称已同步
