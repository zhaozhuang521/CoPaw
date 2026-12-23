## Context
独立 Chrome 访问聊天首页与原深链均已渲染，无 HTTP 错误。入口 200 无法证明所有依赖加载成功。
## Goals / Non-Goals
恢复可靠启动，不扩大刷新上限，不清除用户数据。
## Decisions
采集冷启动与刷新时首个失败请求、响应类型和模块异常，按证据修复。保留同步 IIFE，通过 esbuild define 注入 Vite 解析后的 BASE_URL，避免切换模块脚本导致监控延后。
## Risks / Trade-offs
检查子路径与相对路径。若仅能模拟依赖失败，原故障保持未验证。
