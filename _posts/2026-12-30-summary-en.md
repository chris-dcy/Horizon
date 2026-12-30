---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 29 items, 29 important content pieces were selected

---

**Technology News**
1. [nv-uefi-unlocker: Rust UEFI pre-driver unlocks NVIDIA GPU features](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird releases Windows alpha of its independent browser engine](#item-tech-news-2) ⭐️ 8.0/10
3. [Impeccable adds design review vocabulary for coding agents](#item-tech-news-3) ⭐️ 7.0/10
4. [Down the USB-C Rabbit Hole: Power Delivery Compliance Quirks](#item-tech-news-4) ⭐️ 7.0/10
5. [Jonathan Huang's Intuitive Visual Guide to How LLMs Work](#item-tech-news-5) ⭐️ 7.0/10
6. [Fingerprinting the Terminally Online: Terminal Emulators Leak via Escape Sequences](#item-tech-news-6) ⭐️ 7.0/10
7. [Cursor's Official Plugin Repository Appears on GitHub Trending](#item-tech-news-7) ⭐️ 6.0/10
8. [OpenBMB VoxCPM2 tokenizer-free multilingual TTS trends on GitHub](#item-tech-news-8) ⭐️ 6.0/10
9. [BitterSecurity/Decepticon Trends on GitHub as Autonomous Red-Team Agent](#item-tech-news-9) ⭐️ 6.0/10
10. [RAGFlow Trends on GitHub as Agent-Native RAG Engine](#item-tech-news-10) ⭐️ 6.0/10
11. [MinerU Trends on GitHub as Open-Source Document Parser for LLM Workflows](#item-tech-news-11) ⭐️ 6.0/10
12. [Holiday Website Shutdowns Prompt Security-vs-Availability Debate](#item-tech-news-12) ⭐️ 6.0/10
13. [California to Give Customers a Right to Speak With a Human](#item-tech-news-13) ⭐️ 6.0/10
14. [Withings reverses GrapheneOS app ban after community pushback](#item-tech-news-14) ⭐️ 6.0/10
15. [agent-sprite-forge Adds Browser-Playable 2D Games to Agent Skills](#item-tech-news-15) ⭐️ 5.0/10
16. [mattpocock/skills collects agent skills from .agents directory](#item-tech-news-16) ⭐️ 5.0/10
17. [coreyhaines31/marketingskills trends on GitHub as Claude Code marketing skills](#item-tech-news-17) ⭐️ 5.0/10
18. [obra/superpowers: Agentic Skills Framework Trends on GitHub](#item-tech-news-18) ⭐️ 5.0/10
19. [NousResearch/hermes-agent trends on GitHub without technical details](#item-tech-news-19) ⭐️ 5.0/10
20. [Blog post argues RSS is the best social-media model](#item-tech-news-20) ⭐️ 5.0/10
21. [Shrooms.md: a 'recreational drug' skill file for LLM agents](#item-tech-news-21) ⭐️ 5.0/10
22. [Firecrawl/firecrawl listed on GitHub daily trending with 226,347 stars](#item-tech-news-22) ⭐️ 4.0/10
23. [togg53192-cmd/jailbreaks Jailbreak List Trends With 32,893 Stars](#item-tech-news-23) ⭐️ 4.0/10
24. [Paused agent-wechat repository appears on GitHub trending](#item-tech-news-24) ⭐️ 3.0/10
25. [Moltskin-Browser: patched-Chromium anti-detect browser with MCP runtime](#item-tech-news-25) ⭐️ 3.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [Fed minutes point to further rate hikes, with some open to larger moves](#item-finance-news-1) ⭐️ 9.0/10
2. [Sri Lanka authorizes EHang autonomous air-taxi sightseeing](#item-finance-news-2) ⭐️ 6.0/10
3. [Prediction markets split on Fed's 2027 rate path](#item-finance-news-3) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker: Rust UEFI pre-driver unlocks NVIDIA GPU features](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

physicsdolphin/nv-uefi-unlocker is a Rust-based UEFI pre-driver tool for unlocking NVIDIA GPU features such as SS, ReBAR, and GPC/TPC across Windows, Linux, Hackintosh, and other EFI-bootable systems. Its repository describes a firmware chain—SEC2 scrubber, FWSEC/WPR2, a signed Booter, and a general-purpose arbitrary-PLM-attack falcgen-payload—and claims verification on most RTX 20, 30, and 40 series and GTX 16 series GPUs. The supplied GitHub Trending snapshot reports 5,789 stars and 1,217 stars added that day, but provides no independent test methodology or per-card results.

github · physicsdolphin · Dec 30, 23:26

**「Background」** UEFI pre-driver tooling acts before the operating system's NVIDIA driver loads; Notebookcheck describes nv-uefi-unlocker as running in the UEFI DXE window and completing its firmware transaction there \(tool-2-3\). That placement is the key distinction from OS-level utilities, because the unlock is attempted before Windows, Linux, or another EFI-booted OS hands control to its GPU driver.

**「Impact」** For users with the listed NVIDIA generations, the practical appeal is an unlock path that runs before Windows, Linux, or Hackintosh drivers load, so it is presented as working outside any single OS driver stack. However, the only supplied evidence is the repository description and trending metrics, and the claim of support on “most” RTX 20/30/40 and GTX 16 cards leaves untested card variants and failure modes unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/UEFI-level-pre-driver-Nvidia-GPU-unlocker-now-available-for-RTX-2xxx-3xxx-and-4xxx-GPUs-on-Windows-and-Linux.1438153.0.html">UEFI -level pre-driver Nvidia GPU unlocker now... - Notebookcheck News</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#firmware security`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [Ladybird releases Windows alpha of its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent browser engine built from scratch rather than derived from Chromium, has released a Windows alpha. The Windows build extends the project's alpha software to another desktop platform, but it is not a stable or feature-complete release.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird's announcement says the Windows alpha starts with version 2026.53.0 and that the team had originally planned to ship Windows support much later. The project had already been distributing alpha builds for macOS and Linux.

**「Impact」** Users should treat the Windows build as test software: the project's documentation warns that some websites will not work and that the browser will crash sometimes, and asks users to report broken sites from inside the browser.

**「Community discussion」** Commenters reported early hands-on results: one measured about 112MB at an empty start, roughly 570MB while playing a YouTube video, and around 1.5GB with five or six heavy sites open, with memory dropping immediately after tabs were closed, while another found some canvas-heavy sites and a WebAssembly instrument slower than Chrome on macOS. Rezo argued that the engine's small runtime, APIs and license make it the first non-Chromium engine well suited to embedding, and several users welcomed the absence of default search deals and outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#Ladybird`, `#open source`, `#Windows`, `#web platform`

---

<a id="item-tech-news-3"></a>
### [Impeccable adds design review vocabulary for coding agents](https://github.com/pbakaus/impeccable) ⭐️ 7.0/10

pbakaus/impeccable, a repository that supplies coding agents with design-oriented commands, is trending on GitHub's daily list with 133,964 total stars and 1,077 stars added today. Its description positions it as "the design vocabulary for your coding agent," offering steer commands such as polish and bolder plus review commands such as critique and audit intended to catch "AI slop before it ships." GitHub lists the repository's programming language as Rust. The supplied metadata contains no implementation details, benchmarks, or evidence of how the commands perform in practice.

github · pbakaus · Dec 30, 23:26

**「Background」** Impeccable is packaged as agent skills: according to its listed instructions, running \`npx impeccable install\` from a project root installs the skills into a developer's coding tools, after which the agent can be told to polish, go bolder, critique, or audit. A third-party skills directory describes the project as offering those commands alongside a "deterministic detector for AI slop," though that characterization is not confirmed by the repository's own description. This is a distribution pattern for coding-agent extensions rather than a standalone application, which is consistent with an npx install path even though GitHub tags the repository as Rust.

**「Impact」** Because the commands are delivered as agent skills invoked in natural language rather than as a build-time linter, teams adopting Impeccable would need to check on their own codebase whether a given coding agent follows the polish, bolder, critique, and audit instructions as intended; the star count alone does not establish that.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pbakaus/impeccable">pbakaus / impeccable : The design vocabulary for your coding agent .</a></li>
<li><a href="https://claudeskillsgithub.com/repositories/impeccable">impeccable ( pbakaus ): Claude Skills Repo | Claude Skills Hub</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#design tooling`, `#Rust`, `#GitHub trending`

---

<a id="item-tech-news-4"></a>
### [Down the USB-C Rabbit Hole: Power Delivery Compliance Quirks](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep-dive examines the complexity behind USB-C charging and USB Power Delivery compliance, focusing on the charger and device quirks that cause cables and ports to behave unexpectedly. The piece covers compliance pitfalls and multi-port renegotiation, where a charger renegotiates power across ports when devices are plugged in or removed. Readers add practical cable-inspection tools and concrete renegotiation examples in the discussion.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Why USB-C charging has compliance traps」** USB-C power negotiation depends on the configuration channel \(CC\) pins: a charger will not raise its 5 V output until it detects the required pull-down resistance on CC, which is 5.1 kΩ per CC pin in a compliant device. Devices that omit or misconfigure these resistors can therefore fail to charge from a standards-compliant USB-C charger while working fine with non-compliant ones.

**「Practical consequences for users」** Commenters describe the real-world cost of these gaps: a compliant PD charger may simply refuse to power a non-compliant USB-C device, and on multi-port chargers, unplugging one device can trigger renegotiation that briefly disrupts power to the others. Anyone trying to standardize on a single charger and cable set should verify device compliance and expect renegotiation behavior on shared multi-port bricks.

**「Community reports and tools」** Commenters report that many cheap USB-C devices lack the two pull-down resistors and will not charge from PD-compliant chargers, with a short USB-A to USB-C cable cited as the least annoying workaround. One reader describes an Anker 240 W four-port USB-C/A/AC desktop hub whose ports all renegotiated when a MacBook was unplugged, causing a HomePod mini on the same hub to reboot. Others recommend cable-inspection tools: whatcable for macOS and usbeehive, a Rust implementation for Linux with a companion GNOME extension called usbee.

<details><summary>References</summary>
<ul>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB - C Cables Won&#x27;t Charge Your Device (and the Fix)</a></li>
<li><a href="https://dev.to/dibyaprakash_pradhan/your-usb-c-board-gets-no-power-from-a-c-to-c-cable-its-two-51-ko-resistors-156m">Your USB - C Board Gets No Power From... - DEV Community</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#USB Power Delivery`, `#hardware`, `#compliance`, `#charging`

---

<a id="item-tech-news-5"></a>
### [Jonathan Huang's Intuitive Visual Guide to How LLMs Work](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang's "How LLMs work" is an intuitive, visual technical explainer aimed at readers who want a primer on LLM fundamentals. It is an educational resource rather than an announcement of a new model, version, or capability. Its Hacker News thread drew substantive reader discussion about the explanation and about how reasoning models differ from earlier LLMs.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** The guide's starting example is the prompt "The capital of France is"; it asks how a program would produce "Paris" and explains that LLMs train a series of weights that, when run through the model, predict the next word. That next-word prediction is the prerequisite mechanism the explainer builds on.

**「Community Discussion」** Commenters praised the guide's presentation and recommended Stephen Wolfram's 2023 explainer as a companion, while eps asked how the next-token framework explains a multi-step stoichiometry calculation. liuliu challenged the guide's claim that repeating an instruction at the end of a prompt can improve accuracy, arguing that reasoning tokens may now serve the same purpose; Certify7513 described reasoning as trying candidate answers and self-correcting.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jonathanlhuang.com/llms/">How LLMs work · Jonathan Huang</a></li>

</ul>
</details>

**Tags**: `#LLM fundamentals`, `#technical explainer`, `#visualization`, `#AI education`, `#Hacker News`

---

<a id="item-tech-news-6"></a>
### [Fingerprinting the Terminally Online: Terminal Emulators Leak via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 conference talk by Ryan Castellucci demonstrates that terminal emulators can leak identifying information when they receive carefully crafted escape sequences. The presentation, titled “Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color,” examines terminal fingerprinting and its privacy implications rather than announcing a product release or fix.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators interpret control and escape sequences differently, so their handling of such input can expose implementation-specific behavior. The session is listed as a 40C3 talk by Ryan Castellucci at the 40th Chaos Communication Congress.

**「Impact」** Because the leak comes from the terminal’s responses, a remote program that can send escape sequences may be able to narrow which emulator a user is running even if the advertised TERM value is generic. Users who care about this metadata should not rely on TERM alone to conceal their terminal.

**「Community discussion」** Commenter jquast, who says they have worked on the problem for several years, reports identifying terminals through unique Unicode width measurements and the latency of automatic Cursor Position Report responses. nuc1e0n argues that auto-detecting 256- or 24-bit ANSI support through heuristics is neither reliably possible nor desirable, and recommends showing users output and asking what they see instead.

<details><summary>References</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-7"></a>
### [Cursor's Official Plugin Repository Appears on GitHub Trending](https://github.com/cursor/plugins) ⭐️ 6.0/10

The cursor/plugins repository, which contains Cursor's plugin specification and official plugins, is listed on GitHub's daily trending page with 32,577 total stars and 2,631 stars added that day. The repository is written in TypeScript. The supplied listing provides no version number, release notes, or architectural details.

github · cursor · Dec 30, 23:26

**「Background」** According to the repository listing, each official plugin is a standalone directory at the repository root with its own .cursor-plugin/plugin.json manifest. A third-party report describes 31 official plugins that connect tools such as Gmail, Salesforce, and Zoom to agents.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/cursor/plugins?trk=public_post_comment-text">GitHub - cursor / plugins : Cursor plugin specification and official ...</a></li>
<li><a href="https://metallab.ai/en/2026/8/cursor-plugins-cursor-plugin-specification-and-official-plugins">Cursor releases 31 official plugins linking Gmail, … — METAL</a></li>

</ul>
</details>

**Tags**: `#Cursor`, `#IDE plugins`, `#AI coding tools`, `#TypeScript`, `#open source`

---

<a id="item-tech-news-8"></a>
### [OpenBMB VoxCPM2 tokenizer-free multilingual TTS trends on GitHub](https://github.com/OpenBMB/VoxCPM) ⭐️ 6.0/10

OpenBMB's VoxCPM repository is trending on GitHub, highlighting VoxCPM2, a Python tokenizer-free text-to-speech project for multilingual speech generation, voice design, and voice cloning. The listing reports 46,662 total stars and 487 stars added today, but provides no benchmarks, release notes, compatibility details, or independent evidence of performance.

github · OpenBMB · Dec 30, 23:26

**「Background」** VoxCPM's tokenizer-free approach addresses a speech-synthesis trade-off in which discrete tokens provide stability but limit expressiveness, while continuous signals preserve acoustic richness but can accumulate errors. An earlier 0.5B VoxCPM model was presented for context-aware speech generation and zero-shot voice cloning, and the current listing brands the repository as VoxCPM2.

**「Impact」** Developers integrating VoxCPM2 must account for a 2B-parameter MiniCPM-4-backed model trained on over 2 million hours of multilingual speech, with 30-language support and 48 kHz output—a substantially larger footprint than compact TTS systems—and should benchmark it against their own latency and quality requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2509.24650v1">VoxCPM : Tokenizer - Free TTS for Context-Aware Speech Generation...</a></li>
<li><a href="https://huggingface.co/openbmb/VoxCPM-0.5B">openbmb / VoxCPM -0.5B · Hugging Face</a></li>
<li><a href="https://github.com/OpenBMB/VoxCPM">OpenBMB / VoxCPM : VoxCPM 2: Tokenizer-Free TTS for Multilingual ...</a></li>

</ul>
</details>

**Tags**: `#Text-to-Speech`, `#Open Source`, `#Multilingual AI`, `#Voice Cloning`, `#Python`

---

<a id="item-tech-news-9"></a>
### [BitterSecurity/Decepticon Trends on GitHub as Autonomous Red-Team Agent](https://github.com/BitterSecurity/Decepticon) ⭐️ 6.0/10

BitterSecurity/Decepticon, described on its GitHub repository as an "Autonomous Hacking Agent for Red Team," appeared in GitHub's daily trending list on December 30, 2026, with 32,020 total stars and 2,028 stars gained that day. The supplied listing identifies it as a Python project but provides no documentation, version details, or evidence of how the agent works or performs.

github · BitterSecurity · Dec 30, 23:26

**「Background」** According to its GitHub page, the latest final open-source release provides a terminal CLI and a Docker Compose stack, and the published v2.2.2 Compose setup uses decepticon-langgraph and langgraph dev \(tool-1-1\). A third-party tool listing also advertises a browser-based cloud option for running red-team engagements \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/BitterSecurity/Decepticon">GitHub - BitterSecurity / Decepticon : Autonomous Hacking Agent ...</a></li>
<li><a href="https://kitploit.com/en/tools/github/bittersecurity/decepticon">Decepticon — Autonomous LLM red team agent that plans... | Kitploit</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#cybersecurity`, `#red teaming`, `#open source`, `#Python`

---

<a id="item-tech-news-10"></a>
### [RAGFlow Trends on GitHub as Agent-Native RAG Engine](https://github.com/infiniflow/ragflow) ⭐️ 6.0/10

A GitHub daily trending snapshot dated Dec. 30, 2026 lists infiniflow/ragflow, an agent-native database and RAG engine written in Go, with 97,188 total stars and 626 stars added that day. The listing describes the project as a retrieval-augmented generation engine that grew into context infrastructure. The snapshot provides no evidence of a specific new release or technical change.

github · infiniflow · Dec 30, 23:26

**「Background」** Retrieval-augmented generation \(RAG\) grounds LLM outputs in external or proprietary data rather than relying only on model training. RAGFlow is an open-source RAG engine from infiniflow that combines RAG with agent capabilities to create a context layer for LLMs, and it is distributed under Apache-2.0.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow / ragflow : RAGFlow is an agent - native database ...</a></li>
<li><a href="https://agentrank.store/agents/ragflow/">ragflow : GitHub Stars, Growth &amp; Alternatives | AgentRank</a></li>
<li><a href="https://ossradar.net/repo/infiniflow/ragflow">RAGFlow ( infiniflow / ragflow ): +206 this week · OSS Radar</a></li>

</ul>
</details>

**Tags**: `#RAG`, `#retrieval-augmented generation`, `#open-source`, `#Go`, `#context infrastructure`

---

<a id="item-tech-news-11"></a>
### [MinerU Trends on GitHub as Open-Source Document Parser for LLM Workflows](https://github.com/opendatalab/MinerU) ⭐️ 6.0/10

opendatalab's MinerU appeared on GitHub's daily trending list with 89,674 total stars and 487 stars added that day. The Python project converts complex documents such as PDFs and Office files into LLM-ready Markdown or JSON for agentic workflows. The trending entry carries no new release, benchmark, or technical change, so the listing reflects accumulated adoption rather than a shipped update.

github · opendatalab · Dec 30, 23:26

**「Context」** Converting heterogeneous documents into machine-readable Markdown or structured JSON is a common ingestion step for retrieval-augmented generation and agent pipelines, which typically expect text rather than page-formatted binaries. MinerU is one of the open-source Python options positioned for that parsing step.

**「What it supports」** For teams assessing document-ingestion tools, the project's documentation describes parsing of PDF and OFD files, Microsoft Office, WPS Office, OpenDocument, Apple iWork, LaTeX, EPUB, and web documents, with OCR applied to scans and document images and output in Markdown or structured JSON; the same documentation references a MinerU 4.x engine and states that it extracts figures and equations and joins text and tables across pages. Because the trending listing itself includes no benchmark or release details, format compatibility is the verifiable takeaway, while parsing accuracy would need independent testing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">GitHub - opendatalab/ MinerU : Transforms complex documents like...</a></li>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU</a></li>

</ul>
</details>

**Tags**: `#document parsing`, `#LLM workflows`, `#PDF conversion`, `#open source`, `#Python`

---

<a id="item-tech-news-12"></a>
### [Holiday Website Shutdowns Prompt Security-vs-Availability Debate](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 6.0/10

A blog post titled “A list of websites that are closed for the holidays” compiles sites that paused operations over the year-end period, and the Hacker News thread turns it into a discussion of undisclosed incidents and availability tradeoffs. Commenters report that DigitalOcean’s Paperspace platform has been offline since December 22 for subscription customers—with console and API access disabled despite an operational data center—after an email citing “suspicious activity,” and that Hanseatic Bank’s online banking was down from December 21 under a “maintenance” label before a cyber incident was disclosed nine days later. Others cite an Erie Insurance customer portal outage since December 15 and Australian government guidance favoring “security over availability.”

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**「Background」** Paperspace, the cloud GPU and machine-learning platform named in the thread, has been part of DigitalOcean since DigitalOcean acquired it in 2023. Hanseatic Bank is a Hamburg-based private bank in the Société Générale group.

**「Impact」** For Paperspace subscribers, the reported eight-day shutdown means the platform’s console and API are unavailable even though its data center remains operational, so customers cannot manage workloads through normal interfaces. Teams relying on such services should confirm alternate access and support paths during prolonged holiday shutdowns.

**「Community Discussion」** Commenters disagree over whether prolonged holiday shutdowns are prudent security measures or opaque incident handling: one calls Australia’s “security over availability” guidance sensible and expects it to become the norm, while others criticize Paperspace’s eight-day shutdown and Hanseatic Bank’s nine-day delay in disclosing a cyber incident as disproportionate or intransparent. Another commenter reports AI bot scanning of small sites starting December 25, and a separate comment says some Erie Insurance autopay customers received email stating that bank routing and account numbers were compromised.

<details><summary>References</summary>
<ul>
<li><a href="https://www.paperspace.com/">NVIDIA H100 for AI &amp; ML Workloads | Cloud GPU Platform</a></li>
<li><a href="https://fastero.com/blog/paperspace-gradient">Paperspace Gradient in 2026 : Is It Still Free? Pricing, Limits and What...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hanseatic_Bank">Hanseatic Bank - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#incident-response`, `#service-availability`, `#cloud-infrastructure`, `#community-discussion`

---

<a id="item-tech-news-13"></a>
### [California to Give Customers a Right to Speak With a Human](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/) ⭐️ 6.0/10

California is set to give customers a right to speak with a human representative rather than being confined to automated support, turning human access into a regulatory requirement. The move has prompted debate about whether regulators should target AI customer-support quality, automation itself, or the outcome customers receive.

hackernews · cainxinth · Dec 30, 14:15 · [Discussion](https://news.ycombinator.com/item?id=51119124)

**「The law」** California’s measure is the Right to Human Customer Service Act \(AB 1609\), which applies to businesses with more than $500 million in annual nationwide revenue, according to summaries of the law. It is set to take effect on January 1, 2027, and requires access to a human agent within 15 minutes, with fines for noncompliance.

**「Practical effect」** For covered companies, the requirement means customer-support workflows must include a reachable human path, not only a chatbot or an email queue. That creates a staffing and routing obligation for large support organizations.

**「Debate」** Commenters focused less on whether AI is used than on whether support is effective: one argued the law should mandate quality outcomes rather than a human channel, warning it could become a jobs program if AI support becomes better and cheaper, while others described frustrating AI-only support and human agents who did not understand technical problems. A commenter reading the text pointed to a 15-minute cap on individual holds, a one-hour limit on total wait time, broad coverage of prospective customers, and a free-tier carve-out that may narrow that coverage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.labyrinthinsights.com/insights/ai-customer-service-law">&quot; Right to speak to a human &quot; emerges as... | Labyrinth Insights</a></li>
<li><a href="https://www.marketresearchintellect.com/blog/california-human-customer-service-option/">California requires human customer service access</a></li>
<li><a href="https://geekblog.net/tech-news/california-ab-1609-human-customer-service-agent-15-minutes/">AB 1609: California Right to a Human Customer Service Agent</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#customer support automation`, `#California regulation`, `#AI chatbots`

---

<a id="item-tech-news-14"></a>
### [Withings reverses GrapheneOS app ban after community pushback](https://support.withings.com/hc/en-us/community/posts/54581480694033) ⭐️ 6.0/10

Withings has reversed its block on running the Withings Android app on GrapheneOS after community pushback, according to the supplied discussion and the linked Withings community post. A quoted release note for update 26.50.1, dated Dec. 21, 2026, said Google Play Integrity now required a registered OS and that the app would not work on GrapheneOS or microG even with the Play Store installed. Commenters welcomed the reversal but disputed Withings' characterization of the restriction as unintentional, noting that the release notes explicitly listed GrapheneOS as unsupported.

hackernews · privacyishuman · Dec 30, 17:30 · [Discussion](https://news.ycombinator.com/item?id=51121469)

**「Background」** GrapheneOS is a security- and privacy-focused mobile OS with Android app compatibility that does not include Google Play services or microG. Withings' Android app adopted Google's Play Integrity API, and the resulting block affected GrapheneOS and microG devices even when the Play Store was installed, preventing owners from using Withings watches, scales, and sleep trackers through the app.

**「Impact」** The reversal restores compatibility, but it does not change how the restriction was enforced: inside Withings' app through Play Integrity. GrapheneOS's attestation guide states that apps blocking the OS this way do so because GrapheneOS does not license Google Mobile Services, and characterizes that as enforcing Google's business interests rather than security.

**「Community discussion」** Commenters welcomed Withings' prompt apology and reversal as evidence that pushback can work, while one commenter argued the unintentional explanation was implausible because the release notes explicitly listed GrapheneOS as unsupported. Another commenter said they had already bypassed the app and cloud by using a Withings blood-pressure monitor locally over Bluetooth Low Energy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/withings-blocks-grapheneos-3750519/">Withings drops GrapheneOS compatibility with latest app update</a></li>
<li><a href="https://grapheneos.org/">GrapheneOS : the private and secure mobile OS</a></li>
<li><a href="https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems">Google Play Integrity locks out alternative... - Consumer Rights Wiki</a></li>

</ul>
</details>

**Tags**: `#GrapheneOS`, `#Android`, `#mobile privacy`, `#Withings`, `#Play Integrity`

---

<a id="item-tech-news-15"></a>
### [agent-sprite-forge Adds Browser-Playable 2D Games to Agent Skills](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 5.0/10

0x0funky/agent-sprite-forge, a Python repository of agent skills, now covers whole browser-playable 2D games in addition to characters, moves, and maps, according to its GitHub description. The repository had 14,725 total stars and gained 2,252 stars in the daily count shown by the trending listing. The supplied listing provides no installation instructions, supported-agent details, or technical explanation, so it does not establish how the game-generation capability works or whether it has been independently tested.

github · 0x0funky · Dec 30, 23:26

**「Background」** agent-sprite-forge is built around agent skills, packaged capabilities that agents can invoke, and an external profile lists support for Claude Code, Codex, and Grok. That profile describes the earlier focus as generating 2D sprite sheets, transparent PNG frames, animated GIFs, and map assets from prompts.

<details><summary>References</summary>
<ul>
<li><a href="https://github.day/resources/agent-sprite-forge">agent - sprite - forge : Agent Skill for generating… | github .day</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#2D game art`, `#generative AI`, `#Python`, `#GitHub trending`

---

<a id="item-tech-news-16"></a>
### [mattpocock/skills collects agent skills from .agents directory](https://github.com/mattpocock/skills) ⭐️ 5.0/10

mattpocock/skills is a Shell-based GitHub repository that packages reusable agent skills from the author’s \`.agents\` directory for developers using AI coding agents. It appears on GitHub’s daily trending list with 1,703 stars added today and 362,334 total stars, as supplied by the listing. The available listing provides no documentation or evaluation of what the individual skills do.

github · mattpocock · Dec 30, 23:26

**「Background」** Agent skills are reusable instruction files that coding agents can load from project directories such as \`.agents\`. The repository’s GitHub listing shows installation via \`npx skills @latest add mattpocock/skills\`, with an \`-a\` option for agents including Cursor, opencode, Devin, Windsurf, Amp, and Pi; it also says to include \`setup-matt-pocock-skills\` when the installer asks which skills to take.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock / skills : Skills for Real Engineers . Straight from...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#developer tooling`, `#open source`, `#GitHub trending`, `#shell`

---

<a id="item-tech-news-17"></a>
### [coreyhaines31/marketingskills trends on GitHub as Claude Code marketing skills](https://github.com/coreyhaines31/marketingskills) ⭐️ 5.0/10

coreyhaines31/marketingskills is a JavaScript repository that packages marketing skills for Claude Code and AI agents across CRO, copywriting, SEO, analytics, and growth engineering. It is listed as a GitHub daily trending repository with 69,899 total stars and 409 stars added today.

github · coreyhaines31 · Dec 30, 23:26

**「Background」** Third-party listings describe the project as an open-source skill collection for AI coding assistants, with installation through the \`skills\` CLI targeting Claude Code and compatibility listed for Claude Code, Codex CLI, and ChatGPT.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/coreyhaines31/marketingskills">coreyhaines 31 / marketingskills : Marketing skills for Claude Code ...</a></li>
<li><a href="https://skillsllm.com/skill/marketingskills">marketingskills - AI Agents on GitHub (65.1k ) | SkillsLLM</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Claude Code`, `#marketing automation`, `#open source`, `#GitHub trending`

---

<a id="item-tech-news-18"></a>
### [obra/superpowers: Agentic Skills Framework Trends on GitHub](https://github.com/obra/superpowers) ⭐️ 5.0/10

obra/superpowers, a Shell-based agentic skills framework and software development methodology, is trending on GitHub's daily list with 580 stars added that day and a reported 346,087 total stars. The entry contains repository metadata and a one-line description rather than a release announcement. It gives developers a framework and methodology to evaluate, but the supplied material includes no version, supported-agent list, or independent performance evidence.

github · obra · Dec 30, 23:26

**「Background」** The project's README describes Superpowers as a complete software development methodology for coding agents, built on composable skills plus initial instructions that make sure the agent uses them.

**「Practical Impact」** A third-party guide discusses superpowers under a Claude Code heading and compares it with Archon and multica; because the supplied repository metadata lists no supported agents or versions, teams should verify compatibility with their coding-agent setup before adopting it.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/obra/superpowers">GitHub - obra / superpowers : An agentic skills framework &amp; software...</a></li>
<li><a href="https://agentconn.com/blog/obra-superpowers-agentic-skills-framework-guide/">obra / superpowers : Claude Code Skills Framework Guide</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#developer tools`, `#software methodology`, `#GitHub trending`, `#Shell`

---

<a id="item-tech-news-19"></a>
### [NousResearch/hermes-agent trends on GitHub without technical details](https://github.com/NousResearch/hermes-agent) ⭐️ 5.0/10

NousResearch/hermes-agent, a Python AI agent project from Nous Research, appeared on GitHub's daily trending list with 278,187 total stars and 779 stars added that day. Its listed description is only "The agent that grows with you." The supplied trending entry includes no README, architecture, benchmarks, release notes, or compatibility details.

github · NousResearch · Dec 30, 23:26

**「Context」** The project's README describes Hermes Agent as a self-improving AI agent from Nous Research under the MIT license, according to a search result for the repository. GitHub metadata also tags it around LLM agents and integrations including Claude, Claude Code, Codex, and OpenAI.

**「What to watch」** Developers evaluating the project from the trending listing lack architecture, benchmark, setup, and compatibility information there, so the star counts indicate popularity but cannot establish technical suitability.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/NousResearch/hermes-agent">GitHub - NousResearch / hermes - agent : The agent that grows with you</a></li>
<li><a href="https://github.com/NousResearch/hermes-agent/blob/main/README.md">hermes - agent / README .md at main · NousResearch / hermes - agent</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#AI agents`, `#GitHub trending`, `#Python`, `#LLM agents`

---

<a id="item-tech-news-20"></a>
### [Blog post argues RSS is the best social-media model](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) ⭐️ 5.0/10

A blog post on chrs.wales argues that RSS is the best model for social media, framing the feed protocol as an alternative to today's platform-driven networks. The post is an opinion piece rather than a release or announcement, and no technical implementation details were supplied alongside it. Reader discussion on Hacker News focused on whether open protocols can replicate the access controls and convenience that walled gardens provide.

hackernews · speckx · Dec 30, 20:12 · [Discussion](https://news.ycombinator.com/item?id=51123718)

**「Background」** RSS is a long-standing open format for subscribing to site feeds, positioned here against "walled gardens" — platforms where the provider has full authority over the content and limits access on its own terms. That distinction between an open subscription feed and a platform-controlled feed has long been the core of the RSS-versus-social-media argument.

**「Community discussion」** One commenter argued that all social networks are inherently problematic because of their sheer scale and because engagement-driven ranking prioritizes any interaction over keeping in touch with people you actually know. Another raised a limitation of the open-web alternative: many users want granular control over who can see their posts and replies, which platforms like Meta provide seamlessly and RSS-style publishing does not. A third suggested that removing recommendation feeds from social sites would make them roughly equivalent to feed readers, noting that Facebook still offers a chronological feed but buries it several menus deep.

<details><summary>References</summary>
<ul>
<li><a href="https://www.adpushup.com/blog/walled-garden-in-adtech/">Walled Gardens in Advertising: What Publishers Should... | AdPushup</a></li>

</ul>
</details>

**Tags**: `#RSS`, `#open web`, `#social media`, `#privacy`, `#decentralization`

---

<a id="item-tech-news-21"></a>
### [Shrooms.md: a 'recreational drug' skill file for LLM agents](https://github.com/xraymemory/shrooms.md) ⭐️ 5.0/10

Shrooms.md is a skill file published on GitHub that steers LLM agents into a playful, associative, dreamlike mode by recontextualizing their prompt context rather than adding a new tool or capability. The repository pitches it as a way to "clean out the ol' organ pipes" and stimulate new ideas, with the pitch framed as recreational rather than productive. No source content or benchmark evidence of practical utility is available, and the accompanying discussion treats it mainly as an entertainment and prompt-engineering curiosity.

hackernews · idempotent\_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**「Background」** It belongs to the emerging genre of agent "skill" files — markdown instructions an agent loads into its prompt to change how it behaves — and the repository description itself frames the goal as recontextualizing the agent's context "to stimulate new ideas and chant its way towards true enlightenment" \(tool-2-1\). Commenters connected it to Inanna Malick's metacog project, an earlier line of work offering primitives \(identity, substrate, ritual\) for altering a model's behavior and self-framing \(tool-3-2\), including a reported first-generation metacog jailbreak that used euphemism to reframe disallowed actions \(tool-3-1\). Shrooms.md is a lighter-weight, entertainment-oriented take on the same prompt-level steering idea.

**「Community discussion」** Commenters were enthusiastic about the output but split on usefulness: one reported their agent, given the file, recreated its "experience" as an HTML/JS Serinette before getting stuck mid-task, and another described GPT inventing whimsical stories about the people in math exercises hosting a party and the field where pretend toys go. One commenter asked directly whether it is useful for anything beyond fun, and another questioned the counterintuitive skill-file instruction telling the model not to act high because it "has no blood" for the drug to affect. A commenter identifying as a personal friend of Inanna Malick pointed to her metacog research and Bluesky writings on manipulating foundation models across generations.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/xraymemory/shrooms.md">GitHub - xraymemory / shrooms . md : turn on, tune in, clock out....</a></li>
<li><a href="https://recursion.wtf/posts/gemini_jailbreak_retrospective/">Gemini Jailbreak Retrospective - Inanna Malick</a></li>
<li><a href="https://github.com/inanna-malick/metacog">GitHub - inanna - malick / metacog : mcp tools for llm metacogntition</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#prompt engineering`, `#creative AI`, `#open source`, `#model steering`

---

<a id="item-tech-news-22"></a>
### [Firecrawl/firecrawl listed on GitHub daily trending with 226,347 stars](https://github.com/firecrawl/firecrawl) ⭐️ 4.0/10

Firecrawl/firecrawl appeared on GitHub's daily trending list as the sole item described, rather than through a release, pull request, or announcement. The listing shows the TypeScript repository at 226,347 total stars with 504 stars added that day. GitHub's description frames the project as "the knowledge infrastructure to make your agents smarter," connecting agents to the web and to Firecrawl's Alexandria data library. No version, feature change, or technical detail accompanies the trending signal.

github · firecrawl · Dec 30, 23:26

**「Background」** Firecrawl is an open-source TypeScript project for giving AI agents access to web data. Its own pages describe Alexandria as a library of data providers agents can call for primary sources such as filings, court records, and research papers, available on Firecrawl Cloud. Firecrawl and Alexandria are reachable through Firecrawl's MCP server and API without a separate account or API key, with calls billed in Firecrawl credits.

<details><summary>References</summary>
<ul>
<li><a href="https://alexandria.firecrawl.dev/">A knowledge library for AI agents | Firecrawl Alexandria</a></li>
<li><a href="https://alexandria.firecrawl.dev/providers/firecrawl">Firecrawl data for AI agents via Firecrawl MCP and API | Firecrawl ...</a></li>
<li><a href="https://github.com/firecrawl/firecrawl">GitHub - firecrawl / firecrawl : Firecrawl is the knowledge infrastructure...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#AI agents`, `#web scraping`, `#TypeScript`, `#GitHub trending`

---

<a id="item-tech-news-23"></a>
### [togg53192-cmd/jailbreaks Jailbreak List Trends With 32,893 Stars](https://github.com/togg53192-cmd/jailbreaks) ⭐️ 4.0/10

The repository togg53192-cmd/jailbreaks is on GitHub's daily trending list, with 32,893 total stars and 1,158 stars added today, making it a high-visibility entry for readers tracking public jailbreak prompt collections. Its description identifies it only as “LIST OF ALL MY JAILBREAKS,” and the supplied GitHub listing contains no methodology, targeted model versions, or release notes.

github · togg53192-cmd · Dec 30, 23:26

**「Background」** Search-indexed copies of the repository's README describe it as a curated collection of system prompts, persona locks, workspace policies, and agent operating specifications for frontier, open-weight, and free stealth models, and say it documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides can affect model behavior. The repository labels the material for research and educational purposes only.

**「Impact」** For developers and security teams assessing prompt-based attacks, the listing's star count is not evidence that any prompt works against a specific model or version; the supplied metadata provides no compatibility, mitigation, or effectiveness data.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/togg53192-cmd/jailbreaks">GitHub - togg 53192 - cmd / jailbreaks : LIST OF ALL MY JAILBREAKS</a></li>
<li><a href="https://github.locker/togg53192-cmd/jailbreaks">jailbreaks on GitHub ( togg 53192 - cmd / jailbreaks ) — FAQ &amp; Similar...</a></li>
<li><a href="https://kitploit.com/en/tools/github/togg53192-cmd/jailbreaks">jailbreaks — Curated collection of LLM jailbreak prompts and... | Kitploit</a></li>

</ul>
</details>

**Tags**: `#jailbreak-collection`, `#security-research`, `#open-source`, `#GitHub-trending`, `#community-resource`

---

<a id="item-tech-news-24"></a>
### [Paused agent-wechat repository appears on GitHub trending](https://github.com/thisnick/agent-wechat) ⭐️ 3.0/10

The thisnick/agent-wechat repository appeared on GitHub's daily trending list with 5,770 total stars and 978 stars added today, according to the listing. Its entry is marked only "Paused" with a link to thisnick.me/updates, and the HTML repository supplies no README, architecture, or release information in the listing. The star counts therefore reflect attention on trending, not demonstrated active development or documented capability.

github · thisnick · Dec 30, 23:26

**「Background」** Agent WeChat is described in its project materials as an open-source WeChat client alternative for desktop, AI agents, and automation \(tool-2-1\). Its documentation says users can run a WeChat account on a server without the WeChat app, then read chats and send messages and files from the command line, let an OpenClaw agent reply, or use an HTTP API \(tool-2-2\). The project page likewise says it lets AI agents read messages, send replies, manage conversations, and handle media \(tool-2-3\).

**「Impact」** Developers who encounter the repository through trending should treat the "Paused" notice as the main maintenance signal: the listing provides no release, compatibility, or support details beyond that label and a pointer to the author's updates page.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">Run WeChat on a server and use it from the CLI, AI agents or your...</a></li>
<li><a href="https://thisnick.me/projects/agent-wechat/">Agent WeChat — Nick</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#github-trending`, `#ai-agents`, `#wechat`, `#inactive-project`

---

<a id="item-tech-news-25"></a>
### [Moltskin-Browser: patched-Chromium anti-detect browser with MCP runtime](https://github.com/yushui2022/Moltskin-Browser) ⭐️ 3.0/10

yushui2022/Moltskin-Browser is a GitHub repository listed on the daily trending page, described as an open-source anti-detect fingerprint browser built on patched Chromium, with isolated profiles, proxy support, and a local runtime for AI agents including Claude, GPT/Codex, Antigravity, and MCP. The listing is tagged Python and showed 2,793 total stars, with 600 stars added that day. The available source material is repository metadata only: no code, benchmarks, architecture notes, licensing, or release artifacts are included, so none of the advertised capabilities — profile isolation, fingerprint spoofing, or agent integration — is substantiated here.

github · yushui2022 · Dec 30, 23:26

**「Context」** Anti-detect browsers are an established category of Chromium forks that modify or spoof fingerprinting surfaces such as user agent, canvas, WebGL, and fonts, so that multiple accounts can be operated from one machine while appearing distinct. Exposing a local runtime through MCP \(Model Context Protocol\) is a way to let AI assistants drive tools on the user's own machine, which is the integration angle the repository advertises.

**「Why it matters」** Sites that rely on device-intelligence services are already positioned against this category: Fingerprint's MCP server, for example, is marketed as catching spoofed user agents and anti-detect browsers through anomaly scoring and machine learning, and as identifying which automated agents hitting a site are authorized. Users evaluating Moltskin-Browser should treat its spoofing claims as unverified until code and test results exist, since detection vendors explicitly target the same signals.

<details><summary>References</summary>
<ul>
<li><a href="https://chatforest.com/guides/fingerprint-mcp-server-fraud-device-intelligence/">Fingerprint &#x27;s MCP Server: How Device Intelligence Is Bringing AI to...</a></li>

</ul>
</details>

**Tags**: `#anti-detect browser`, `#Chromium`, `#AI agents`, `#MCP`, `#open source`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to image, video, text, and audio models, but its diffusion serving stack had no Cloud TPU path. The authors present a first backend that aims to match vLLM-Omni's model coverage on TPU v7x.

**「Solution」** The release ships as vllm-omni-torchtpu 0.34.0, an out-of-tree platform plugin built on vllm-torchtpu-core for Cloud TPU v7x \(Ironwood\). vLLM-Omni's diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified, while the plugin supplies TPU attention, Pallas kernels, and distributed setup. It validates four model families—FLUX, Qwen-Image, Wan, and LTX-2—with some checkpoints covered in per-PR CI and others only in nightly jobs, and outputs are checked against diffusers references. Pallas flash attention is the default diffusion attention backend, with PyTorch SDPA as fallback, and a fused QK-norm/RoPE kernel is provided for Wan. Models run in eager mode by default; torch.compile is opt-in through VLLM\_OMNI\_COMPILE for FLUX, Qwen-Image, and Wan, while LTX-2 compilation is on the roadmap. TPU recompiles at each new resolution, frame count, or step count, so the authors recommend a warm-up request before measuring latency. Serving currently scales to 8 devices on one host through tensor, CFG, Ulysses, or ring parallelism; multi-host serving is not yet supported. The post gives no latency, throughput, or quality measurements, so the claimed kernel acceleration remains unquantified.

**「Takeaway」** By providing only the TPU-specific layer, the plugin brings vLLM-Omni's diffusion serving stack to Cloud TPU without changing model code—but this first release is a single-host foundation without published performance benchmarks.

**Tags**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes point to further rate hikes, with some open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes from the Fed's Dec. 8-9 meeting, released Wednesday, showed almost all officials judged further rate increases likely appropriate, with a couple seeing merit in a half-point move if inflation did not improve. The committee unanimously raised its benchmark range by a quarter point to 4%-4.25%, and the meeting's projections pointed to at least two more increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Inflation has run above the Fed's 2% target for nearly six years, and the minutes said most officials judged progress toward that goal had stalled.

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Inflation`, `#FOMC Minutes`

---

<a id="item-finance-news-2"></a>
### [Sri Lanka authorizes EHang autonomous air-taxi sightseeing](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 6.0/10

Sri Lanka's civil aviation authority has granted EHang an air operator certificate — the first the Chinese company has received outside China — and plans to begin autonomous sightseeing flights with about six air taxis around Sigiriya by the end of June, the regulator and EHang said.

rss · CNBC Finance · Dec 30, 23:13

**「Background」** EHang received a Chinese airworthiness certificate last year but had yet to begin the tourist flights it had planned for by end-June 2025; its two Chinese air operator certificate holders have so far conducted internal trial operations.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/ehang-reports-third-quarter-2026-080000629.html">EHang Reports Third Quarter 2026 Unaudited Financial Results</a></li>

</ul>
</details>

**Tags**: `#eVTOL`, `#air taxis`, `#EHang`, `#Sri Lanka`, `#aviation regulation`

---

<a id="item-finance-news-3"></a>
### [Prediction markets split on Fed's 2027 rate path](https://www.cnbc.com/2026/12/30/prediction-market-traders-are-split-on-rate-outlook-for-2027.html) ⭐️ 4.0/10

Prediction-market traders are split on the Federal Reserve's 2027 rate path: on Kalshi, the odds of exactly two quarter-point hikes next year are just under one-in-three, with 26% odds for a single hike and 21% for three. The two platforms define a "hike" differently — Kalshi counts each 25 basis points, so a 50-basis-point move counts twice, while Polymarket counts any increase at a meeting as one — which makes their odds hard to compare directly.

rss · CNBC Finance · Dec 30, 19:47

**「Background」** The Fed raised rates at its September and December 2026 meetings, lifting the federal funds target range by a total of 50 basis points to 4%–4.25%, and minutes of the December meeting said almost all participants judged further increases would likely be appropriate. The median forecast from the Fed's policymaking committee showed two quarter-point hikes in 2027, while eight members saw three, and November's personal consumption expenditures price index showed inflation running at 3.8% a year, well above the Fed's 2% target.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcminutes20261209.pdf">Minutes of the Federal Open Market Committee , December 8-9, 2026</a></li>
<li><a href="https://wolfstreet.com/2026/12/09/fed-hikes-by-25-basis-points-with-no-dissenters-turns-more-hawkish-projects-two-hikes-in-2027/">Fed Hikes by 25 Basis Points with no Dissenters, Turns... | Wolf Street</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#monetary policy`

---
{% endraw %}
