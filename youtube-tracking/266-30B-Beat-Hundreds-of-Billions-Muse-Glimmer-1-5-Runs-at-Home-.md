# 30B Beat Hundreds of Billions? Muse Glimmer 1.5 Runs at Home | Learn Muse Special

- 原链接：https://www.youtube.com/watch?v=j0Ly_qhzllw
- 时间：2026-12-19
- 分类：追踪视频·Learn Muse
- 板块：YouTuber 追踪

## 概括

视频介绍 Meta 12 月 18 日发布的 Muse Glimmer 1.5：300 亿参数的稠密多模态模型，Apache 2.0 开源，可在单张消费级显卡的 Mac/PC 上离线运行，并附带开源本地推理包 muse-inference。相比 1.0，它换了更强的蒸馏教师、新视觉编码器，新增视频输入，上下文从 12.8 万扩到约 100 万 token，靠 INT4/NVFP4 量化与 4bit KV 缓存把百万上下文塞进 32GB 内存。作者提醒基准分数全来自 Meta 自家表格且对比档位不齐，“同级最强”需独立实测验证。

## 要点

- 规格变化：架构与 300 亿参数不变，蒸馏教师从 Muse Spark 换成 Muse Wonder，新权重、新视觉编码器、新聊天模板，新增视频输入（不支持音频进出），上下文约 1048576 token，推理强度可调 low 到 extra high。
- 本地内存账：INT4 版面向 Apple Silicon、旧 Nvidia、AMD/Intel 显卡甚至 CPU，NVFP4 面向 Blackwell/RTX 50 系；4bit KV 缓存下 32GB 内存可装百万上下文，24GB 显卡上权重加缓存约 22GB 可装 50 万上下文，视觉编码器挪到 CPU 可装满百万。
- 量化代价明码标价：16 项基准平均精度 INT4 降 2%、NVFP4 降 1.3%；每个检查点还带 DFlash2 草稿小模型先猜后验加速生成。
- Meta 自报分数（extra high 推理）：DeepSWE 1.1 得 74.1（1.0 为 4.4）、AutomationBench 65.0（6.8）、AA Briefcase ELO 1547（480）、Terminal-Bench 34.9（0.5）、VideoMME v2 66.0（52.3）；但 1.0 用的是 high 档，对比不完全公平。
- 运行方式：三条命令装 muse_inference、拉模型、起本地 HTTP 服务，支持工具调用与多会话，也支持 llama.cpp、vLLM、SGLang 与 TorchTitan 微调；无托管 API 计价，卖点是下载归自己、离线私有、按电费计成本。

> 转写稿待补（空间内尚未补齐）。
