# Design
## Context
私有仓库已保存早期计划。完整代码镜像已取消，公开仓库忽略根规范与 openspec。
## Goals / Non-Goals
仅向 Fork 的 plan/openspec 发布计划和规范。保留现有代码分支、上游和原私有备份。
## Decisions
创建无父提交的分支并挂载到同级 CoPaw-Plans。原工作区使用相对软链接。使用独立提交邮箱和本地 Git clean 过滤内部链接，发布前检查暂存内容。macOS 用户级 launchd 每五分钟检查，远端独立修改时暂停。
## Risks / Trade-offs
内容公开且留有历史。云端需要另挂工作树；内部链接仅留本地备份和工作副本。禁用旧镜像任务，保留可恢复备份。
