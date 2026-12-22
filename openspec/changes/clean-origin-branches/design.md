## Context
2026-12-22 实查 origin 共 201 个分支，182 个最新提交超过三周。

## Goals / Non-Goals
远端阶段只清理个人 fork，保留本地分支。两阶段均保留其他远端、默认分支和工作树使用中的分支。

## Decisions
执行时按最新提交的 committer 时间计算 21 天。核对 fork 和上游 PR 的来源仓库、分支及 SHA，排除同名分支后续新增提交造成的误判。检查是否已并入主线。开放 PR、保护分支及状态不明者暂留并列明。

## Risks / Trade-offs
本地阶段按顺序去重，匹配同名远端备份 SHA 的 167 个、另已并入 origin/main 的 9 个、另超过 21 天的 58 个。旧分支可能包含未合并的工作、历史备份或发布记录。先在 refs/backups/local-cleanup/ 下按时间和原名保存并验证提交，再复查工作树和 SHA，仅删除已确认且未变化的本地分支。可从备份重建分支。保留 main、plan/openspec、unified-conversation-followup 和近期未确认合并的 fix/chatModal、fix/chat-not-found-new-task。

旧分支可能有独有提交。在本地 Git 公共目录保存按时间分组的备份引用并逐个核对 SHA。用显式 force-with-lease 限定每个远端旧 SHA，若有变化跳过。误删时可从备份引用推回原名。
