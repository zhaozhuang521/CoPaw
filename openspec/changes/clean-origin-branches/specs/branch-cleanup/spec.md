## Purpose
在个人 GitHub fork 中识别历史分支，保留仍在使用的工作，并确保每个删除的分支都有可以核对和恢复的本地记录。

## ADDED Requirements

### Requirement: Select and safely remove eligible branches
远端阶段 SHALL 仅删除符合任一清理条件且已验证备份的 origin 非保护分支。

#### Scenario: Eligible branch
- **WHEN** 分支已并入主线、当前提交对应 PR 已合并或关闭、或最新提交已超过 21 天，且无保留条件
- **THEN** 备份并核对后删除，再查询远端确认消失

#### Scenario: Preserve ongoing work
- **WHEN** 分支是默认分支、被工作树占用、有关联开放 PR、受保护、状态无法确认或远端 SHA 变化
- **THEN** 保留并报告原因，不删除本地分支或其他远端分支

### Requirement: Clean local branches separately
本地阶段 SHALL 仅清理经过确认和备份的闲置本地分支。

#### Scenario: Local candidate
- **WHEN** 本地分支匹配已删除的同名远端备份提交、已并入主线或超过 21 天无提交，且无保留条件
- **THEN** 校验本地备份后删除，核对原名与提交可恢复，保留远端备份

#### Scenario: Local exclusions
- **WHEN** 分支在保留名单、被工作树占用、有关联开放 PR、发生变化或备份失败
- **THEN** 跳过并报告，保持工作树内容不变
