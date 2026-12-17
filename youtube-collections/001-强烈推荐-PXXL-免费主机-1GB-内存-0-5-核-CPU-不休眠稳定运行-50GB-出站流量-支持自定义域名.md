# 强烈推荐！PXXL 免费主机：1GB 内存、0.5 核 CPU，不休眠稳定运行，50GB 出站流量，支持自定义域名！

- 原链接：https://www.youtube.com/watch?v=m8uy7se0SNM
- 时间：2026-12-04
- 分类：免费主机/域名/存储
- 板块：YouTube 收集

## 概括

科技自习室实测免费容器主机 PXXL：免费档给 0.5 核 CPU、1GB 内存、每月 50GB 出站流量，支持自定义域名且不休眠，邮箱或 GitHub 即可注册、不用绑卡。视频完整演示了用 GitHub 授权部署一个在线剪切板项目（自动识别语言环境、默认 3000 端口，二十几秒部署完成），并通过 Cloudflare 添加 CNAME 记录、关闭代理后在 PXXL 验证 DNS，成功绑定自定义域名。

频道：科技自习室（@binzhao-wi6fs）

收集日期：2026-12-17

## 要点

- 免费档配置：0.5 核 CPU、1GB 内存、每月 50GB 出站流量，支持自定义域名，不休眠、可 24 小时稳定运行
- 注册简单：邮箱、谷歌或 GitHub 均可，不用绑卡；作者推荐直接用 GitHub 注册，因为部署时也要连接 GitHub
- 部署流程：Project → Create Project → 选 GitHub → Install GitHub App 授权仓库（可只授权单个仓库）→ 选项目后参数自动识别填充，默认端口 3000，项目名会成为域名前缀建议改短
- 实测部署速度快：在线剪切板项目不到一分钟、约二十几秒部署完成，在 Networking 里拿到访问地址即可正常使用
- 自定义域名：在 Custom Domain 添加域名后，按提示在 Cloudflare 添加 CNAME 记录并关闭代理状态，再回 PXXL 点 Check DNS 验证，等待数秒即可访问

> 全文转写稿在 YouTuber 追踪空间内（收集 id 56），本站只同步概括与要点。
