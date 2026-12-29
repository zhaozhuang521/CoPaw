# Spec Delta

## Purpose
让用户能够配置仅提供 SystemOne 决策接口的第三方服务，并使模型测试、默认模型和智能体模型选择与运行时实际支持的协议保持一致。

## ADDED Requirements

### Requirement: SystemOne configuration
The system SHALL support dedicated custom SystemOne providers and optional model discovery.

#### Scenario: Endpoint without model list
- **WHEN** 内置 TypeSafe 或自定义 SystemOne 端点的模型列表返回 404
- **THEN** 允许保存配置并手动添加决策模型，保存本身不标记测试成功

#### Scenario: Reload and use
- **WHEN** 用户在全局或 Agent 保存自定义 SystemOne 决策模型并重载
- **THEN** 运行时可解析该模型并向配置的决策端点发起调用

#### Scenario: Invalid SystemOne address
- **WHEN** 创建或编辑自定义 SystemOne 服务时提交无效地址，例如 `wrong`
- **THEN** 两个接口均返回 HTTP 400 并提示地址错误，编辑失败后当前配置和重载后的配置均保持原值

### Requirement: Decision capability and verification
The system SHALL restrict decision choices to capable providers and require a successful decision probe for live availability.

#### Scenario: Legacy unsupported model
- **WHEN** 普通自定义提供商可列出模型但不支持决策
- **THEN** 禁止新增决策项，两个选择器均排除旧项，测试不报可用，直接保存槽位返回明确错误且原值不变

#### Scenario: Probe result
- **WHEN** 用户测试支持协议的决策模型
- **THEN** 仅指定模型决策调用成功时显示可用，鉴权失败、超时或响应无效时显示失败原因
