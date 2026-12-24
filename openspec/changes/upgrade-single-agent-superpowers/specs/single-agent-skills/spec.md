# Spec Delta

## Purpose

确保项目技能升级后仍由当前代理独立完成需求分析、开发、评审和验证，保留现有的规格审批流程、项目约束与其他技能配置。

## ADDED Requirements

### Requirement: 单代理技能集
项目 Superpowers 技能 MUST 仅提供单代理路径，遵循项目规则。

#### Scenario: 加载技能
- **WHEN** 新会话加载项目技能
- **THEN** 两个专用委派技能均不存在，其他十二个原有技能可发现，启动钩子可用

#### Scenario: 计划与评审
- **WHEN** 使用需求分析、计划、执行、评审或技能编写流程
- **THEN** 当前代理自行检查，不委派，不绕过 OpenSpec 确认、不自动提交业务代码
