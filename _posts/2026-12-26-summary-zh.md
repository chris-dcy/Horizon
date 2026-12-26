---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 41 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [阿里巴巴 Open Code Review 登上 GitHub 日榜](#item-tech-news-1) ⭐️ 7.0/10
2. [Freenet 发布 1.0 版](#item-tech-news-2) ⭐️ 7.0/10
3. [调查称朝鲜黑客借助美国 AI，窃取逾 1400 名受害者的文件](#item-tech-news-3) ⭐️ 7.0/10
4. [蚂蚁百灵开放 Ling-3.3-flash 权重，支持百万 Token 上下文](#item-tech-news-4) ⭐️ 7.0/10
5. [中国拟加快制定 AI 数据使用规则](#item-tech-news-5) ⭐️ 7.0/10
6. [agent-wechat 开源：用 Rust 实现独立微信客户端](#item-tech-news-6) ⭐️ 7.0/10
7. [逾 50 家支付机构涉银企直连入侵，个别企业被盗划数百万元](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [中国芯片制造设备进口额创纪录](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [阿里巴巴 Open Code Review 登上 GitHub 日榜](https://github.com/alibaba/open-code-review) ⭐️ 7.0/10

阿里巴巴的 Open Code Review 登上 GitHub 趋势日榜，当日新增 437 颗星，累计 61,705 颗星。这个用 Go 编写的代码审查工具将确定性检查与大语言模型代理结合，为开发者生成定位到具体代码行的审查评论，并兼容 OpenAI 和 Anthropic。项目内置覆盖多种编程语言的规则，可检查空指针异常、线程安全、跨站脚本（XSS）和 SQL 注入等问题；项目简介未提供验证其速度、准确性或大规模使用表现的实测数据。

github · alibaba · 12月26日 16:51

**「来源与工作方式」** 据项目文档介绍，Open Code Review 源自阿里巴巴内部的代码审查助手，以命令行工具的形式提供。它读取 Git 差异，并通过代理将变更文件发送给配置的大语言模型，因此团队在接入时需要留意源码会被发送到哪个端点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/alibaba/open-code-review/tree/main">GitHub - alibaba/open-code-review: Secure, fast, efficient ...</a></li>
<li><a href="https://github.com/alibaba/open-code-review/blob/main/README.md">open-code-review/README.md at main · alibaba/open ... - GitHub</a></li>

</ul>
</details>

**标签**: `#automated code review`, `#LLM agents`, `#static analysis`, `#application security`, `#Go`

---

<a id="item-tech-news-2"></a>
### [Freenet 发布 1.0 版](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

去中心化网络项目 Freenet 发布了 1.0 版。现有材料没有列出相较此前版本的功能变化，也未说明该版本提供何种匿名保障。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「项目定位」** Freenet 将自己定位为万维网的去中心化替代方案。据项目方介绍，开发者可以构建无需服务器的实时应用，应用创建者也不会因其身份而天然拥有对用户的控制权。

**「卸载方式」** 需要卸载 Freenet 并清除数据的用户，可以按操作系统和原安装方式查阅官方指南；官方卸载脚本注明会停止并移除当前用户的 systemd 服务或 launchd 代理。

**「社区讨论」** 有评论者认为，强匿名性是 Freenet 区别于现有互联网的关键；另一位则指出，应区分内容发布者和读者的匿名需求，也不应把匿名等同于隐私。另有一名 macOS 用户报告，运行服务卸载命令并退出应用后，Freenet 仍在运行；这只是单个用户的报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://freenet.org/uninstall/">Uninstalling Freenet | Freenet</a></li>
<li><a href="https://freenet.org/uninstall.sh">freenet.org</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networking`, `#network anonymity`, `#service lifecycle`

---

<a id="item-tech-news-3"></a>
### [调查称朝鲜黑客借助美国 AI，窃取逾 1400 名受害者的文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

据这则援引《华尔街日报》调查的帖文，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有从逾 1400 名受害者处窃取的文件。调查称，在 2026 年 10 月币安约 60 亿美元的失窃案发生前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管，但帖文未证实这些入侵与失窃案存在因果关系。黑客的 Claude 聊天标题显示，他们曾试图窃取密码和键盘输入，但仅凭标题无法判断这些尝试是否成功。

telegram · zaihuapd · 12月26日 05:56

**「币安失窃案背景」** 《华尔街日报》10 月 30 日曾报道，网络安全研究人员和调查人员根据链上活动，将币安失窃案指向名为 TraderTraitor 的朝鲜黑客组织。这是对资金失窃案的归因线索，并不能说明员工电脑在案中扮演了什么角色。

**「用户防范」** 调查所述骗局会用偷录的视频冒充熟人，因此视频里出现熟悉的面孔，也不足以验证身份。若对方在通话中要求安装更新，应通过已知联系方式另行核实，并从官方渠道获取更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wsj.com/finance/clues-point-to-familiar-culprit-in-massive-binance-crypto-heist-north-korea-d1fd887d">Clues Point to North Korea in $6.3 Billion Binance Crypto ...</a></li>

</ul>
</details>

**标签**: `#AI滥用`, `#恶意软件`, `#社会工程`, `#加密货币盗窃`, `#朝鲜黑客`

---

<a id="item-tech-news-4"></a>
### [蚂蚁百灵开放 Ling-3.3-flash 权重，支持百万 Token 上下文](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

蚂蚁百灵于 12 月 26 日发布 Ling-3.3-flash 并开放模型权重，支持 100 万 Token 的上下文窗口。API 按每百万 Token 计费，输入 2.2 元、输出 8.8 元，缓存命中的输入为 0.22 元。据报道，该模型的 Artificial Analysis 智能指数从上一代的 30 分升至 41 分，在全球开放权重模型中排名第二，在开放权重的 Flash 模型中排名第一。

telegram · zaihuapd · 12月26日 07:55

**「榜单口径」** Artificial Analysis 的榜单可以按权重是否开放、是否为推理模型等条件筛选，因此报道中的第二名不是所有模型的总榜名次。其模型页面列出的 Ling-3.3-flash 得分为 41，而参数量超过 1500 亿的开放权重模型得分中位数为 30。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/ling-3-3-flash">Ling 3 . 3 Flash - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#开源大语言模型`, `#长上下文`, `#模型基准评测`, `#API 定价`

---

<a id="item-tech-news-5"></a>
### [中国拟加快制定 AI 数据使用规则](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 7.0/10

据央视 12 月 26 日报道，中国计划加快出台规则，支持 AI 开发者和运营方将合法获取的数据用于模型训练和推理。国家数据局表示，将制定涵盖数据权属、收益分配和安全治理的细化指引。报道未披露具体条款或出台时间表。

telegram · zaihuapd · 12月26日 11:05

**「数据使用背景」** 训练是用数据调整模型，推理则是用已训练的模型处理输入。合法获取数据与获准将其用于特定用途是两个不同的问题，后者还取决于使用方获得了哪些权利。

**标签**: `#中国数据政策`, `#AI训练与推理`, `#数据权属`, `#数据安全治理`

---

<a id="item-tech-news-6"></a>
### [agent-wechat 开源：用 Rust 实现独立微信客户端](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

GitHub 上的开源项目 agent-wechat 据投稿介绍，用纯 Rust 实现微信客户端协议，无需运行官方客户端，也不依赖 DLL Hook 或 RPA。项目以同一套 Rust 实现提供桌面端、命令行、HTTP/SSE/WebSocket 接口和 AI 智能体插件。投稿称其覆盖单聊和群组音视频通话、朋友圈、转账红包及小程序等功能，但未提供可复现的测试结果，尚不能确认这些功能与官方客户端的兼容程度。

telegram · zaihuapd · 12月26日 14:33

**「平台与兼容性」** 项目以官方 Linux 版微信的实现为参考，GitHub Releases 已发布原生构建产物和桌面安装包。原生客户端文档列出的开发和发布基线为 Linux x64 或 ARM64、glibc 2.36 及以上、Rust 1.93.1；兼容性研究仅覆盖一类官方 Linux 用户配置，其他数据布局仍需单独验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/releases">Releases · thisnick/agent-wechat · GitHub</a></li>
<li><a href="https://github.com/thisnick/agent-wechat/blob/main/packages/native-client-rust/README.md">agent-wechat/packages/native-client-rust/README.md ... - GitHub</a></li>

</ul>
</details>

**标签**: `#Rust`, `#微信协议`, `#开源客户端`, `#跨平台开发`, `#AI 智能体集成`

---

<a id="item-tech-news-7"></a>
### [逾 50 家支付机构涉银企直连入侵，个别企业被盗划数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

据财新 12 月 26 日援引支付行业人士报道，涉及 50 多家第三方支付机构银企直连业务的结算账户遭入侵，个别企业被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。行业人士称，攻击者侵入企业侧的 ERP 或 OA 系统，篡改代码后通过银企直连接口向银行发送划款指令。报道称攻击者借助了 AI 工具，但未说明 AI 用于哪个环节，也未披露实际发生资金损失的企业总数。

telegram · zaihuapd · 12月26日 15:08

**「银企直连如何运作」** 银企直连让企业内部系统通过接口向银行发送划款指令。据报道，至少一家遭受资金损失的企业使用的接口服务由一家第三方支付机构的代理商提供。

**「企业排查重点」** 财新称，受害企业多数使用金蝶、用友等 ERP 系统并开通了银企直连，但这并不表明漏洞出在这些产品本身。已开通银企直连的企业可将银行流水与内部付款审批记录逐笔核对，排查未经授权的划款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.caixin.com/finance/">金融_财新网_财新网</a></li>

</ul>
</details>

**标签**: `#支付安全`, `#银企直连`, `#企业系统安全`, `#AI辅助攻击`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国芯片制造设备进口额创纪录](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.0/10

据 SemiAnalysis 汇编的海关数据，中国 2026 年前 11 个月芯片制造设备进口额达 315 亿美元，创下纪录。

telegram · zaihuapd · 12月26日 12:13

**「背景」** 2025 年同期进口额为 305 亿美元；今年光刻设备采购放缓，采购重心转向用于去除材料的刻蚀设备和用于形成薄膜的沉积设备。

**「影响」** 随着美国设备供应商扩大在东南亚的生产，新加坡和马来西亚已成为中国芯片工厂的重要设备来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys">China &#x27;s chipmaking equipment imports hit... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**标签**: `#中国半导体设备进口`, `#光刻设备`, `#刻蚀与沉积设备`, `#东南亚设备供应链`

---
{% endraw %}
