# Probes

Probes 是面向嵌入式开发团队的 AI 开发助手，聚焦“需求澄清 -> 代码实现 -> 编译烧录 -> 调试观测 -> 问题定位”完整闭环。

我们希望让工程师在真实硬件场景下，减少重复排障与上下文切换成本，把更多时间投入到高价值研发工作中。

## 产品演示

### 整体产品界面

从需求输入到结果输出的主流程演示：

![Probes 产品整体界面演示](./docs/assets/demo/product-overview.gif)

### 波形可视化（调试）

调试过程中实时观测波形与状态变化：

![Probes 波形可视化演示](./docs/assets/demo/waveform-visualization.gif)

## 本仓库定位

这是 Probes 的公开社区仓库，用于承载社区协作资产，而不是核心商业代码。

### 包含内容

- 面向用户与贡献者的公开文档
- 最小复现示例与排障材料
- Issue / Discussion / PR 协作模板
- 社区流程与治理规范

### 不包含内容

- Probes 核心商业引擎源码
- 私有模型策略与内部 pipeline
- 生产基础设施与任何敏感配置

## 快速入口

- 使用说明（同步自官网）：[`docs/guide`](./docs/guide/README.md)
- 版本更新（同步自官网）：[`docs/updates`](./docs/updates/README.md)
- 问题反馈（Issue）：`https://github.com/Probes-team/Probes/issues`
- 社区问答（Discussions）：`https://github.com/Probes-team/Probes/discussions`
- 安全上报：见 [`SECURITY.md`](./SECURITY.md)

## 数据与隐私

- 请勿在 Issue / Discussions / PR 中提交密钥、客户代码、私有仓库地址等敏感信息。
- 缺陷排查建议提供最小可复现样例，并对日志进行脱敏处理。
- 安全漏洞请走私密流程，详见 `SECURITY.md`。

## 如何参与

1. 使用咨询、经验交流优先发 Discussions。
2. 可复现缺陷使用 Bug 模板发 Issue。
3. 文档错误/过期信息使用文档模板发 Issue。
4. 文档与示例改进欢迎直接 PR。

提交前请先阅读 `CONTRIBUTING.md`。
