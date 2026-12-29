# #9535 实施与验收交接

已批准方案 A。业务基线 main 56acedc32。独立 SystemOne 提供商复用 TypeSafe SDK，已有聊天提供商保持原协议，历史误标模型需在新提供商手动配置。

## 回归证据

- macOS，Python 3.11。修复前 test_provider_manager.py 新增三项测试分别复现 unsupported、provider_only 成功误报及 TypeSafe 保存前要求列表检查。中途修正 SDK 返回值读取，使用 content 校验二元答案。
- pytest 覆盖 tests/unit/providers、tests/unit/app/routers/test_providers*.py、test_session_thinking.py、test_decision_model_tool_gate.py。1554 通过，1 个既有大小写敏感文件名测试因文件系统限制跳过。最后增强 404 断言后定向复跑 3 项通过。test_custom_systemone_roundtrip 覆盖编辑、全局保存、重新加载、Agent 共用校验、运行时解析、列表 404 后带路径前缀与请求头的决策成功。test_typesafe_evaluation.py 覆盖鉴权、超时、无效及缺失答案。
- Node 22，Vitest 覆盖 Settings/Models、Chat/ModelSelector、AgentModelCard、provider.contract 和 locales。首轮两处旧测试数据缺少能力声明，已补齐并保留断言。补全配置弹窗类型后，36 文件 472 项通过，tsc -b --noEmit、改动 TS 文件 Prettier 和 git diff --check 通过。

## 浏览器与边界

隔离 Chrome、Vite、FastAPI 模型路由与临时存储。SDK 使用模拟传输，其他非模型接口模拟，侧栏会话加载提示不作为验收结果。桌面创建自定义 SystemOne、手填模型、成功与 401 提示、全局选择后刷新保持、内置 TypeSafe 保存返回 200 且无列表预检。390 和 768 像素视口检查模型管理与添加弹窗，页面无横向溢出。临时服务已停止。

Agent 保存由控制台自动化与后端共享校验覆盖，未在完整部署端到端验证。未使用第三方真实凭据，真实厂商兼容性未验证。

## 上游交付

经授权已推送 fix/9535-systemone-custom-provider，远端核对提交 ce8f4e69ad9a88a484fc24fc1fc98c1cdbcb51c2。已创建 [PR #9546](https://github.com/agentscope-ai/QwenPaw/pull/9546) 至上游 main，通过 Fixes #9535 关联。创建时为 Open，CI 结果待核实。
