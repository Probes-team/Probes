# 命令与设置参考（用户向）

## 1. 常用命令

- `probes.auth.login`：登录
- `probes.auth.logout`：登出
- `probes.checkBackend`：检查后端连通
- `probes.platformio.checkDependencies`：检查依赖
- `probes.platformio.installCore`：安装 PlatformIO Core
- `probes.platformio.build`：编译
- `probes.platformio.buildAndFlash`：编译并烧录
- `probes.flash`：按 Flash 设置烧录
- `probes.svd.deploy`：部署 SVD
- `probes.svd.showStatus`：查看 SVD 状态

## 2. 关键设置

- `probes.platformio.defaultEnv`：默认 env
- `probes.platformio.autoInstallPython`：自动安装 Python
- `probes.platformio.pythonInstallVersion`：Python 安装版本
- `probes.probeRs.autoInstall`：自动安装 probe-rs
- `probes.probeRs.version`：probe-rs 版本
- `probes.probeRs.connectUnderReset`：调试/连接困难场景开关
- `probes.network.timeoutMs`：网络超时
- `probes.svd.enableMcpTools`：SVD 工具开关

## 3. 环境变量（仅兜底场景）

- `PROBES_PIO_PATH`
- `PROBES_PROBE_RS_PATH`
- `PROBES_BACKEND_URL`
- `PROBES_RUNTIME_ENV`

说明：优先使用插件内检测与安装，环境变量建议仅用于高级排障或组织化部署。
