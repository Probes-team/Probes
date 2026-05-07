# 烧录工作流

目标：按设备类型选择正确烧录链路，并完成可验证烧录。

## 1. 代码对齐规则

- STM32：使用 `probe-rs`
- ESP32/其它：使用 `PlatformIO upload`
- 依赖 `platformio.ini` 识别目标族

## 2. 前置条件

- 已有 `.elf/.hex/.bin`
- 探针和线缆连接正常
- 目标板供电稳定

## 3. 操作步骤

1. 在 Flash 页选择固件
2. 选择芯片与探针
3. 按需配置 verify/reset/erase
4. 执行烧录并保存日志

## 4. 成功标准

- 识别到目标芯片与探针
- 烧录过程无错误
- verify/reset 结果符合预期

> 图片占位建议：Flash 页配置截图
> 建议文件名：`flash-settings.png`
> 内容：firmware、chip、probe、verify/reset 开关
