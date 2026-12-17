# 太疯狂了！SSD 秒变显存！低配置也能运行 350 亿参数大模型！Magnitude 开源引擎，彻底打破本地 AI 硬件限制！| 零度解说

- 原链接：https://www.youtube.com/watch?v=lp8lvuSlKfA
- 时间：2026-12-07
- 分类：追踪视频·零度解说
- 板块：YouTuber 追踪

## 概括

零度解说实测刚开源的推理引擎 Magnitude：它通过智能缓存与 SSD 专家流式加载把 GPU 内存和 NVMe 固态硬盘整合起来，让固态硬盘秒变显存，12GB 显存的 RTX 3060 也能跑 35B 参数大模型，速度最高约每秒 73 个 Token。视频演示了 Magnitude 0.3.19 的安装与模型下载，并用 LM Studio 加载同一引擎实测生成 SVG 动画和可交互的 3D 海盗船，证明普通消费级电脑无需高端显卡也能本地运行超大模型。

## 要点

- Magnitude 是免费、百分百开源的推理引擎，用智能缓存与 SSD 专家流式加载把 GPU 内存和 NVMe 固态硬盘整合，SSD 秒变显存，彻底打破本地 AI 的显存限制。
- 12GB 显存的 RTX 3060 可运行 35B 参数模型，速度最高约每秒 73 个 Token；RTX 5090 上部分模型可达约每秒 396 个 Token，Qwen4-35B-A3B 在 5090 上约每秒 240 个 Token。
- 实测环境为 24GB 显存、64GB 内存、约 1TB 固态硬盘；作者下载约 80GB 的 Qwen 3.8 Flash 3-bit 量化模型，实际生成速度约每秒 42 个 Token。
- 可选模型覆盖 DeepSeek V4.1 Flash（约 502GB）、智谱模型、Qwen 系列及 Inclusion Mini 等，支持 2/3/4/6-bit 等不同量化，界面会按量化级别预测速度。
- LM Studio 最新版已内置 Magnitude 引擎：实测生成了雨夜 T-Hoo 骑自行车送外卖的 SVG 动画和可 360 度旋转、缩放、实时调节风暴强度的 3D 海盗船；作者认为 Qwen4-35B-A3B 处理复杂工程任务已接近 Claude Opus 4.8 的水平，且本地运行完全免费、无限制。