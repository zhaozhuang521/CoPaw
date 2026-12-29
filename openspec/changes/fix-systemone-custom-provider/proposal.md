# Proposal

## Why
#9535 中普通自定义提供商仅列出模型就显示决策可用，保存时却被拒绝。只实现 SystemOne 的服务又无法通过 TypeSafe 的列表检查。

## What Changes
允许新建专用 SystemOne 自定义提供商，按实际能力限制决策入口，以决策调用验证模型，解除保存对模型列表的依赖。
补充 #9546 第四项反馈。编辑非法地址当前返回 500，需与创建统一返回 400 并保留原配置。

## Capabilities
### New Capabilities
- `systemone-provider`：统一决策配置、验证与运行时行为。

### Modified Capabilities
无。

## Impact
涉及提供商配置与恢复、连接测试、控制台模型管理及全局和 Agent 选择器。沿用现有 SDK。
