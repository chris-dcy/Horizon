---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 45 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [黑客借 AI 入侵 50 余家支付机构结算账户，有企业被盗划数百万元](#item-tech-news-1) ⭐️ 8.0/10
2. [reverse-api-engineer：把网站逆向为类型化 API 客户端](#item-tech-news-2) ⭐️ 7.0/10
3. [阿里巴巴开源 open-code-review：规则流水线与 LLM 混合代码审查](#item-tech-news-3) ⭐️ 7.0/10
4. [Freenet 1.0 发布：去中心化匿名 P2P 网络](#item-tech-news-4) ⭐️ 7.0/10
5. [朝鲜黑客借美国 AI 工具窃取逾 1,400 名受害者文件](#item-tech-news-5) ⭐️ 7.0/10
6. [蚂蚁百灵开源 Ling-3.3-flash：1M 上下文，AA 开源第二](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [黑客借 AI 入侵 50 余家支付机构结算账户，有企业被盗划数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

财新 12 月 26 日报道称，多位支付行业人士透露，50 多家第三方支付机构银企直连业务端口的结算账户被黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。攻击路径指向企业内部系统：黑客利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后向银行下发划款指令。两位人士证实，一家出现资金损失的企业所用的银企直连接口服务，由上海某第三方支付机构的代理商提供。财新称，这是自 2026 年 9 月末以来，黑客借 AI 密集攻击全球金融系统的浪潮中首个中国内地案例。受害机构具体名单、被盗资金总额及攻击者身份在报道中均未披露。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连是指企业系统与银行系统直接对接，由企业侧系统自动发起账户查询、划款等指令，支付机构常为中小企业提供这类接口服务，其中部分业务由代理商转手提供，也就是支付行业所说的“第四方机构”。由于划款指令源自企业自身系统，该通道的安全边界不只取决于银行或支付机构一侧。

**「影响」** 按报道描述的攻击路径，使用银企直连结算账户的企业，其资金风险直接落在自身 ERP、OA 系统的漏洞与代码完整性上，因此风险不限于支付机构的端口安全；相关企业有必要核查这类系统的访问控制与补丁状况，并确认支付机构及其代理商一侧是否对划款指令设置了独立的复核或校验。

**标签**: `#cybersecurity`, `#AI-enabled attacks`, `#fintech`, `#payment systems`, `#enterprise security`

---

<a id="item-tech-news-2"></a>
### [reverse-api-engineer：把网站逆向为类型化 API 客户端](https://github.com/kalil0321/reverse-api-engineer) ⭐️ 7.0/10

kalil0321 的 Python 项目 reverse-api-engineer 在 GitHub 每日趋势榜上显示已有 12,542 颗星，当日新增 1,377 颗；其项目描述称可将任意网站逆向为类型化 API 客户端，并可与 Claude Code、Codex、Cursor 和 OpenCode 配合使用。当前可见材料仅包含项目简介和趋势数据，未披露所支持网站或 API 的范围、代码生成流程及独立验证结果。

github · kalil0321 · 12月26日 17:56

**「背景」** 类型化 API 客户端是把接口请求和响应表示为带类型定义、可供程序直接调用的代码。把网站逆向为这类客户端，通常需要从网页或网络请求中还原接口结构，再生成对应的客户端代码。

**「影响」** 对计划接入这些编码代理的开发者而言，项目文档列出了 Claude、OpenCode、Codex、Copilot 或 Cursor 作为可驱动代码生成的选项；其中 Claude 是默认方式，直接调用 Anthropic API 并需要使用 Anthropic API 密钥，而 OpenCode 要求本地服务正在运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reverseapi.dev/docs/configuration/sdks/">SDK selection · Reverse API Engineer</a></li>
<li><a href="https://pypi.org/project/reverse-api-engineer/0.2.4/">A tool to capture browser traffic for API reverse engineering</a></li>

</ul>
</details>

**标签**: `#API automation`, `#web scraping`, `#AI coding agents`, `#Python`, `#open source`

---

<a id="item-tech-news-3"></a>
### [阿里巴巴开源 open-code-review：规则流水线与 LLM 混合代码审查](https://github.com/alibaba/open-code-review) ⭐️ 7.0/10

阿里巴巴的 open-code-review 项目登上 GitHub 每日趋势榜，页面显示其今日新增 437 颗星、总星数 61,748。该项目以 Go 编写，仓库描述称其采用“确定性流水线 + LLM Agent”的混合架构，可生成精确到行级的审查评论，并内置覆盖 NPE、线程安全、XSS 和 SQL 注入的多语言规则集。项目还宣称兼容 OpenAI 与 Anthropic 接口；当前来源未提供版本号、许可证、基准测试或独立验证数据，上述能力均为仓库自述。

github · alibaba · 12月26日 17:56

**「背景」** 常规自动化代码审查通常依赖确定性的规则检查，而 LLM Agent 可承担更依赖上下文的审查任务。open-code-review 将这两类能力结合在同一工具中，项目官网将其定位为把阿里巴巴经过大规模验证的代码审查 Agent 引入开发者的工作流。项目资料称，用户可连接任意 LLM 并保持数据私密，只需配置模型端点即可开始使用。

**「影响」** 对开发者而言，兼容 OpenAI 与 Anthropic 接口意味着可以接入现有模型端点，而不是被绑定到单一模型供应商。但在现有信息下，许可证、规则集支持的具体语言清单以及性能基准均未披露，团队在评估引入前需要另行确认这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://open-codereview.ai/">Open Code Review</a></li>
<li><a href="https://github.com/richardsonjf/alibaba-open-code-review">GitHub - richardsonjf/alibaba-open-code-review: Battle-tested ...</a></li>

</ul>
</details>

**标签**: `#AI code review`, `#LLM agents`, `#open source`, `#Go`, `#security`

---

<a id="item-tech-news-4"></a>
### [Freenet 1.0 发布：去中心化匿名 P2P 网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

对 Freenet 用户和开发者而言，项目现已发布 1.0 版本，这是其去中心化、注重匿名性的点对点网络的一次重要版本更新。所提供的材料没有列出具体功能、兼容性条件或独立性能结果，因此目前只能确认这一版本发布。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 据 Freenet 官网，1.0 于 2026 年 12 月 25 日发布，定位为可替代万维网的去中心化网络，使开发者无需服务器即可构建实时应用，用户可通过浏览器访问。这一版本并非早期 Java 版 Freenet 的直接延续：新系统以 Rust 另行开发，最初名为 Locutus，后来非营利组织 Freenet Project, Inc. 的董事会决定让它承接 Freenet 这一名称，原项目社区则改名为 Hyphanet。

**「社区讨论」** 评论中的核心争论在于匿名性是否为 Freenet 的独特价值：有评论者认为，若不能提供强匿名性，它就相对于现有互联网缺乏卖点，而匿名既会带来有害内容也会带来自由言论；另一位评论者则强调，消费者匿名、创作者匿名和持久化假名身份是不同需求，不应混为一谈。也有用户报告，停止向对等节点提供服务时，运行 \`freenet service uninstall\` 并关闭 Mac 应用后相关服务仍在运行，最终发现安装留下了 root 属主的符号链接，需要手动删除，并据此认为当前版本对系统的侵入性过强。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://geeky.com.ng/2026/12/26/freenet-1-0-is-out-but-it-is-not-the-old-anonymous-network/">Freenet 1.0 Is Out, but It Is Not the Old Anonymous Network</a></li>
<li><a href="https://codesource.io/blog/freenet-1-0-architecture-rust-wasm-contracts-p2p-state">Freenet 1.0 Architecture: Rust, Wasm Contracts, and P2p State</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#peer-to-peer`, `#anonymity`, `#Rust`, `#open source`

---

<a id="item-tech-news-5"></a>
### [朝鲜黑客借美国 AI 工具窃取逾 1,400 名受害者文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

据《华尔街日报》调查的 Telegram 转述，一个朝鲜黑客团伙使用美国 AI 工具开发恶意软件，相关服务器上存有从超过 1,400 名受害者处窃取的文件；报道还称，在 10 月币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中 2 人为高管。黑客的 Claude 聊天标题显示，他们试图窃取密码和键盘输入；其常见手法是用虚假视频通话偷录受害者，再诱导对方“更新”应用以植入恶意软件、盗取加密货币，并用录像诱骗下一人。该转述未提供工具名称、入侵时间线或独立核实结果，相关规模和币安案关联仍需以完整调查报道及后续材料为准。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 这类攻击把社会工程学与恶意软件结合：攻击者先通过虚假视频通话建立信任，再以“应用更新”为名诱导安装窃密程序。具备代码生成能力的 AI 助手可能降低编写和迭代恶意代码的门槛，但本次转述并未说明具体使用了哪些模型或功能。

**「影响」** FBI 在 10 月 31 日的公告中指认朝鲜对币安逾 60 亿美元虚拟资产被盗负责，CNN 报道币安在攻击后暂停提现，这意味着事件对普通用户表现为提现一度中断，对交易平台则意味着员工终端和社交工程防线可能直接关联到平台资金安全。报道称该团伙在币安案前已入侵员工电脑，但所给摘要未证明这些入侵与后续失窃之间的直接因果关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack">North Korea Responsible for $6 Billion+ Binance Attack — FBI</a></li>
<li><a href="https://www.cnn.com/2026/10/30/tech/binance-crypto-heist-hnk-intl">Binance crypto hack: North Korea suspected to be behind ... - CNN</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI misuse`, `#North Korea`, `#cryptocurrency theft`, `#nation-state actors`

---

<a id="item-tech-news-6"></a>
### [蚂蚁百灵开源 Ling-3.3-flash：1M 上下文，AA 开源第二](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

12 月 26 日，蚂蚁百灵发布并开源 Ling-3.3-flash，支持 1M Token 上下文；每百万 Token 输入价 2.2 元、输出价 8.8 元，缓存命中价为 0.22 元。据新京报报道，第三方机构 Artificial Analysis 的智能指数显示，该模型得分从上一代的 30 分升至 41 分，在全球开源模型中排第二，在开源 Flash 模型中居首。上述分数为 Artificial Analysis 口径，这篇简报未给出架构、参数量或独立复现评测详情。

telegram · zaihuapd · 12月26日 07:55

**「背景」** Hugging Face 的 inclusionAI 页面显示，Ling-3.3-flash 是原生多模态混合专家模型，总参数 560B、每 token 激活 25B，可处理文本、图像和视频输入。该页面同时标注其与 Ling-3.2-flash 处于同一参数量级。

**「影响」** 对需要长上下文处理的开发者，1M Token 窗口和 0.22 元的缓存命中价提供了新的成本参照，选型时应按具体任务验证 AA 指数之外的实际表现和缓存命中率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/inclusionAI/Ling-3.3-flash">inclusionAI/ Ling - 3 . 3 - flash · Hugging Face</a></li>
<li><a href="https://deepinfra.com/inclusionAI/Ling-3.3-flash">Ling 3 . 3 Flash API | DeepInfra</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#context window`, `#benchmarks`, `#inference pricing`

---
{% endraw %}
