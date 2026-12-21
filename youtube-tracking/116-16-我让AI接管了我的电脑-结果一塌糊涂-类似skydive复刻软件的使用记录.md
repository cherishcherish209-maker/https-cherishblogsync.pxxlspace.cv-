# 16 我让AI接管了我的电脑，结果一塌糊涂，类似skydive复刻软件的使用记录

- 原链接：https://www.youtube.com/watch?v=RVErWotfGAA
- 时间：2026-12-20
- 分类：追踪视频·HAIRU 网络教室
- 板块：YouTuber 追踪

## 概括

作者实测 Skydive 的开源平替：先用走截图路线的 Freefall，分别接 DeepSeek API 和 LM Studio 本地模型，文字指令能开记事本，但语音识别延迟高、画矩形画得一塌糊涂，精细拖拽操作不胜任。再让 Muse 装上走控件清单路线的 Agent Desktop，语音指挥它开浏览器、写欢迎网页、打开自己的 YouTube 频道基本成功，但暂停视频、发评论失败。结论是离「动嘴就能办所有事」的 Skydive 效果还有明显距离。

## 要点

- Skydive 的毛病：刚发布只支持 Mac（12月18日才上 Windows）、正式用要每月100美元起的 Pro、锁自家模型；开源社区三天内出现200多个克隆项目，如 Freefall、OpenSky、Deskdive、LocalDive 等。
- 作者现状：云端 Muse 与本地电脑 tywb 同在 Tailscale 虚拟局域网，Muse 能经 OpenSSH 装软件跑命令，但看不见屏幕、点不了按钮，缺眼睛和手指。
- Freefall 有演练、指引、后台、接管四种模式；装官方版踩坑没有 Windows 图形界面，要换带图形的版本。接 DeepSeek API 后文字开记事本很快，语音开画图画矩形则延迟高、重复打开、画不准。
- 换 LM Studio 本地模型（Qwen3-VL 8B Instruct）后流程能跑通，但慢主要慢在语音识别，软件刚开发不久、不够流畅。
- Agent Desktop 不看截图、直接读系统控件清单照编号点，与 Freefall 原理不同；语音指挥开搜狐 NBA、写中文欢迎网页、打开 HAIRU 频道成功，但暂停播放和发评论失败，作者认为复刻 Skydive 还有距离。

> 转写稿待补（空间内尚未补齐）。
