## ADDED Requirements
### Requirement: 聊天深链启动
控制台 SHALL 在依赖可用时正常挂载，并保持早期监控。
#### Scenario: 直接访问和刷新
- **WHEN** 浏览器直接访问或刷新有效聊天深链且依赖正常
- **THEN** 应用挂载，无启动错误或自动刷新
#### Scenario: 内联脚本构建
- **WHEN** 根路径或子路径构建启动监控
- **THEN** 无 empty-import-meta 警告，监控先于入口执行且资源路径正确
#### Scenario: 依赖持续不可用
- **WHEN** 入口成功但子依赖持续失败
- **THEN** 保留错误提示，自动刷新不超过两次
