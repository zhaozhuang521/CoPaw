## Why
聊天深链启动时动态导入失败，入口复查成功仍耗尽刷新次数。内联监控另有构建警告，需分别验证。
## What Changes
- 排查启动依赖请求，修复可复现的加载故障。
- 消除内联监控的 import.meta 警告，保留执行顺序。
## Capabilities
### New Capabilities
- `console-startup-import`：聊天深链启动与监控兼容性。
### Modified Capabilities
无。
## Impact
仅涉及 Console 启动链、构建插件和测试。
