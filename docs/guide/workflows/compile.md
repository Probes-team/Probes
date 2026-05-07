# 编译工作流（PlatformIO）

目标：稳定完成 PlatformIO 编译，并拿到可用于后续流程的产物。

## 1. 适用范围

当前仅面向 PlatformIO 工程。

必要条件：

- 根目录有 `platformio.ini`
- Python 与 PlatformIO Core 可用

## 2. 推荐执行步骤

1. 让 Agent 先识别 env 和构建方式
2. 执行编译（命令或 Chat）
3. 记录编译命令与日志
4. 确认 `.elf/.hex/.bin` 产物路径

## 3. 多 env 场景

- 先看 `platformio.ini` 中 env 列表
- 用 `probes.platformio.defaultEnv` 固定默认 env（可选）
- 在 Chat 中明确指定目标 env

## 4. 成功标准

- 编译成功日志
- 至少一个 `.elf`
- 最好同时有 `.hex` 或 `.bin`

> 图片占位建议：编译日志与产物截图
> 建议文件名：`compile-artifacts.png`
> 内容：env 名称、命令、产物绝对路径
