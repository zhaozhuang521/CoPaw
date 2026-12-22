## ADDED Requirements
### Requirement: Console formatting
控制台 SHALL 在干净检出下通过现有类型与格式检查。

#### Scenario: PR 格式复验
- **WHEN** 在干净副本的 console 目录运行 npm ci 和 npm run format:check
- **THEN** 命令退出码均为 0，文档含义及测试断言保持不变
