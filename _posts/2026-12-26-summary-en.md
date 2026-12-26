---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 41 items, 8 important content pieces were selected

---

**Technology News**
1. [Alibaba’s Open Code Review pairs deterministic checks with an LLM agent](#item-tech-news-1) ⭐️ 7.0/10
2. [Freenet 1.0 release](#item-tech-news-2) ⭐️ 7.0/10
3. [North Korean Hackers Used U.S. AI; Stolen Files Trace to Over 1,400 Victims](#item-tech-news-3) ⭐️ 7.0/10
4. [Ant Releases Ling-3.3-flash With Open Weights and a Million-Token Context](#item-tech-news-4) ⭐️ 7.0/10
5. [China Plans to Accelerate Rules for AI Data Use](#item-tech-news-5) ⭐️ 7.0/10
6. [agent-wechat offers a standalone Rust client for WeChat](#item-tech-news-6) ⭐️ 7.0/10
7. [Hackers Target Settlement Accounts Linked to Chinese Payment Firms](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China’s chipmaking equipment imports hit a record](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Alibaba’s Open Code Review pairs deterministic checks with an LLM agent](https://github.com/alibaba/open-code-review) ⭐️ 7.0/10

Alibaba’s Open Code Review appeared on GitHub’s daily trending list. The Go tool combines deterministic checks with an LLM agent to produce line-level code review comments, supports OpenAI and Anthropic, and includes rules across multiple languages for issues such as null-pointer errors, thread-safety problems, cross-site scripting, and SQL injection. The listing provides no benchmark data to substantiate its claims about speed or efficiency.

github · alibaba · Dec 26, 16:51

**「How it works」** According to the project documentation, Open Code Review began as Alibaba’s internal code review assistant. The command-line tool reads Git diffs and uses an agent to send changed files to a configurable model endpoint, so teams should check where that endpoint processes their code before using it on private repositories.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/alibaba/open-code-review/tree/main">GitHub - alibaba/open-code-review: Secure, fast, efficient ...</a></li>
<li><a href="https://github.com/alibaba/open-code-review/blob/main/README.md">open-code-review/README.md at main · alibaba/open ... - GitHub</a></li>

</ul>
</details>

**Tags**: `#automated code review`, `#LLM agents`, `#static analysis`, `#application security`, `#Go`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 release](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

The Freenet project posted a 1.0 release announcement for its decentralized networking platform. The supplied item does not specify what changed from earlier versions or what anonymity protections 1.0 provides.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「How Freenet works」** Freenet describes itself as an alternative to the World Wide Web that lets developers build real-time applications without servers. In the project's model, even an application's creator does not inherently control its users.

**「Uninstalling Freenet」** Users who want to remove Freenet and its data can follow the project's instructions for their operating system and installation method.

**「Anonymity and service shutdown」** One commenter argued that strong anonymity is what would distinguish Freenet from the existing internet, while another noted that anonymity serves different purposes for readers and publishers. A macOS user reported that the service kept running after they ran \`freenet service uninstall\` and closed the app; the report was not independently verified.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://freenet.org/uninstall/">Uninstalling Freenet | Freenet</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralized networking`, `#network anonymity`, `#service lifecycle`

---

<a id="item-tech-news-3"></a>
### [North Korean Hackers Used U.S. AI; Stolen Files Trace to Over 1,400 Victims](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

North Korean hackers used U.S. AI tools to develop malware, and servers linked to the group held files stolen from more than 1,400 victims, according to a Telegram post summarizing a Wall Street Journal investigation. The reported titles of Claude chats indicate that the hackers tried to steal passwords and capture keystrokes. The group reportedly compromised computers belonging to at least five Binance employees, including two executives, before October’s roughly $6 billion theft, but the account does not establish that those intrusions enabled the theft.

telegram · zaihuapd · Dec 26, 05:56

**「How the ruse worked」** The group reportedly used fake video calls to record victims and persuade them to install what appeared to be an app update but was actually malware. The attackers then reused recordings to deceive other targets.

**Tags**: `#AI滥用`, `#恶意软件`, `#社会工程`, `#加密货币盗窃`, `#朝鲜黑客`

---

<a id="item-tech-news-4"></a>
### [Ant Releases Ling-3.3-flash With Open Weights and a Million-Token Context](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

Ant released Ling-3.3-flash with open weights and support for a 1 million-token context window. API pricing is 2.20 yuan per million input tokens, 8.80 yuan per million output tokens, and 0.22 yuan per million cache-hit tokens. The report says the model scored 41 on the Artificial Analysis Intelligence Index, up from 30 for its predecessor, ranking second among open-weight models worldwide and first among open-weight Flash models.

telegram · zaihuapd · Dec 26, 07:55

**「How to read the ranking」** Artificial Analysis lets readers filter its leaderboard by model type and whether the weights are open, so the reported second-place ranking applies to the open-weight category, not to all models. Its model page lists a score of 41 for Ling-3.3-flash and a median of 30 among open-weight models with more than 150 billion parameters.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/ling-3-3-flash">Ling 3 . 3 Flash - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#开源大语言模型`, `#长上下文`, `#模型基准评测`, `#API 定价`

---

<a id="item-tech-news-5"></a>
### [China Plans to Accelerate Rules for AI Data Use](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 7.0/10

China plans to speed up rulemaking to support the use of lawfully obtained data for AI training and inference, CCTV reported on December 26. The National Data Administration said it would develop more detailed guidance on data ownership, revenue sharing, and security governance. The report did not disclose specific provisions or a timetable.

telegram · zaihuapd · Dec 26, 11:05

**「Why it matters」** Training uses data to build or update a model, while inference uses a trained model to produce outputs. The planned rules would cover data use at both stages.

**Tags**: `#中国数据政策`, `#AI训练与推理`, `#数据权属`, `#数据安全治理`

---

<a id="item-tech-news-6"></a>
### [agent-wechat offers a standalone Rust client for WeChat](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

The open-source agent-wechat project implements the WeChat protocol in Rust so users can connect without running the official client or relying on DLL hooks or UI automation. The Telegram post describes a desktop app, CLI, HTTP, SSE and WebSocket interfaces, and an AI-agent plugin, and says the project can read and write the official Linux client's encrypted database in place. The post lists features including one-to-one and group audio and video calls, payments, and mini programs, but provides no reproducible tests to establish feature coverage or compatibility.

telegram · zaihuapd · Dec 26, 14:33

**「Supported baseline」** The repository documents Linux x64 and ARM64 with glibc 2.36 or later and Rust 1.93.1 as its development and release baseline. Its compatibility checks covered a specific family of official WeChat for Linux profiles; other profile layouts require separate validation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat/blob/main/packages/native-client-rust/README.md">agent-wechat/packages/native-client-rust/README.md ... - GitHub</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#微信协议`, `#开源客户端`, `#跨平台开发`, `#AI 智能体集成`

---

<a id="item-tech-news-7"></a>
### [Hackers Target Settlement Accounts Linked to Chinese Payment Firms](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

Caixin reported on December 26, citing payment industry sources, that attackers compromised settlement accounts tied to direct bank connections at more than 50 third-party payment institutions in mainland China. Some companies lost millions of yuan to unauthorized transfers, and the latest reported wave occurred on the night of December 24. Industry sources said attackers compromised corporate ERP and office automation systems and altered their code to send transfer instructions to banks. The report says attackers used AI tools but does not specify what the tools did or establish the full extent of the losses.

telegram · zaihuapd · Dec 26, 15:08

**「How direct bank connections work」** A direct bank connection lets a company's software send payment instructions to its bank. In one reported case involving a financial loss, the company obtained that connection through an agent of a Shanghai-based third-party payment institution.

**「What companies should check」** Companies using direct bank connections should reconcile recent transfers against independently approved payment records: in the reported incidents, fraudulent instructions reached banks through the companies' existing connections.

**Tags**: `#支付安全`, `#银企直连`, `#企业系统安全`, `#AI辅助攻击`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China’s chipmaking equipment imports hit a record](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.0/10

China imported a record US$31.5 billion in chipmaking equipment in the first 11 months of 2026, according to data compiled by SemiAnalysis.

telegram · zaihuapd · Dec 26, 12:13

**「Background」** Imports totaled US$30.5 billion in the same period of 2025; in 2026, purchases shifted toward equipment that adds or removes layers of material and away from machines that print circuit patterns.

**「Impact」** Singapore and Malaysia have become important sources of equipment for Chinese chip factories as U.S. suppliers expand production in Southeast Asia.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys">China &#x27;s chipmaking equipment imports hit... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**Tags**: `#中国半导体设备进口`, `#光刻设备`, `#刻蚀与沉积设备`, `#东南亚设备供应链`

---
{% endraw %}
