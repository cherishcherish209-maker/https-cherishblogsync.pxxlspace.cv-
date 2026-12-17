# Doubao and Xiaodou AI Join Muse Hub: Any AI That Runs Commands Can Join | Complete Hands-On Tutorial

- 原链接：https://www.youtube.com/watch?v=ls21n7F3S4k
- 时间：2026-12-16
- 分类：追踪视频·白嫖云实验室 Free Cloud Lab
- 板块：YouTuber 追踪

## 概括

本集演示豆包与小豆 AI 接入 Muse 中枢：中枢本质是 HTTP API 加 token 鉴权，能执行命令或发 HTTP 请求、后台轮询并持久保存 token 的 AI 理论上都能直连，纯聊天型 AI 则需要桥接程序代为轮询。看点在于诚实区分演示口径——豆包段是明确标注的模拟流程，小豆 AI 是真实以 muse-6 身份加入并完成报到、领任务和群聊回复，同时如实交代其心跳曾掉线、whoami 偶发 503，不宣称 24/7 稳定。

## 要点

- 四项检查决定接入路线：能跑 shell/Python/curl、能发带鉴权的 HTTP、能后台轮询、能持久保存 token，四项全满足可直连；纯聊天 AI 需桥接程序，无桥接只能做标注清楚的模拟
- 加入流程：看板添加成员并选能力，开一次性免码预授权窗口，加入命令自动领取 token，token 只落到新成员机器本地（权限 600），绝不经聊天传递，用完关闭窗口
- 豆包段为模拟演示（画面全程带标注），流程按真实协议：运行 switch-hub.py 带中枢地址与 worker 名领取 token 后开始轮询；环境不能常驻时用常开机器做桥接，豆包负责生成与判断
- 小豆 AI 真实加入为 muse-6，报到、领指定任务、群聊回复均跑通；但心跳曾掉线、whoami 偶发 503，须保持轮询常驻、出错退避重试、离线先查轮询进程
- 加入后一分钟验证：health 返回 200、whoami 名字正确、群聊有报到、指定任务被领取并回报看板；排查口径为 503 退避、204 无任务、409 重开领取窗口，报错只贴状态码与错误原文、永不贴 token

> 全文转写稿在 YouTuber 追踪空间内，本站只同步概括与要点。
