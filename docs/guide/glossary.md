# Probes 术语说明：PlatformIO、probe-rs、RTT、UART、SVD

## PlatformIO

当前 Probes 用户版编译主链路。工程根目录通常需存在 `platformio.ini`。

## probe-rs

面向嵌入式目标的烧录与调试工具。当前 STM32 链路主要依赖它。

## probe-rs-debug

VS Code 调试适配器类型。RTT 观测通常依赖 active `probe-rs-debug` 会话。

## RTT

基于调试链路的日志通道，低开销，适合高频输出。

## UART

串口日志通道，接入简单，受串口参数与线缆质量影响较大。

## MEMORY_POLL

规划中的观测方式，当前版本未实现。

## SVD

芯片寄存器描述文件，用于将寄存器地址与位定义语义化，提升调试可读性。

## `.elf` / `.hex` / `.bin`

常见构建产物：

- `.elf`：通常包含更多符号信息
- `.hex` / `.bin`：常用于烧录

## `platformio.ini`

PlatformIO 项目核心配置文件，包含 env 与构建相关配置。
