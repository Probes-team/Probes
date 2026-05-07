# 运行态观测（RTT / UART）

目标：稳定采集运行态数据，并输出可分析证据。

## 本篇涉及工具与作用

- `RTT`：通过调试链路采集低开销日志，适合高频输出。
- `UART`：通用串口日志链路，接入简单。
- `probe-rs-debug`：RTT 依赖的调试会话类型。
- `MEMORY_POLL`：规划中，当前版本未实现，不可作为可用入口。

## 1. 当前支持范围

- 已支持：`RTT`、`UART`
- 未支持：`MEMORY_POLL`（规划中）

## 2. 前置条件

- UART：串口参数正确，端口可用
- RTT：active `probe-rs-debug` 会话，且 RTT 已启用
- 已进入 Observe 页

## 3. 操作步骤

1. 选择 source（RTT 或 UART）
2. start stream
3. 查看 status
4. 读取波形/统计
5. stop stream

## 4. 常见问题

- RTT 无数据：先确认当前是否有 active debug session
- UART 乱码：检查波特率/校验位/停止位
- 频繁掉线：先降低日志频率，保留最小链路验证

## 5. 成功标准

- 连续采样不掉线
- 数据可解析
- 能导出一段可复现样例用于排查

> 图片占位建议：Observe 页截图
> 建议文件名：`observe-stream-and-wave.png`
> 内容：source 选择、start/status、波形/统计区域
