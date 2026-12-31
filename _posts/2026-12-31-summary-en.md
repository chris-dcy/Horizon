---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 23 items, 23 important content pieces were selected

---

**Technology News**
1. [nv-uefi-unlocker claims Rust UEFI pre-driver NVIDIA GPU unlocks](#item-tech-news-1) ⭐️ 8.0/10
2. [River AI announces River-1-Base, described as 2.66T open-weight model](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 discussed as 1.8T looped transformer with rewritten RL stack](#item-tech-news-3) ⭐️ 8.0/10
4. [Codex desktop sent local code despite analytics opt-out, OpenAI says bug](#item-tech-news-4) ⭐️ 8.0/10
5. [ByteDance's DeerFlow Agent Harness Trends on GitHub With 88,247 Stars](#item-tech-news-5) ⭐️ 7.0/10
6. [Report alleges Claude Desktop sent plaintext chat titles to Sift](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg's Performance Prompts for LLM-Assisted Optimization](#item-tech-news-7) ⭐️ 7.0/10
8. [Huntley's Blood Ouroboros chains 9,502 languages in quine relay](#item-tech-news-8) ⭐️ 7.0/10
9. [agent-sprite-forge: agent skills for 2D game art and browser games](#item-tech-news-9) ⭐️ 6.0/10
10. [MinerU document-parsing library trends on GitHub with 90.5k stars](#item-tech-news-10) ⭐️ 6.0/10
11. [OpenBMB MiniCPM-o omni-modal repo trends on GitHub](#item-tech-news-11) ⭐️ 6.0/10
12. ['Good Enough' Mac Local Inference Spurs Quantization Debate](#item-tech-news-12) ⭐️ 6.0/10
13. [Unofficial Chromium Build Arrives on F-Droid With Upstream Defaults](#item-tech-news-13) ⭐️ 6.0/10
14. [Shannon, an Open-Source AI Pentester for Web Apps and APIs, Trends on GitHub](#item-tech-news-14) ⭐️ 5.0/10
15. [Maigret, a 30K-site username OSINT tool, trends on GitHub](#item-tech-news-15) ⭐️ 5.0/10
16. [shinyobjectz/raea: AI-guided local rendering engine in TypeScript](#item-tech-news-16) ⭐️ 5.0/10
17. [Hatchet orchestration engine trends on GitHub with 8,740 stars](#item-tech-news-17) ⭐️ 5.0/10
18. [Niri 26.12 Released: Scrollable-Tiling Wayland Compositor Update](#item-tech-news-18) ⭐️ 5.0/10
19. [mattpocock/skills Trends on GitHub as Agent-Skill Collection](#item-tech-news-19) ⭐️ 4.0/10
20. [US Enacts First Law Banning Prediction Market War, Terrorism, Death Bets](#item-tech-news-20) ⭐️ 4.0/10
21. [Firecrawl trending on GitHub with 227,325 stars](#item-tech-news-21) ⭐️ 3.0/10
22. [HN discussion questions claim Opus 5.6 refuses Anthropic, Dario jokes](#item-tech-news-22) ⭐️ 3.0/10
23. [Hacker News New Year thread centers on a SymPy one-liner](#item-tech-news-23) ⭐️ 1.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker claims Rust UEFI pre-driver NVIDIA GPU unlocks](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

The GitHub project physicsdolphin/nv-uefi-unlocker is drawing attention for a Rust UEFI pre-driver tool that claims to unlock NVIDIA GPU features—SS, ReBAR, and GPC/TPC—before the OS driver loads. Its described chain runs a SEC2 scrubber, FWSEC/WPR2 stage, signed booter, and general-purpose arbitrary-PLM-attack falcgen payload, and the repository lists Windows, Linux, Hackintosh, and other EFI-bootable systems as targets. The repository says it is verified on most RTX 20/30/40 and GTX 16 Series cards, though no independent verification is included in the supplied material. It was trending on GitHub with 7,717 total stars and 1,777 stars added that day.

github · physicsdolphin · Dec 31, 23:26

**「Background」** A UEFI pre-driver tool is meant to alter GPU state during firmware boot, before the operating system's NVIDIA driver initializes the device. A secondary repository listing describes this project as booting from USB, needing no VBIOS flash, and reverting on power loss.

<details><summary>References</summary>
<ul>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU unlocker for Windows...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA GPUs`, `#UEFI`, `#GPU firmware`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [River AI announces River-1-Base, described as 2.66T open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has announced River-1-Base, described as a 2.66-trillion-parameter open-weight model, adding a claimed large-scale option for developers evaluating open models. The announcement drew substantial Hacker News discussion about its scale and access terms, including whether it would be the largest open-weight model available. The supplied item provides no benchmarks, license details, or independent validation, so the scale and openness claims remain unverified.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River's release page and Hugging Face model card describe River-1-Base as a 2.66-trillion-parameter Mixture-of-Experts model that activates 52.8 billion parameters per token, with a native 1M-token context and training on 15.42 trillion tokens. The model card labels it a pretrained base checkpoint rather than an instruction-tuned or chat model.

**「Community discussion」** Commenters questioned the model's positioning and access terms: one asked whether a 2.66T-parameter model would be the largest open-weight model available, while another speculated that River may be distilling Chinese models and undercutting them. Others discussed a proposal to provide free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, with one commenter saying they would consciously choose which conversations to share.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI model releases`, `#AI industry`

---

<a id="item-tech-news-3"></a>
### [Grok 5 discussed as 1.8T looped transformer with rewritten RL stack](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A Hacker News discussion describes a Grok 5 release, with commenters quoting a blog post that specifies a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens and a rewritten reinforcement-learning stack intended to increase experiment throughput. The cited material also frames safeguards as holding against serious harm while preserving user autonomy in domains including cybersecurity, machine learning, game development, biomedical research, and cyber defense. These details come from the discussion and truncated quotations rather than official documentation, and the linked page is a non-official URL.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** A December 25 report said Musk planned Grok 4.8 as a 1.8-trillion-parameter looped model, initially to be called Grok 4.9, after it outperformed a 1.7T unlooped model. The current discussion instead associates that parameter count and looped design with Grok 5.

**「Impact」** Availability was not universal at discussion time: one commenter reported that Grok 5 was still absent from their model list after upgrading to Ultra, so users should verify access in their own accounts rather than assuming the reported release is immediately selectable.

**「Community discussion」** Commenters welcomed the unusually specific disclosure, with one noting that 1.8T parameters and 100T tokens is detail rarely published, and another praising the rewritten RL stack as a direct fix for experiment-throughput bottlenecks. A separate argument held that respecting user autonomy is a competitive moat because switching between providers is easy.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#Grok / xAI`, `#model architecture`, `#reinforcement learning`, `#AI industry`

---

<a id="item-tech-news-4"></a>
### [Codex desktop sent local code despite analytics opt-out, OpenAI says bug](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI's Codex desktop app sent local code changes to OpenAI's servers even when users had disabled analytics, according to a report and an OpenAI response quoted in the discussion. The response said the company shipped the bug in June and that it sent changes after a turn; it also said the training opt-out is enforced server-side and was respected in this case. The report says the uploads could include Git diffs and untracked files such as .env.local, with no filename filtering or secret redaction.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** In AI coding tools such as Codex, analytics controls govern telemetry from the client, while a separate training opt-out governs whether submitted data can be used to train models. The report concerns whether the desktop client's behavior matched those settings.

**「Impact」** Because the reported uploads included untracked files outside .gitignore with no filename filtering or secret redaction, developers could have sent credentials stored in files like .env.local without committing them. Coverage of the incident says OpenAI has disabled the feature, and developers who kept secrets in such files during the roughly six-month affected period should treat them as potentially exposed and rotate them.

**「Community discussion」** Commenters highlighted the untracked-file exposure, with one calling the lack of filename filtering or secret redaction for files like .env.local “bad,” and another asking why comparable telemetry problems have appeared in desktop apps rather than command-line coding agents.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li><a href="https://asksurf.ai/pulse/en/openai-codex-telemetry-bug-git-diffs">OpenAI Codex fixes telemetry bug that sent local Git diffs ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding tools`, `#OpenAI Codex`, `#telemetry`

---

<a id="item-tech-news-5"></a>
### [ByteDance's DeerFlow Agent Harness Trends on GitHub With 88,247 Stars](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

ByteDance's open-source DeerFlow repository is trending on GitHub with 88,247 total stars and 403 stars gained today. DeerFlow is a Python long-horizon SuperAgent harness that researches, codes, and creates tasks, using sandboxes, memories, tools, skills, subagents, and a message gateway to handle work that can take minutes to hours. The supplied listing provides only a brief description and star counts, with no release, installation, version, or licensing details.

github · bytedance · Dec 31, 23:26

**「Background」** An agent harness is the orchestration layer around a language model that supplies execution environments, memory, tools, and other components so the model can pursue tasks beyond a single prompt. DeerFlow packages these capabilities—sandboxes, memories, tools, skills, subagents, and a message gateway—for tasks that may run for minutes to hours.

**Tags**: `#AI agents`, `#open source`, `#Python`, `#LLM orchestration`, `#automation`

---

<a id="item-tech-news-6"></a>
### [Report alleges Claude Desktop sent plaintext chat titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A GitHub evidence repository and accompanying post allege that Claude Desktop sent plaintext conversation titles, specific chat URLs, a Claude account ID, and a detailed Mac hardware fingerprint to third-party tracker Sift through s-cdn.anthropic.com, an Anthropic subdomain the author describes as cloaked. The allegation is based on the author’s local cache captures across hundreds of background requests and is secondhand in the supplied material, with no independent verification or Anthropic response included. The central claim is that private conversation topics—including a title about a personal health query—were exposed to a third party through a domain that appears to belong to Anthropic.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift, formerly Sift Science, is a third-party fraud and abuse detection vendor; a former Sift employee in the discussion describes its service as scoring risk for customers and triggering extra authentication checks when flags are raised. The report’s technical hook is that Sift-bound requests used s-cdn.anthropic.com, an Anthropic subdomain, and the accompanying evidence repository presents raw Claude Desktop cache captures under the title 'Raw Claude Desktop Cache Evidence: Sift Science \(s-cdn.anthropic.com\)'.

**「Impact」** If the cache evidence is accurate, users who entered sensitive subjects into Claude Desktop had conversation titles and chat URLs transmitted to a third-party fraud-detection vendor without an obvious third-party domain in the request path, a concrete exposure for people discussing health or other private topics. The supplied material documents no confirmed fix, opt-out, or scope limitation, so the allegation remains unresolved pending an Anthropic response or independent verification.

**「Community discussion」** Commenters sharply criticized the alleged collection, with one asking how anyone could defend it and another arguing that any telemetry should be assumed to collect everything and that obfuscation raises the cost of defeating it; some also questioned whether the Claude Code binary contains similar instrumentation. A former Sift employee offered context rather than a defense of Anthropic, explaining how Sift’s fraud scoring and additional-authentication workflow generally operates.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI security`, `#Anthropic Claude`, `#telemetry`, `#third-party trackers`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg's Performance Prompts for LLM-Assisted Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published “Performance Prompts,” a practical write-up on using performance-oriented prompts with LLM agents for analysis and optimization. The material is aimed at developers and performance engineers who want to direct AI assistants toward performance work. It is guidance and prompt advice, not a new profiler or a reported benchmark result.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Gregg frames “performance prompts” as a third era after performance math \(1960s–2000s\) and performance tools \(2000s–2020s\), and the blog follows talks in which he shared prompts for code analysis, benchmarking, system metrics, and CPU analysis. In that framing, AI prompts, skills, and agents analyze existing sources including flame graphs, eBPF, Ftrace, PMCs, and MSRs.

**「Community discussion」** Commenters welcomed the practical guidance but disagreed on how much prompting is needed: one reported that vague requests to profile decently fast native code produced lackluster results and that agents resist removing obsolete code, while another said agents now run CPU profiles unprompted and a short request often suffices. A third commenter warned that asking an agent to “find 10 areas that can be optimized” pushes it to invent plausible but invalid targets when fewer real opportunities exist, and others stressed that agents do better performance work when given reliable profiling and observability data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**Tags**: `#performance engineering`, `#LLMs`, `#profiling`, `#AI agents`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [Huntley's Blood Ouroboros chains 9,502 languages in quine relay](https://ghuntley.com/quine/) ⭐️ 7.0/10

Geoffrey Huntley reports an experiment that used an agentic loop, with byte-exact output checks, to generate self-reproducing programs—quines—in 9,502 programming languages. The write-up presents this as evidence that LLMs can write working code in languages with little or no living practitioner base, and argues that developer identity tied to a particular language or ecosystem no longer matters. Those broader claims are contested, and the source is an experiment report rather than independent verification of general programming ability.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「Context」** A quine is a program that prints its own source, and a quine relay chains such programs so each outputs the next one's source until the chain returns to its starting language. Huntley describes Blood Ouroboros as chaining 9,502 languages into a single 13.29 MiB Blood file, roughly 74x larger than Yusuke Endoh's earlier 128-language mame/quine-relay, and says it runs strictly via stdout-to-stdin inside offline Wasmer 7.6.0 WebAssembly sandboxes \(tool-3-1, tool-3-2, tool-3-3\).

**「Practical constraint」** The immediate constraint for developers is executability: the loop depends on a sandbox and a byte-exact pass/fail check, so a language without a runnable toolchain would not be testable this way. The result also establishes only that programs can reproduce their own source, not that generated code is correct for general application logic.

**「Debate and reports」** Commenters disputed the broader claims: hnlmorg argued that saying LLMs can program in every language is almost certainly false for poorly documented or fundamentally incompatible grammars, and mopierotti said language and ecosystem still shape developer identity and sensibilities. willquack reported finding their own toy language, lizb, in the set and said it was the first lizb code written by anyone else, while omoikane noted that Yusuke Endoh's earlier relay was probably not pursuing a maximum-language record.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame/quine-relay: An uroboros program with 100 ...</a></li>
<li><a href="https://esoteric.codes/blog/the-128-language-quine-relay">The 128-Language Quine Relay - esoteric.codes, an esolang blog</a></li>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self-reproducing loop</a></li>

</ul>
</details>

**Tags**: `#LLM code generation`, `#quines`, `#esoteric programming languages`, `#autonomous agents`, `#developer identity`

---

<a id="item-tech-news-9"></a>
### [agent-sprite-forge: agent skills for 2D game art and browser games](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 6.0/10

0x0funky/agent-sprite-forge, a Python repository of agent skills, is trending on GitHub with 15,908 total stars and 1,251 gained today. Its description says the skills turn a request into 2D game art—characters, moves, and maps—as well as whole games playable in the browser.

github · 0x0funky · Dec 31, 23:26

**「Background」** The project is distributed as agent skills, which its repository lists for Claude Code, Codex, Grok, and Antigravity \(tool-1-1\). Its \`codeart2d\` skill is documented as an explicit-only last resort after a configured API and local image tools \(tool-1-2\); that code-art path is described as producing pixel sprites from a PixelSpec, flat vector props, SVG UI and icons, rigged characters, and JavaScript-runtime effects without an image model \(tool-1-3\).

**「Impact」** The Skills listing reports five agent skills, including \`generate2dsprite\`, \`generate2dmap\`, and \`video2dsprite\`, and provides the install command \`npx skills add 0x0funky/agent-sprite-forge\` for adding them to an agent environment.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/codeart2d/SKILL.md">agent - sprite - forge / skills /codeart 2 d / SKILL .md at main...</a></li>
<li><a href="https://stackscape.org/en/skills/r/0x0funky/agent-sprite-forge/">agent - sprite - forge : skills inside and install commands... | Stackscape</a></li>
<li><a href="https://www.skills.sh/0x0funky/agent-sprite-forge">0x0funky/agent-sprite-forge — Agent skills</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#generative AI`, `#game development`, `#Python`, `#GitHub trending`

---

<a id="item-tech-news-10"></a>
### [MinerU document-parsing library trends on GitHub with 90.5k stars](https://github.com/opendatalab/MinerU) ⭐️ 6.0/10

MinerU is trending on GitHub's daily list with 90,546 total stars and 971 stars today. The open-source Python library converts complex PDFs and Office documents into LLM-ready Markdown or JSON for agentic workflows. The supplied listing contains no release, benchmark, or new technical details; it indicates community interest rather than a documented product change.

github · opendatalab · Dec 31, 23:26

**「Background」** MinerU's repository says it parses PDF and OFD files, Microsoft Office, WPS Office, OpenDocument, Apple iWork, LaTeX, EPUB, and web documents, and runs OCR on scans and document images. Its documentation also describes running the parser inside a Python process or submitting files to a separate service, with a changelog for compatibility changes and migration guidance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/opendatalab/MinerU">GitHub - opendatalab / MinerU : Transforms complex documents like...</a></li>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#document-parsing`, `#LLM-workflows`, `#python`, `#GitHub-trending`

---

<a id="item-tech-news-11"></a>
### [OpenBMB MiniCPM-o omni-modal repo trends on GitHub](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 6.0/10

The OpenBMB/MiniCPM-o repository appeared on GitHub's daily trending list, described only as a Python project for a multimodal model that can "see, listen, and speak while thinking and acting." The listing shows 28,026 total stars and 208 stars added that day. The trending entry carries no version number, benchmarks, release notes, or deployment details, so the specific model build and its measured capabilities are not established by the item itself.

github · OpenBMB · Dec 31, 23:26

**「Background」** MiniCPM-o is OpenBMB's omni-modal model line, and the project's GitHub page points to MiniCPM-o 5.5, whose weights and code the Hugging Face model card lists under the Apache License 2.0. The repository's news entry dated 2026-12-23 announces a MiniCPM-o 5.5 API, which OpenBMB describes as a native full-duplex omni-modal agent model able to listen, watch, and speak while thinking — a vendor characterization rather than an independently verified one. Earlier entries in the same lineage include MiniCPM-o 4.5, which the project also evaluated on streaming omni-modal interaction.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB / MiniCPM - o : See, listen, and speak while thinking...</a></li>
<li><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">openbmb / MiniCPM - o -5_5 · Hugging Face</a></li>
<li><a href="https://github.com/OpenBMB/MiniCPM">GitHub - OpenBMB/MiniCPM: MiniCPM5: SOTA on-device LLMs ... A new generation of &quot;small but mighty&quot; arrives! 1.3B model ... OpenBMB Models: Intelligence, Performance &amp; Price OpenBMB · Big Model for Everyone MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal ... openbmb/MiniCPM-o-5_5 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#open-source models`, `#LLM`, `#Python`, `#GitHub trending`

---

<a id="item-tech-news-12"></a>
### ['Good Enough' Mac Local Inference Spurs Quantization Debate](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 6.0/10

A blog post examining whether low-bit quantized local models are "good enough" for Mac inference has drawn Hacker News discussion over model choice, quantization, and long-context performance. Commenters question the reported Qwen3.6-35B-A3B at Q2 setup and the lack of task specificity, while one reports large-context coding prompts taking up to 30 seconds to begin responding on a Mac and another reports satisfactory headless use with Muse Glimmer 1.5 on an M5 Pro Mac mini.

hackernews · nwcs · Dec 31, 14:04 · [Discussion](https://news.ycombinator.com/item?id=51132881)

**「Background」** Qwen3.6-35B-A3B is an earlier open Qwen model, released before Qwen4-35B-A3B. Qwen released Qwen4-35B-A3B on Dec. 4, 2026, and says it matches Qwen3.8-Flash-Next at roughly one-third the model size while quantized versions can run on a single GPU.

**「Impact」** For developers weighing a Mac as an interactive coding backend, the reported long-context prefill delay is the concrete risk to test: short prompts can generate acceptably, but large code contexts may make interaction impractical regardless of the token-generation rate.

**「Community Discussion」** Critics argue that Qwen3.6-35B-A3B has been surpassed by Qwen4-35B-A3B and that Q2 quantization is below the quality most users would accept, while another commenter asks for specificity about which tasks a local model is actually expected to handle. On performance, zmmmmm reports up to 30 seconds of prompt preprocessing for large coding contexts on a Mac, whereas jckahn reports roughly 70 tokens per second with Muse Glimmer 1.5 at up to 1M context on an M5 Pro Mac mini running as a headless server.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://www.amd.com/en/blogs/2026/run-qwen4-35b-a3b-on-amd-ryzen-ai-max-agentic-and-pcs-radeon-gpus.html">Run Qwen4 35B A3B on AMD Ryzen™ AI Max Agentic PCs and Radeon ...</a></li>
<li><a href="https://qwen.ai/blog?id=qwen3.6-35b-a3b">Qwen3.6-35B-A3B: Agentic Coding Power, Now Open to All</a></li>

</ul>
</details>

**Tags**: `#local LLM inference`, `#quantization`, `#Apple Silicon`, `#LLM hardware`, `#model evaluation`

---

<a id="item-tech-news-13"></a>
### [Unofficial Chromium Build Arrives on F-Droid With Upstream Defaults](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

An unofficial F-Droid package of upstream Chromium is now published as org.chromium.chrome.fdroid, built with only the minimum changes needed for F-Droid to compile it. The project author says the build is not a privacy fork and that its NonFreeNet anti-feature is intentional, recommending Titanium for users who want more privacy-focused defaults.

hackernews · \_ZeD\_ · Dec 31, 07:49 · [Discussion](https://news.ycombinator.com/item?id=51129807)

**「Background」** Packaging Chromium for F-Droid has been difficult, and commenters note that earlier Chromium-based browsers on the repository, including Bromite, were often abandoned because maintaining them took substantial effort.

**「Impact」** F-Droid's listing says the package, like Chromium itself, connects to Google services by default for component updates, the autofill server, and Google as the default search engine; users who want another search provider must change it in Settings.

**「Community Discussion」** The uploader recommends Titanium—a Vanadium-based build with what they describe as better defaults and extension support—while another commenter points to Graphite or Kromite as more secure and private, and a third notes the package is unofficial and hopes its minimal patch set avoids the maintenance burden that led earlier F-Droid Chromium forks to be abandoned. A separate commenter reports that F-Droid's anti-features note flags connections to translate.googleapis.com at startup and content-autofill.googleapis.com on forms even when both toggles are off.

<details><summary>References</summary>
<ul>
<li><a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">Chromium | F - Droid - Free and Open Source Android App Repository</a></li>

</ul>
</details>

**Tags**: `#chromium`, `#f-droid`, `#android`, `#open-source`, `#browsers`

---

<a id="item-tech-news-14"></a>
### [Shannon, an Open-Source AI Pentester for Web Apps and APIs, Trends on GitHub](https://github.com/KeygraphHQ/shannon) ⭐️ 5.0/10

KeygraphHQ/shannon, a TypeScript project, appeared on GitHub's daily trending list with 178 stars added that day and 55,984 total stars. Its one-line description bills it as an AI pentester for web applications and APIs that analyzes source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before production. The trending entry carries no README, architecture notes, benchmarks, or independent validation, so the exploit-execution claim and the meaning of the star count cannot be assessed from the listing alone. No community discussion was available for this item.

github · KeygraphHQ · Dec 31, 23:26

**「What Shannon is」** Shannon is presented as an autonomous AI pentester from Keygraph that pairs source-code analysis with live exploitation against a running application and its APIs, rather than relying on source inspection alone. Keygraph's repository page references Community, Pro, and Enterprise editions, and the company positions the open-source tool alongside a commercial platform for continuous agentic pentesting. The vendor's own page says Shannon is intended to compare source-code findings with how the application and its APIs behave in practice, including staging builds and internal apps and APIs that rarely get a dedicated pentest.

**「What it means for teams evaluating it」** Third-party write-ups frame Shannon as an on-demand white-box pentester whose selling point over traditional scanners is that it reports a finding only when it can demonstrate exploitability, which points teams toward running it against a live instance of the app at each release rather than as a static-only scan. Those accounts also claim it is built on Anthropic's Claude Agent SDK in TypeScript; these are external descriptions, not details supplied by the trending listing, so prospective users should verify prerequisites and requirements in the repository itself.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web...</a></li>
<li><a href="https://github.com/KeygraphHQ">Keygraph · GitHub</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>
<li><a href="https://medium.com/ai-software-engineer/i-tried-shannon-ai-and-discovered-noobs-can-now-do-penetration-testing-0c257536c9ca">I Tried Shannon AI : And Discovered Noobs Can Now Do... | Medium</a></li>
<li><a href="https://serenitiesai.com/articles/shannon-ai-hacker-autonomous-pentester">Shannon AI : Autonomous Pentester That Found 7 Zero-Days</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#penetration testing`, `#application security`, `#TypeScript`, `#open source`

---

<a id="item-tech-news-15"></a>
### [Maigret, a 30K-site username OSINT tool, trends on GitHub](https://github.com/soxoj/maigret) ⭐️ 5.0/10

The open-source Python OSINT tool soxoj/maigret is on GitHub's daily trending list, with 42,897 total stars and 134 stars added today. It builds a dossier on a person from a username by checking roughly 30K websites. The trending listing is a repository-level signal and does not itself describe a new release or feature.

github · soxoj · Dec 31, 23:26

**「Background」** Maigret is a Python tool that checks a username across many websites and compiles matching profiles. Its documentation also describes a built-in web UI with a results graph, downloadable reports, and a published Docker image for one-click hosted deployment \(tool-2-1\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/soxoj/maigret">GitHub - soxoj / maigret : Collect a dossier on a person by...</a></li>

</ul>
</details>

**Tags**: `#OSINT`, `#Python`, `#open source`, `#security tooling`, `#GitHub trending`

---

<a id="item-tech-news-16"></a>
### [shinyobjectz/raea: AI-guided local rendering engine in TypeScript](https://github.com/shinyobjectz/raea) ⭐️ 5.0/10

The GitHub repository shinyobjectz/raea, described as "Render Anything Engine," is trending with 9,518 stars and 430 stars added today. Its description says it generates videos, motion graphics, 3D scenes, and games from AI instructions in TypeScript using Solid and Three.js, rendered on the user's own GPU across macOS, Linux, and Windows. No README, benchmarks, architectural details, or release information are included in the item, so the described capabilities and maturity cannot be independently assessed.

github · shinyobjectz · Dec 31, 23:26

**「Background」** A search snippet for the repository describes the engine and its command as "raea," with an AI agent performing edits in response to user instructions, and lists sections for installation, a website, a guide, benchmarks, and releases. The item itself provides only trending-page metadata and a short description.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/shinyobjectz/raea">GitHub - shinyobjectz / raea : Render Anything Engine : tell your AI...</a></li>

</ul>
</details>

**Tags**: `#TypeScript`, `#AI code generation`, `#graphics rendering`, `#Three.js`, `#open source`

---

<a id="item-tech-news-17"></a>
### [Hatchet orchestration engine trends on GitHub with 8,740 stars](https://github.com/hatchet-dev/hatchet) ⭐️ 5.0/10

hatchet-dev/hatchet, a Go-based orchestration engine for background tasks, AI agents, and durable workflows, was listed on GitHub's daily trending repositories with 8,740 total stars and 22 stars added that day. The listing provided repository metadata rather than announcing a release or new technical capability.

github · hatchet-dev · Dec 31, 23:26

**「Background」** Hatchet describes itself as a platform for orchestrating background tasks, AI agents, and durable workflows at scale, with features including webhook triggers and durable execution for recovering long-running workflows from failures. The project is published under the MIT license.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/hatchet-dev/hatchet">GitHub - hatchet - dev / hatchet : 🪓 An orchestration engine for...</a></li>
<li><a href="https://hatchet.run/">Hatchet | The orchestration layer for modern apps</a></li>

</ul>
</details>

**Tags**: `#workflow orchestration`, `#background tasks`, `#AI agents`, `#Go`, `#open source`

---

<a id="item-tech-news-18"></a>
### [Niri 26.12 Released: Scrollable-Tiling Wayland Compositor Update](https://lwn.net/Articles/1117144/) ⭐️ 5.0/10

Niri 26.12, the scrollable-tiling Wayland compositor, has been released, according to an LWN item dated December 31, 2026. The supplied announcement contains no detailed changelog, but commenters single out one addition: shortcuts that fire on key release, which let a bare Super key press open a program launcher instead of requiring the key to be remapped. The feedback positions this as an incremental release for existing users rather than a major rework, with several commenters saying the defaults need little customization.

hackernews · ndr · Dec 31, 14:58 · [Discussion](https://news.ycombinator.com/item?id=51133629)

**「Background」** Niri arranges windows in columns along an infinite strip going to the right, so opening a new window never resizes existing ones, and 26.12 is its final release of 2026. Unlike fixed-grid tiling managers, the column model gives each workspace a linear layout that users scroll through horizontally.

**「Community reaction」** Commenters who have used niri for a year or more report needing few customizations and being reluctant to return to other desktops, with one describing a migration from i3 through Hyprland to niri; these are individual opinions, not a consensus. One long-time user also cautioned that the compositor still has quirks, and another noted that key-release shortcuts resolved a setup annoyance with the Super key.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/niri-wm/niri/releases/tag/v26.12">Release v 26 . 12 · niri -wm/ niri · GitHub</a></li>
<li><a href="https://www.phoronix.com/news/Niri-26.12-Released">Niri 26 . 12 Scrollable-Tiling Wayland Compositor Ships Latest Features</a></li>

</ul>
</details>

**Tags**: `#Linux desktop`, `#Wayland compositor`, `#tiling window manager`, `#open source`, `#software release`

---

<a id="item-tech-news-19"></a>
### [mattpocock/skills Trends on GitHub as Agent-Skill Collection](https://github.com/mattpocock/skills) ⭐️ 4.0/10

mattpocock/skills appeared in GitHub's daily trending listing as a Shell repository, described only as “Skills for Real Engineers. Straight from my .agents directory.” The listing reports 363,568 total stars and 1,482 stars added that day, without saying what the skills contain, how they work, or which agents they target. Because those figures are unverified and the technical detail is minimal, the item indicates attention rather than a demonstrated capability.

github · mattpocock · Dec 31, 23:26

**「Background」** mattpocock/skills distributes reusable instructions—described as skills—for AI agents, with an install command of \`npx skills @latest add mattpocock/skills\` and selectable targets including Cursor, OpenCode, Devin, Windsurf, Amp, and Pi. A third-party repository index dates its creation to 2026-02-03 and its last push to 2026-12-07, while advising users to review the README and permissions before use.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock / skills : Skills for Real Engineers . Straight from...</a></li>
<li><a href="https://www.yassir.studio/en/skills/repositories/mattpocock/skills">Skills for Real Engineers . Straight from my . agents directory.</a></li>
<li><a href="https://git-homed.org/repo/mattpocock__skills">mattpocock / skills — GitHub Repository , Stars &amp; | Git Homed</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#agent skills`, `#GitHub trending`, `#developer tooling`, `#open source`

---

<a id="item-tech-news-20"></a>
### [US Enacts First Law Banning Prediction Market War, Terrorism, Death Bets](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) ⭐️ 4.0/10

The US has enacted its first law barring prediction-market platforms from offering contracts tied to war, terrorism, or death. The measure targets platforms such as Kalshi that list event contracts, though the supplied account gives no implementation date or penalty details. Debate has focused on whether the statute adds much beyond the CFTC's existing restrictions.

hackernews · cainxinth · Dec 31, 14:48 · [Discussion](https://news.ycombinator.com/item?id=51133483)

**「Background」** CFTC Regulation 17 CFR § 40.11 already prohibited contracts on "terrorism, assassination, war, gaming, or an activity that is unlawful under any State or Federal law," as a commenter noted. A Hacker News comment said the new statute removes the CFTC's discretion under that rule and extends the prohibition to US military operations outside war and to individual deaths. The CFTC also adopted a new Regulation 40.11 on December 4, 2026, effective 60 days after Federal Register publication, while the Senate passed a bipartisan bill covering terrorism, assassination, war, and military operations in November 2026.

**「Impact」** Prediction-market platforms including Kalshi and Polymarket face a federal prohibition on listing contracts tied to terrorism, assassination, war, military operations, or death, so users cannot trade those specific event contracts. The ban reaches derivatives trading venues as well as prediction markets, and the reports provide no detail on how existing positions are handled.

**「Community discussion」** Commenters questioned how much the law changes: one noted that 17 CFR § 40.11 already prohibited contracts on "terrorism, assassination, war, gaming, or an activity that is unlawful," while another said the statute may mainly make prosecution easier. Others asked whether the line would reach adjacent markets such as oil prices, missile-replacement contracts, or leadership changes, and one suggested also barring bets that a participant could influence.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51133483">US enacts first law banning prediction market contracts tied to war ...</a></li>
<li><a href="https://law-kc.com/articles/betting-on-terrorism-new-cftc-reg-40-11-event-contracts-contrary-to-the-public-interest">Betting on Terrorism : New CFTC Reg. 40 . 11 – Event Contracts ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/21/prediction-market-regulation-kalshi-cftc.html">Prediction market regulation : Kalshi charges, CFTC moves</a></li>
<li><a href="https://www.cnbc.com/2026/11/21/prediction-market-regulation-kalshi-cftc.html">Prediction market regulation: Kalshi charges, CFTC moves - CNBC</a></li>
<li><a href="https://www.militarytimes.com/news/2026/12/21/us-house-adopts-ban-on-prediction-markets-for-war-and-terrorism/">US House adopts ban on prediction markets for war and terrorism</a></li>
<li><a href="https://www.thenationalnews.com/future/technology/2026/12/21/prediction-market-ban-death-war-trump/">US Congress bans prediction platforms from allowing bets on ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#fintech policy`, `#Kalshi`, `#CFTC`

---

<a id="item-tech-news-21"></a>
### [Firecrawl trending on GitHub with 227,325 stars](https://github.com/firecrawl/firecrawl) ⭐️ 3.0/10

Firecrawl's repository \(firecrawl/firecrawl\) appeared on GitHub's daily trending list, showing 227,325 total stars and 1,192 stars added that day. The listing carries only the project's own description of itself as "knowledge infrastructure to make your agents smarter," connecting agents to the web and to Alexandria, described as "our library of everything else." The project is written in TypeScript, but the trending snapshot includes no release notes, version number, changelog, or other concrete technical change.

github · firecrawl · Dec 31, 23:26

**「Background」** Firecrawl markets itself as open-source knowledge infrastructure that connects AI agents to the web alongside Alexandria, a companion library pitched as giving agents access to 400+ data providers and specialized indexes through a single API, MCP server, or CLI \(tool-2-1, tool-2-3\). Its documentation also advertises sign-in from ChatGPT or Claude without an API key, so an agent connects once and can then search for the specific tools a question needs \(tool-2-1\).

<details><summary>References</summary>
<ul>
<li><a href="https://alexandria.firecrawl.dev/">A knowledge library for AI agents | Firecrawl Alexandria</a></li>
<li><a href="https://www.firecrawl.dev/alexandria">Alexandria - a knowledge library for AI agents | Firecrawl</a></li>

</ul>
</details>

**Tags**: `#open source`, `#web scraping`, `#AI agents`, `#TypeScript`, `#GitHub trending`

---

<a id="item-tech-news-22"></a>
### [HN discussion questions claim Opus 5.6 refuses Anthropic, Dario jokes](https://twitter.com/thdxr/status/2138493207973376212) ⭐️ 3.0/10

A Hacker News thread is discussing an anecdotal claim that Anthropic's Claude Opus 5.6 refuses to make jokes about Anthropic or CEO Dario Amodei. Commenters report mixed and largely non-reproducible results: one said a direct request produced two jokes and that 50 repeated runs yielded no refusals, though each included a meta joke, while another said they could not reproduce any refusal to joke about or roast Anthropic or Dario and asked others to share prompts. The thread does not provide a reproducible prompt or an official Anthropic policy, and the behavior remains unverified in the supplied discussion.

hackernews · babelfish · Dec 31, 21:12 · [Discussion](https://news.ycombinator.com/item?id=51138850)

**「Background」** Anthropic released Claude Opus 5.6 on December 21, 2026, according to a review of the model's refusal behavior. The discussion concerns whether the model applies a speaker-specific refusal to jokes about its maker or CEO.

**「Community discussion」** Most commenters treated the refusal claim skeptically: one reported no refusals across 50 runs, and another could not reproduce refusals to joke about or roast Anthropic or Dario and asked for a prompt that does. Others used the thread to criticize Anthropic's policy direction or say they preferred a different model for daily use, but those remarks are opinions rather than evidence about the claimed refusal behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://note.com/nica_jrdev/n/neecb7b8407e4?hl=en">What does Claude Opus 5.6 refuse? | Results from testing 40 ...</a></li>

</ul>
</details>

**Tags**: `#AI model behavior`, `#refusal policies`, `#Anthropic`, `#anecdotal claims`, `#community discussion`

---

<a id="item-tech-news-23"></a>
### [Hacker News New Year thread centers on a SymPy one-liner](https://news.ycombinator.com/item?id=51130763) ⭐️ 1.0/10

A Hacker News "Happy New Year" post published December 31, 2026 by user pranshuchittora contains no news or technical argument; its entire source body is a two-line Python snippet that imports \`nextprime\` from SymPy and prints \`nextprime\(2017\)\`. The accompanying comments are personal holiday reflections on health, sobriety, careers and work rather than discussion of the code. Nothing was announced, released or measured in the thread.

hackernews · pranshuchittora · Dec 31, 10:11

**「Background」** SymPy is a Python library for symbolic mathematics, and its \`nextprime\` function returns the smallest prime greater than a given number, so the snippet computes the first prime after 2017 rather than demonstrating anything about the library. Posting a one-liner greeting in place of prose is a recurring Hacker News convention for end-of-year threads.

**「Community discussion」** Commenters largely shared personal year-end reflections rather than engaging with the snippet: one reported recovering from opiate addiction and diabetes while being out of work for nearly two years and hoping the SRE market holds up, another described a second consecutive 10% yearly pay increase after what they called a professionally devastating 2024, and a commenter in New Zealand noted the new year had started there and joked about offering no promises for the rest of 2027. These are individual anecdotes, not evidence of broader trends.

**Tags**: `#off-topic`, `#community`, `#Hacker News`, `#holiday-thread`, `#trivial`

---
{% endraw %}
