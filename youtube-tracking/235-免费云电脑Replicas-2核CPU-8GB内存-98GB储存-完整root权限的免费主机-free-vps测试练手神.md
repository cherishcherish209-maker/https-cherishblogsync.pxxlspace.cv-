# 免费云电脑Replicas：2核CPU、8GB内存、98GB储存，完整root权限的免费主机，free vps测试练手神器

- 原链接：https://www.youtube.com/watch?v=wjqdOBJ53mA
- 时间：2026-12-11
- 分类：追踪视频·半路极客
- 板块：YouTuber 追踪

## 概括

视频实测了 Replicas 的免费云电脑：注册赠送 100 美元额度、无需绑定信用卡，small 套餐为 2 核 CPU、8GB 内存、98GB 硬盘的 Linux 主机，带浏览器和完整 root 权限。作者演示了用免费的智谱 API Key 接入 OpenCode、连接 GitHub 并完成邮箱验证后进入后台，还实测了远程桌面、网速和 sudo -i 拿 root，适合拿来测试练手。

## 要点

- 注册赠送 100 美元额度，不需要绑定信用卡；small 套餐 2 核 CPU、8GB 内存（实测约 7.7GB）、98GB 硬盘（可用约 80GB）
- 按时长计费：不休眠约可运行 417 小时（约 17 天），休眠唤醒的话至少可用一个月以上
- 接入大模型需付费订阅，作者改用免费的智谱：注册领 TOKEN 资源包、创建 API Key，在 Replicas 后台选 OpenCode 并以 OpenAI 兼容端点填入
- 还需连接 GitHub、安装并完成邮箱验证码验证，跳过调研等步骤后进入后台，账单可见 100 美元已到账
- 支持文件管理、远程桌面、远程浏览器和远程终端；实测主机在美国弗吉尼亚州，平均速度约 8.4G，终端 sudo -i 可拿到 root 权限