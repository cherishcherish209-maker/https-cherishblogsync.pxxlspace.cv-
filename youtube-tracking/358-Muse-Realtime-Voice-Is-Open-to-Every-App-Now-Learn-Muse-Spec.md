# Muse Realtime Voice Is Open to Every App Now | Learn Muse Special

- 原链接：https://www.youtube.com/watch?v=OdD791t4KEI
- 时间：2026-12-17
- 分类：追踪视频·Learn Muse
- 板块：YouTuber 追踪

## 概括

本期特别节目讲 Meta 于 2026 年 12 月 17 日通过 Meta Model API 向开发者开放 Muse Realtime Voice——就是 Muse 应用内同款语音模型 Muse-Realtime-Voice-1.0，每分钟 2 美分，并与 LiveKit、Pipecat 同步上线。它是端到端语音到语音模型，响应几百毫秒、等待时长可调，遇到需要推理或工具的请求会异步委派给开发者自己的智能体或 Meta 的 Muse 文本模型，同时输出双边转写稿。节目也提醒：基准分是上限、尚无独立实测、200 多种声音的权利细则未明，且会话应从服务器发起以保护 API 密钥。

## 要点

- 开放方式：2026-12-17 经 Meta Model API 上线，模型名 Muse-Realtime-Voice-1.0，首发伙伴 LiveKit 与 Pipecat，有公开文档、配方与 cookbook
- 架构：语音到语音直通不经文本中转，跑在 Cosmos 实时推理平台，响应几百毫秒；开发者可设停顿等待 200–1000 毫秒，单条 websocket 会话、首条消息定全部配置，含按键说话模式
- 委派机制：语音模型只管对话，需推理/工具时异步委派——客户端委派给自家智能体，或服务端委派给 Meta 的 Muse 文本模型（如 Muse Ember）；对话不中断，并附双边转写稿可审计
- 声音与语言：200 多种预设声音可用指令设定人设、风格与策略，会话中途可换指令、载入历史；训练覆盖 70 多种语言，11 种经充分验证（含普通话）；API 仅音频，不含 Muse 通话的动画头像
- 价格与边界：2 美分/分钟按秒计费、沉默也计、单会话上限 60 分钟，委派的思考另按 token 计；Artificial Analysis 估算约 $1.41/小时输入音频、指数 87 分，但为最强后端测得且无独立实测；会话须从自家服务器发起以免泄露 API 密钥

> 转写稿待补（空间内尚未补齐）。
