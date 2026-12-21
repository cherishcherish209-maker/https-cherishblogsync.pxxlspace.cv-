# Opensky ，5.4k star，开源版Skydive？实测体验

- 原链接：https://www.youtube.com/watch?v=s06ApGMQuTU
- 时间：2026-12-18
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技实测开源 4 天、GitHub 5k+ star 的 Opensky（自称最强开源版 Skydive），用 ChatGPT 订阅（GPT-6.1-Terra，无需 API Key）跑与上期 Freefall 相同的五道题：即时指令、查维基、指路、填注册表、扫雷。结论是两者半斤八两，Opensky 安装更顺、简单网页操作更快，但 Mac+ChatGPT 连接初装会因缺 Codex 辅助程序而完全点不动，修好后仍频繁暂停要人点继续、且不回看核对结果，目前仍是玩具，干活还得用官方版。

## 要点

- Opensky 支持 Mac/Windows/Linux，四种 AI 接入：ChatGPT 订阅、本地模型、各类 API Key、自有服务器；靠热键唤起、截图发给 AI、执行点击打字再截图核对，作者承认比 Skydive 实时画面慢。
- 安装：Mac 包约 190MB、已签名公证，拖入应用程序即可；需给辅助功能（点击输入）与屏幕录制权限，默认 Option+Space 与 ChatGPT 桌面版冲突，作者改成 Shift+Option+Space。
- 大坑与修复：Mac 用 ChatGPT 连接时桌面控制工具启动失败，是连接器漏下载了 Codex 的 codex codemode host 程序；把官方 Codex 安装包里的该文件放到连接器同目录、重启 Opensky 即可（GitHub 上多人同报、官方未修）。
- 五题结果：滚动指令声称完成却没动；查维基速度比 Freefall 快一倍多但答完不回看确认；指路框偏低一行；10 项注册表填对 4 项后卡在生日年份 0001 与坐标越界报错，7 分钟人工点了 6 次继续；扫雷点几次就停，未清盘。
- 总评：优点是好装、能蹭 ChatGPT 订阅、简单任务快；缺点是初装故障、老暂停等人、不自查。好奇可装，真干活建议官方版；项目日更，故障预计很快修复。

> 转写稿待补（空间内尚未补齐）。
