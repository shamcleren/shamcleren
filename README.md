# 任金明 · shamcleren

**后端与平台研发 · 可观测性 · AI 开发工具**

我在腾讯做过云原生管控平台、可观测数据平台和 AI 智能体平台。平时主要用 Go 和 Python，最近在用 Rust 做时序数据库，也在开发让多个编程助手更容易协作的工具。

## 代表项目

### [Hourwing](https://github.com/hourwing/hourwing) · 分布式时序数据库

容器频繁重建时，旧时序不断退出，新时序不断加入。即使活跃时序数量不变，索引占用也可能持续增长。我在 Hourwing 里研究如何控制这部分内存开销，以及如何让 PromQL 区间查询复用相邻窗口的计算。

- 用同一份 Rust 程序运行单机或集群，支持 Prometheus Remote Write 和 OpenTelemetry 写入。
- 通过集群入口回放 Prometheus 3.16.0 的 2,434 条求值测试指令，检查查询结果与上游语义是否一致。

[中文说明](https://github.com/hourwing/hourwing/blob/main/README.zh-CN.md) · [PromQL 回放方法](https://github.com/hourwing/hourwing/tree/main/engine/bench/promql)

### [CodePal](https://github.com/shamcleren/CodePal) · macOS 编程助手会话管理

几个编程助手同时跑任务时，我想先知道哪一个在等我。CodePal 按项目汇总 Claude Code、Codex、Cursor 等工具的会话，标出等待回复、执行失败和多个会话同时操作同一目录的情况。审批和回复留在原工具中。

[中文说明](https://github.com/shamcleren/CodePal/blob/main/README.zh-CN.md) · [下载 macOS 版本](https://github.com/shamcleren/CodePal/releases/latest)

### [dsh-plugins](https://github.com/shamcleren/dsh-plugins) · DeepSeek Harness 插件

把工单筛选、业务查询和代码审查接入同一段对话。用户先选定要跟进的记录，再让助手读取详情或继续处理。

## 工程经历

- **AI 平台**　负责知识库检索、跨会话记忆和模型网关，开发供 Agent 查询指标、日志和 Trace 的排障工具。
- **可观测性**　主导统一查询服务建设，接入 6 类存储，在保持业务查询接口稳定的前提下完成时序和日志存储迁移。参与 [bkmonitor-datalink](https://github.com/TencentBlueKing/bkmonitor-datalink) 和 [InfluxDB](https://github.com/TencentBlueKing/influxdb) 的开发。
- **云原生**　负责多地域管控平台，推动 20 多个组件采用 Helm 和 Argo CD 交付，将新地域开区从手工操作改为分钟级自动化交付。

## 其他个人项目

以下项目仍在开发，暂未开放源码。

| 项目 | 正在尝试的方向 |
| --- | --- |
| 作屿 · Workisle | 在 Mac 和 iPhone 上用三维工作室展示多个编程助手的会话状态，快速找到等待处理的任务。 |
| 星光小窝 | 将流式语音、对话记忆和三维角色口型同步结合起来，探索亲子习惯陪伴。 |
| 分轨练习室 | 让乐器练习者选择声部、降速试听，结合吉他指板与和弦图练习。 |
