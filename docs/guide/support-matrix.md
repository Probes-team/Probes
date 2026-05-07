# 支持矩阵（当前版本）

本页只描述当前代码中已落地且可作为用户入口的能力。

## 本页涉及工具与作用

- `PlatformIO`：编译主链路；ESP32/部分目标烧录链路依赖它。
- `probe-rs`：STM32 烧录与调试链路依赖它。
- `RTT`/`UART`：当前已实现的运行态观测通道。
- `MEMORY_POLL`：规划中，当前未实现。
- `SVD`：用于寄存器语义化分析。

## 1. 能力矩阵

| 场景 | 当前支持 | 用户入口 | 前置条件 | 备注 |
|---|---|---|---|---|
| 登录与连接 | 支持 | Probes -> General | 可访问后端 | 需先登录 |
| 环境检查 | 支持 | General / 环境页 | 本机允许安装依赖 | 缺依赖先补环境 |
| 工程分析 | 支持 | Chat | 已打开工程 | 建议先分析再执行 |
| 编译 | 支持（PlatformIO） | `probes.platformio.build` / Chat | `platformio.ini` + Python + pio | 当前不含 CMake/Make/Keil 一键编译 |
| 烧录 | 支持 | `probes.flash` / Flash 页 | 已有固件、探针链路 | STM32 用 probe-rs；ESP32/其它走 pio upload |
| 调试 | 支持 | `probe-rs-debug` | 可调试 `.elf`、探针可用 | 建议先完成编译 |
| 观测 | 部分支持 | Observe 页 | RTT/UART 配置完整 | RTT 依赖 active debug session；`MEMORY_POLL` 未实现 |
| SVD | 支持 | `probes.svd.deploy` / `probes.svd.showStatus` | 芯片型号、工作区 | 与 debug 配置联动 |

## 2. 当前不作为正式用户入口

- CMake 一键编译
- Make 一键编译
- Keil 一键编译
- 直接让用户操作底层 MCP 工具作为主流程

## 3. 推荐阅读路径

1. 新用户：`get-started.md`
2. 编译失败：`workflows/compile.md` + `troubleshooting.md`
3. 烧录/调试：`workflows/flash.md`、`workflows/debug.md`
4. 观测：`workflows/observe.md`
