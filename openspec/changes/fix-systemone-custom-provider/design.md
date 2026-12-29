# Design

## Context
main 56acedc32 的 OpenAIProvider 对决策模型只检查提供商，validate_decision_provider 另行要求 SystemOne 和 evaluate。

## Goals / Non-Goals
支持独立决策端点。保留原聊天配置，不自动迁移或推断第三方路径。

## Decisions
- 在编辑接口将 SystemOne 地址校验异常映射为 HTTP 400，使用安全的固定提示。沿用现有快照校验后再写入的流程，保留 404 和其他内部错误语义。跨类型检测状态复用另行处理。
- 新建时显式选择 SystemOne，持久化受限类型并在创建、试连和重载时复用 TypeSafeProvider。后端按实际实现返回能力，保留槽位校验。
- 保留用户路径前缀，末尾 /v1 只拼一次。沿用鉴权、自定义头、超时和异步资源释放。
- 内置 TypeSafe 与自定义 SystemOne 均允许先保存配置再手填模型，列表发现可选。保存不标记可用，测试用指定模型 evaluate，失败显示脱敏原因。
- 管理和选择共享能力判断。历史不支持项可删除并提示另建提供商，清除误导性可用展示。

## Risks / Trade-offs
混合服务需单独配置决策提供商，避免聊天与决策地址相互覆盖。显式测试可能计费，不在保存时自动调用。
