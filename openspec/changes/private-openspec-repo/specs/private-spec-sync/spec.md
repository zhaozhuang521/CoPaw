# Spec Delta
## Purpose
让本地和云端开发环境通过独立工作树共享可公开的需求、计划和开发规范，同时保持代码分支与上游拉取请求不包含计划文档或开发者本地配置。
## ADDED Requirements
### Requirement: Standalone public plans
The Fork SHALL isolate sanitized planning files on the orphan branch plan/openspec.
#### Scenario: 独立读取
- **WHEN** 新环境检出计划分支
- **THEN** 仅含根规范和 openspec，计划可读取，历史不包含代码或私有提交
#### Scenario: 定时同步
- **WHEN** 本地计划发生可发布的变化
- **THEN** 只更新计划分支，无变化不提交，内部链接和凭据不得发布
#### Scenario: 分叉
- **WHEN** 远端独立更新
- **THEN** 暂停并记录，保留两端内容
