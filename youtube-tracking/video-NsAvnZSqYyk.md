# 开源反杀！CMU 放出 100ms 控电脑神栈快 Skydive 一倍、30B 模型压进 6.9GB，HF 却曝 40+ 恶意权重！

- 原链接：https://www.youtube.com/watch?v=NsAvnZSqYyk
- 时间：2026-12-27
- 分类：追踪视频·硅基前线
- 板块：YouTuber 追踪

## 概括

本期拆解12月26日三条开源AI动态：CMU开源FlashCUA，免重训实现约100ms实时控电脑，打靶反应快OpenAI Skydive约2.3倍；Loyal-Puli-1.5-30B则用三元权重把模型从55.7GB压至6.9GB，并保留90%实力。与此同时，视频也关注Hugging Face的安全风险——去拒绝模型月下载破1.52亿，同周JFrog披露40+恶意仓库探测云端管线，适合想快速了解开源AI如何变快、变小及其安全隐患的读者。

## 要点

- FlashCUA实测：Click Grid同屏对比OpenAI Skydive，实时打靶为219ms对504ms；视频还拆解其五层系统加速栈，包括NVFP4、投机解码、RIL与QUIC增量。
- FlashCUA成绩与短板：OSWorld-50达到75.8%、中位耗时6.4秒，视频同时讨论其真实短板及揭示的工程问题。
- Loyal-Puli-1.5-30B采用{-1, 0, +1}三元权重，体积由55.7GB缩至6.9GB、约缩小8倍；视频展示官方七项基准与分项保留率，并提到TQ1_G定制分支等部署前提。
- Hugging Face风险：去拒绝模型月下载破1.52亿，JFrog披露40+恶意仓库，涉及双账号、pickle、畸形SafeTensors与TOCTOU时间差掉包手法。
- 安全落点：视频还原攻击对SSRF和内网探测等目标的指向，并给出3个务实安全习惯，最后以“快、小、稳”总结三条动态。

> 转写稿待补（空间内尚未补齐）。
