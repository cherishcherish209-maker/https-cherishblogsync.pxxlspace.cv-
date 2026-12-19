# 多个 Muse 共同分担任务详细长版

- 原链接：https://www.youtube.com/watch?v=PepGOTP4-io
- 时间：2026-12-12
- 分类：追踪视频·白嫖云实验室 Free Cloud Lab
- 板块：YouTuber 追踪

## 概括

这期从零演示把多个 Muse 接到同一个任务中枢：部署 Cloudflare Worker（或 VPS）中枢、给每个 Muse 发独立令牌并按能力分工，老大派活、协作者自动领取执行并回传、老大验收汇总。看点是安全边界讲得很细——主人/协作者令牌分离、令牌经保险库与二维码交付不进聊天、依赖接力与审批停等机制，以及 204/401/403/409/422 排障码。

## 要点

- 中枢只有一个，是任务队列加结果汇总点不是群聊；Muse 之间不共享记忆，派活须把背景写进 context，上游结果经 upstream_results 自动传给下游；协作者只能注册、领取、心跳、回传，不能建任务或读他人结果。
- 部署走 GitHub 一键部署到 Cloudflare（Durable Object + COORDINATOR_TOKEN）或手动 wrangler，也可用 VPS bootstrap 自托管但只监听本机、须走 HTTPS 反代；装完验证 /health、带令牌请求 /api/tasks、无令牌必须返回 401（fail-closed）。
- 独立身份：主人令牌只给老大；每个协作者一把 COORDINATOR_WORKER_TOKENS 绑定名字、能力与并发上限，冒名 403、撤销只删一条；令牌用 openssl rand -hex 32 生成，经安全保险库和本地二维码交付，绝不贴聊天或进仓库。
- 协作流程：整段提示词接入、每 5 分钟自动领取；claim 返回 204 静默等待、200 带 claim ID，长任务 60 秒心跳、300 秒无心跳回收重派，回传必须带原 claim ID；depends_on 做多步接力，input_required 审批停等、批准后须重新 claim。
- 验收看 /api/workers、/api/state、/api/summary、/api/export，逐项核对 acceptance 而非协作者自述；排障记住 204/401/403/409/422 的含义；结果不放密码私钥、大文件只传引用、令牌定期轮换，回滚到独立身份之前的版本前先删旧共享令牌防其复活。

> 转写稿待补（空间内尚未补齐）。
