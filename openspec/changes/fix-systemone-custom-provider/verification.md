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

## PR #9546 回归修正与复验

- 沿用原计划范围，业务基线 `ce8f4e69a`。列表返回已注册插件的真实决策能力；模型池限制不兼容的单启和批量启用，全局与 Agent 聊天槽位拒绝错误旧条目；本地探测保留检查连接的生命周期，不启动或重启运行时。双协议服务仍可聊天，不主动重写用户配置。工作区业务补丁未提交或推送。
- macOS / Python 3.11：修复前新增后端 8 项和前端 1 项按预期失败。首次扩大测试时 `TestGetInfoClassIdentity.test_get_info_with_foreign_models` 发现旧模型对象缺少类型；保留原有聊天默认语义后受影响的提供商、路由、决策服务和 SDK 插件套件复跑 1603 通过、1 跳过（文件系统不支持仅大小写不同的文件名）。已注册插件的探测覆盖 200 和 503，断言只借用一次检查连接并释放客户端。
- Node 24 / Vitest：设置、聊天选择器、Agent 模型设置、provider 接口契约及语言测试 36 文件、473 项通过。TypeScript 类型检查、修改文件的 Prettier 和仓库 Black 检查、`git diff --check` 通过。额外启动的全量 pytest 和 Vitest 分别超时，未取得全仓结果。
- 隔离 Chrome / Vite：模型路由为 FastAPI 实现、注册本地测试插件并使用临时配置，非模型接口与 Agent 保存为模拟。聊天列表可搜索双协议服务、排除纯决策服务的旧聊天项；全局决策首次模拟 400 显示错误，重试保存无密钥本地模型并刷新保留；Agent 选择同一模型后验证发出的自动保存参数。前几次未完成的浏览器复验分别修正了模拟响应形状、列表搜索方式和自动保存等待；最终通过，临时服务已停止。未启动真实 llama.cpp 或接入真实厂商。
- 非本轮范围：非法地址编辑的 500 返回码及主分支已有的跨模型类型验证状态复用。

## #9546 第四项追加验收

- 已确认第 3 节。在 fix/9535-systemone-custom-provider 基线 ce8f4e69a 上单独映射地址异常。四项修复及测试已推送，远端分支与 PR #9546 的 HEAD 均核实为 4d0174e33。新提交的 CI 结果尚未核实。跨类型状态复用仍单独跟进。
- macOS / Python 3.11，FastAPI ASGI 临时配置和真实管理器，无外部模型请求。test_systemone_invalid_address 对 wrong 和括号不完整地址修复前均复现创建 400、编辑 500，修复后均为 400，名称与地址在内存和重新加载后不变，合法编辑 200、缺失服务 404。
- python -m pytest -q -rs tests/unit/providers/test_provider_manager.py tests/unit/app/routers/test_providers*.py 两轮均 232 通过、1 跳过（文件系统不区分大小写）。默认 Black 与项目格式不同，按项目钩子 Black 79 列检查三个文件通过，git diff --check 通过。

## #9546 CI 回归

- 4d0174e33 的 Actions 52531583903 在 Ubuntu Python 3.11 和 3.13 均有 6 个模型覆盖测试因 _FakeProvider 缺少 validate_model_type 失败，导致汇总失败。macOS Python 3.11 单跑 test_create_model_and_formatter_override.py 复现 6 失败、50 通过。
- 测试替身声明聊天能力并复用真实类型判断与校验，保留全部断言。pytest 单文件 56 通过，联合 test_provider_manager.py、test_providers*.py 和 test_sdk_native_provider_contract.py 共 332 通过、1 跳过（文件系统不区分大小写）。Black 79 列与 git diff --check 通过。待远端复验两个 Ubuntu 作业。
