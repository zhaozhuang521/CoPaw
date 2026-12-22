## Context
669e5ab32 上另有 7 个本地 Python 运行时文件触发告警，Git 未跟踪它们。
## Goals / Non-Goals
修复受控文件格式，保留文档语义、表格和测试断言。
## Decisions
按项目 Prettier 输出应用最小补丁，在干净副本中用锁文件安装依赖，执行 CI 同款检查。
## Risks / Trade-offs
检查 Markdown 表格及代码块差异。若发现独立类型错误，另行确认范围。
