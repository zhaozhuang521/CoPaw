## Why
个人 fork 已有 201 个分支，历史分支影响查找。

## What Changes
先清理 origin 上已合并、PR 已关闭或超过 21 天无提交的分支，再单独确认并清理本地历史分支。两阶段均先保存可恢复副本。

## Capabilities
### New Capabilities
- branch-cleanup 用于筛选并验证远端删除结果。

## Impact
涉及个人 fork、本地分支与备份。本地清理不再删除远端分支。
