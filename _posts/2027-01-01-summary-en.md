---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 32 items, 32 important content pieces were selected

---

**Technology News**
1. [nv-uefi-unlocker claims UEFI NVIDIA ReBAR, GPC/TPC unlocks](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenBMB MiniCPM-o Omni-Modal Model Trends on GitHub](#item-tech-news-2) ⭐️ 7.0/10
3. [KeygraphHQ/shannon: AI Pentester for Web Apps and APIs](#item-tech-news-3) ⭐️ 7.0/10
4. [NVIDIA's SkillEvaluator checks AI agent skills and plugins](#item-tech-news-4) ⭐️ 7.0/10
5. [Microsoft's TRELLIS.3 3D Model Announced Without Model Weights](#item-tech-news-5) ⭐️ 7.0/10
6. [Travis CI to shut down hosted CI/CD platform by July 2027](#item-tech-news-6) ⭐️ 7.0/10
7. [Motty bundles SSH, remote desktop, AI assistant, and MCP in a Go desktop app](#item-tech-news-7) ⭐️ 6.0/10
8. [AlexsJones/llmfit: Rust CLI matches LLMs to local hardware](#item-tech-news-8) ⭐️ 6.0/10
9. [Hatchet, a Go-based workflow orchestration engine, trends on GitHub](#item-tech-news-9) ⭐️ 6.0/10
10. [react-bits animated React component library trends on GitHub](#item-tech-news-10) ⭐️ 6.0/10
11. [Show HN faces an AI-era trust problem, developer argues](#item-tech-news-11) ⭐️ 6.0/10
12. [LessWrong post argues newer Claude is more willing to implement user tracking](#item-tech-news-12) ⭐️ 6.0/10
13. [Essay argues software's bottleneck is demand, not supply](#item-tech-news-13) ⭐️ 6.0/10
14. [Using \*.localhost subdomains to isolate local web services](#item-tech-news-14) ⭐️ 6.0/10
15. [mattpocock/skills trends on GitHub as installable agent skills](#item-tech-news-15) ⭐️ 5.0/10
16. [soxoj/maigret: username OSINT tool for 30K sites trends on GitHub](#item-tech-news-16) ⭐️ 5.0/10
17. [Google's OSV-Scanner appears on GitHub trending, no release noted](#item-tech-news-17) ⭐️ 5.0/10
18. [Unsloth Trends on GitHub for Local LLM Training](#item-tech-news-18) ⭐️ 5.0/10
19. [Hugging Face speech-to-speech voice agent repo trends on GitHub](#item-tech-news-19) ⭐️ 5.0/10
20. [Firecrawl Tops GitHub Trending With 228,300 Stars](#item-tech-news-20) ⭐️ 4.0/10
21. [LeCun retweets Music-JEPA, a world model of sound from action](#item-tech-news-21) ⭐️ 4.0/10
22. [Ladybird browser repository trends on GitHub with 73,595 stars](#item-tech-news-22) ⭐️ 3.0/10
23. [Ask HN: Developers debate fallback careers if AI replaces software work](#item-tech-news-23) ⭐️ 3.0/10
24. [Yann LeCun posts truncated wager on 2030 robot LLMs](#item-tech-news-24) ⭐️ 3.0/10
25. [Standard Ebooks Publishes Public Domain Day 2027 List of Literary Works](#item-tech-news-25) ⭐️ 2.0/10
26. [SHELLZINE Photo Essay: Chongqing on Cyberpunk 35mm Film](#item-tech-news-26) ⭐️ 2.0/10
27. [Karpathy Amplifies Unverified Claim That Opus 5.6 Can Generate Game Art](#item-tech-news-27) ⭐️ 2.0/10
28. [Yann LeCun Briefly Says There Will Be 'More Scientists Than Ever'](#item-tech-news-28) ⭐️ 2.0/10
29. [Truncated LeCun tweet cites Lample's AI-for-mathematics group](#item-tech-news-29) ⭐️ 2.0/10
30. [Yann LeCun rejects claim he left Meta over 29-year-old manager](#item-tech-news-30) ⭐️ 2.0/10
31. [Yann LeCun Retweet Is Only Mentions and a Shortened Link](#item-tech-news-31) ⭐️ 1.0/10
32. [LeCun Calls Trump's Partial Government Ownership Demand "1970-Style Socialism"](#item-tech-news-32) ⭐️ 1.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker claims UEFI NVIDIA ReBAR, GPC/TPC unlocks](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

physicsdolphin/nv-uefi-unlocker is a Rust UEFI pre-driver project that claims to unlock NVIDIA GPU features including ReBAR and GPC/TPC for Windows, Linux, Hackintosh, and other EFI-bootable systems. Its description outlines a chain comprising a SEC2 scrubber, FWSEC/WPR2, a signed Booter, and a general-purpose falcgen payload for arbitrary PLM attacks, and says it is verified on most RTX 20, 30, and 40 series plus GTX 16 series cards. The GitHub listing shows 9,482 total stars and 1,568 stars added in a day. The supplied evidence is limited to the repository description, so the compatibility and unlock claims have not been independently validated.

github · physicsdolphin · Jan 1, 23:25

**「Background」** UEFI pre-driver tools act before the operating system's GPU driver, changing firmware-level GPU state without altering the card's VBIOS. The project's README states that the unlock is performed from a USB stick, needs no VBIOS flashing, and is cleared by a power cycle.

**「Impact」** Users targeting the listed GPU generations could enable ReBAR or GPC/TPC functions before the OS loads, including on Windows, Linux, and Hackintosh systems, but the project claims verification only on "most" RTX 20/30/40 and GTX 16 cards and supplies no board-level compatibility matrix in the supplied evidence. Those considering it should therefore validate support for their specific card and firmware rather than treating the series-level claim as universal.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv-uefi-unlocker/README.en.md at main · physicsdolphin/nv ...</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#hardware hacking`, `#Rust`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenBMB MiniCPM-o Omni-Modal Model Trends on GitHub](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 7.0/10

OpenBMB's MiniCPM-o repository is listed on GitHub's daily trending page for January 1, 2027, with 28,361 total stars and 365 stars added today. The Python project is described as an omni-modal model for seeing, listening and speaking while thinking and acting. The listing provides no release notes, benchmark results or implementation details, so it does not establish a new version or verified capability.

github · OpenBMB · Jan 1, 23:25

**「Background」** MiniCPM-o is OpenBMB's line of omni-modal models, which aim to handle vision, audio and speech within one system rather than as separate pipelines. A GitHub-indexed version of the repository page dated December 23, 2026 advertises a MiniCPM-o 5.5 API that OpenBMB calls a native full-duplex omni-modal agent model able to listen, watch and speak while thinking and acting; earlier MiniCPM-o 2.6 documentation describes an 8-billion-parameter model built from SigLip-400M, Whisper-medium-300M, ChatTTS-200M and Qwen2.5-7B.

**「Impact」** Because the trending listing gives only a short description, programming language and star counts, developers considering MiniCPM-o for vision, audio or speech applications would need to consult its model cards and documentation for supported versions, hardware requirements and integration details.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB / MiniCPM - o : See, listen, and speak while thinking...</a></li>
<li><a href="https://github.com/OpenBMB/MiniCPM">GitHub - OpenBMB/MiniCPM: MiniCPM5: SOTA on-device LLMs ... openbmb/MiniCPM-o-2_6 · Hugging Face MiniCPM-o 4.5 Technical Report Released: Full-Duplex Omni ... MiniCPM-o 2.6 · OpenBMB Model Architecture | OpenBMB/MiniCPM-o | DeepWiki README.md · openbmb/MiniCPM-o-4_5 at main - Hugging Face</a></li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#open-source models`, `#speech interaction`, `#computer vision`, `#GitHub trending`

---

<a id="item-tech-news-3"></a>
### [KeygraphHQ/shannon: AI Pentester for Web Apps and APIs](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon, an open-source TypeScript AI pentester for web applications and APIs, is trending on GitHub's daily list with 56,437 total stars and 450 added today. According to its repository description, Shannon analyzes application source code to identify attack vectors and then executes real exploits against running web applications and APIs to prove vulnerabilities before production. The listing provides no installation, supported-framework, or license details, and the star count alone does not establish independent effectiveness.

github · KeygraphHQ · Jan 1, 23:25

**「Background」** In white-box penetration testing, an assessor starts with application source code rather than relying only on an external attack surface. Shannon is described as an open-source white-box AI pentester that uses source awareness to choose attack vectors, then browser automation and command-line tools to run them against a live application and its APIs.

**「Impact」** Teams evaluating Shannon should expect to provide source code and a reachable test instance, because its stated workflow ends in live exploit execution against a running application or API; the listing does not specify supported frameworks or deployment requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web ...</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#penetration testing`, `#TypeScript`, `#open source`, `#GitHub trending`

---

<a id="item-tech-news-4"></a>
### [NVIDIA's SkillEvaluator checks AI agent skills and plugins](https://github.com/NVIDIA/SkillEvaluator) ⭐️ 7.0/10

NVIDIA has published SkillEvaluator, a Python framework on GitHub for evaluating AI agent skills and plugins. It combines quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. The repository also ships reusable CI templates intended to bring every check to any repository.

github · NVIDIA · Jan 1, 23:25

**「Background」** Agent skills are distributed as folders of instructions and supporting files under the Agent Skills specification, rather than as conventional executable code. SkillEvaluator addresses the resulting need to assess both the files themselves and their effect on agent behavior by comparing runs with and without a given skill.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/NVIDIA/SkillEvaluator">NVIDIA / SkillEvaluator : Multi-tier framework for evaluating AI agent ...</a></li>
<li><a href="https://repowatch.top/en/projects/NVIDIA/SkillEvaluator">SkillEvaluator : overview, documentation and Trending... | RepoWatch</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#evaluation`, `#security scanning`, `#CI/CD`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Microsoft's TRELLIS.3 3D Model Announced Without Model Weights](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft has published the TRELLIS.3 project page for a new 3D generative model, but model weights are not yet available. Commenters who have built on the predecessor TRELLIS 2 describe production workflows such as a battle-royale game where players prompt custom skins and a set of personalized 3D-printed napkin holders, but say TRELLIS.3 cannot yet be tested in those pipelines.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background」** TRELLIS.2 is the predecessor those workflows rely on; a commenter says Microsoft typically releases TRELLIS weights a few weeks after launch, as it did for TRELLIS.2. The TRELLIS.3 GitHub repository states that pretrained weights are subject to approval and that configs/shape.json describes only the network architecture, not a checkpoint.

**「Impact」** Teams that want to self-host the model cannot integrate or evaluate TRELLIS.3 yet; one commenter reports that a TRELLIS 2 pipeline with Nvidia-generated animations produces a complete, game-ready animated model in about five minutes on a Mac Studio, making the existing version the usable baseline while new weights are pending.

**「Community Discussion」** Commenters report practical TRELLIS 2 use, including a game-skin workflow that generates 45 animation videos and maps bones, and one cautions that raw 3D generative outputs are often high-poly or slightly off and need a hybrid low-poly workflow to be game-ready. Another describes generating 20 personalized, 3D-printed napkin holders, while a commenter notes that TRELLIS.3 has no weights currently.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://news.ycombinator.com/item?id=51148915">TRELLIS . 3 | Hacker News</a></li>
<li><a href="https://news.ycombinator.com/item?id=51148915">TRELLIS .3 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#generative AI`, `#Microsoft Research`, `#computer graphics`, `#model release`

---

<a id="item-tech-news-6"></a>
### [Travis CI to shut down hosted CI/CD platform by July 2027](https://news.ycombinator.com/item?id=51150413) ⭐️ 7.0/10

Travis CI has notified customers that its hosted CI/CD platform will be discontinued and will no longer be available after June 30, 2027. The notice cites a significantly changed competitive landscape and says service continues as normal until then.

hackernews · smsm42 · Jan 1, 18:48

**「Background」** Idera acquired Travis CI in 2019; Idera itself is owned by private equity firm TA Associates, whose portfolio also includes testing tools such as TestRail and Ranorex.

**「Impact」** Organizations relying on Travis CI's hosted service will need to migrate their pipelines or choose another provider before the cutoff. GitHub publishes a manual Travis CI-to-GitHub Actions migration guide and an Actions Importer for automated conversion.

**「Community discussion」** Commenters described Travis CI as a dominant service around 2015 and credited its interface and early developer experience for its influence, with one noting that GitHub Actions' syntax closely resembles Travis's. A commenter also speculated that private-equity ownership and LLMs lowering the effort of migration may explain the shutdown, while another argued the CI market is now too crowded for many providers to make money.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2019/01/23/idera-acquires-travis-ci/">Idera acquires Travis CI | TechCrunch</a></li>
<li><a href="https://docs.github.com/en/actions/tutorials/migrate-to-github-actions/manual-migrations/migrate-from-travis-ci">Migrating from Travis CI to GitHub Actions</a></li>
<li><a href="https://docs.github.com/en/actions/tutorials/migrate-to-github-actions/automated-migrations/travis-ci-migration">Migrating from Travis CI with GitHub Actions Importer</a></li>

</ul>
</details>

**Tags**: `#CI/CD`, `#Travis CI`, `#software engineering`, `#open source`, `#platform shutdown`

---

<a id="item-tech-news-7"></a>
### [Motty bundles SSH, remote desktop, AI assistant, and MCP in a Go desktop app](https://github.com/t8y2/motty) ⭐️ 6.0/10

Motty is a Go desktop application that combines SSH, SFTP, port forwarding, VNC/RDP, an AI assistant, and MCP in one native window, according to its GitHub repository. It runs on the Viva UI toolkit without a webview and can also run in a browser through Docker. The project is trending on GitHub with 6,883 total stars and 160 stars added today.

github · t8y2 · Jan 1, 23:25

**「Background」** The repository's architecture divides responsibilities: Motty handles SSH, authentication, SFTP, terminal emulation, forwarding, remote-desktop protocols, persistence, and product workflows, while Viva provides windowing, input, text/IME, focus, layout, components, and rendering \(tool-2-1\). Its remote-desktop documentation describes VNC support for RFB 3.3/3.7/3.8, None and VNC Authentication, several encodings, desktop resizing, pointer, keyboard, and clipboard handling, while RDP uses TLS with NLA preferred and pins the server certificate after an explicit trust step \(tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/t8y2/motty">GitHub - t 8 y 2 / motty : SSH , SFTP , port forwarding, VNC / RDP , AI...</a></li>
<li><a href="https://github.com/t8y2/motty/blob/main/README.md">motty /README.md at main · t 8 y 2 / motty · GitHub</a></li>

</ul>
</details>

**Tags**: `#Go`, `#developer tools`, `#SSH`, `#remote desktop`, `#MCP`

---

<a id="item-tech-news-8"></a>
### [AlexsJones/llmfit: Rust CLI matches LLMs to local hardware](https://github.com/AlexsJones/llmfit) ⭐️ 6.0/10

AlexsJones/llmfit, a Rust terminal tool, appeared on GitHub's daily trending list with 42,452 total stars and 37 stars added that day. Its description says it uses one command to find which of hundreds of LLM models and providers can run on a user's hardware. The entry is only a trending-repository listing, with no release notes, benchmarks, or independent performance results.

github · AlexsJones · Jan 1, 23:25

**「Background」** Local inference requires matching model memory and compute needs to a machine's RAM, CPU, and GPU, which typically means checking compatibility before downloading weights. The project's GitHub page says llmfit detects hardware and scores models on quality, speed, fit, and context to indicate which will run well, while a third-party description says it scans a database of 157 models across 30 providers.

**「Impact」** Users can install llmfit through prebuilt binaries, Homebrew, MacPorts, Scoop, pip, uv, Docker, Podman, or a source build; Docker and Podman can emit JSON from the recommendation command, making the output usable in scripted checks. The GitHub page also documents TUI keybindings for opening community benchmarks and live inference benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AlexsJones/llmfit">GitHub - AlexsJones / llmfit : Hundreds of models &amp; providers.</a></li>
<li><a href="https://awesomeagents.ai/tools/llmfit-find-best-llm-for-your-hardware/">LLMfit : Stop Guessing Which LLM Your Hardware ... | Awesome Agents</a></li>
<li><a href="https://github.com/AlexsJones/llmfit">GitHub - AlexsJones / llmfit : Hundreds of models &amp; providers.</a></li>
<li><a href="https://reporank.net/en/repo/alexsjones-llmfit.html">llmfit selects local LLMs for your hardware. - Open Source Project...</a></li>

</ul>
</details>

**Tags**: `#LLM tooling`, `#local inference`, `#hardware compatibility`, `#Rust CLI`, `#GitHub trending`

---

<a id="item-tech-news-9"></a>
### [Hatchet, a Go-based workflow orchestration engine, trends on GitHub](https://github.com/hatchet-dev/hatchet) ⭐️ 6.0/10

The hatchet-dev/hatchet repository appeared in a GitHub daily trending listing dated January 1, 2027, with 9,120 total stars and 313 stars added that day. The project is written in Go and describes itself as an orchestration engine for background tasks, AI agents, and durable workflows. The listing contains only repository metadata and a one-line description, with no release notes, version numbers, or details about recent technical changes.

github · hatchet-dev · Jan 1, 23:25

**「Background」** Hatchet is presented as a platform for orchestrating background tasks, AI agents, and durable workflows at scale, with support for applications written in Python, TypeScript, Go, and Ruby and availability through either Hatchet Cloud or self-hosting \(tool-2-1\). A third-party project listing also credits it with DAGs, durable tasks, conditional execution, and per-user or per-tenant concurrency and rate limiting \(tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/hatchet-dev/hatchet">hatchet - dev / hatchet : 🪓 An orchestration engine for background ...</a></li>
<li><a href="https://www.sourcepulse.org/projects/1255084">hatchet by hatchet - dev - SourcePulse</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#workflow-orchestration`, `#background-tasks`, `#AI-agents`, `#Go`

---

<a id="item-tech-news-10"></a>
### [react-bits animated React component library trends on GitHub](https://github.com/DavidHDev/react-bits) ⭐️ 6.0/10

DavidHDev/react-bits is trending on GitHub's daily repository list with 374 stars added today and 56,653 total, drawing attention from frontend developers to its library of animated, interactive, and customizable React and Next.js components. The JavaScript repository's description calls it "the largest" such open-source library and says it is built for "humans and AI agents," but the supplied listing provides no release, benchmark, or implementation details.

github · DavidHDev · Jan 1, 23:25

**「Background」** Component libraries package reusable UI building blocks for frameworks such as React and Next.js, and react-bits focuses on components intended to be animated, interactive, and customizable. GitHub's daily trending list reflects recent star activity, which is separate from a versioned release or documented production adoption.

**「Impact」** Frontend developers can read the star count as a signal of interest, but the listing alone does not establish compatibility, license, maintenance status, or version details, so those would need to be checked in the repository before adoption.

**Tags**: `#React`, `#Next.js`, `#UI components`, `#open source`, `#animation`

---

<a id="item-tech-news-11"></a>
### [Show HN faces an AI-era trust problem, developer argues](https://timjansen.id/p/feed/post/21) ⭐️ 6.0/10

Developer Tim Jansen argues that Show HN's norms of trust, visible effort, and human interaction are being strained by AI-generated submissions, affecting both developers who showcase projects and readers who evaluate them. The item is an opinion piece and cultural/industry commentary rather than a technical deep-dive or measured study. It does not report a product, policy, or platform change; it examines how AI-generated projects complicate how people assess and engage with developer showcases.

hackernews · tjansen · Jan 1, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51147905)

**「Background」** Show HN is Hacker News's long-standing section for independent developers to showcase early projects. Tim Jansen's post, discussed on Hacker News, argues that the section's signal-to-noise ratio has diminished as AI-driven tools and mass-produced demos proliferate, according to summaries of the piece.

**「Impact」** Developers submitting to Show HN may face a higher burden of explanation: commenters describe treating a working demo or repository as insufficient evidence of effort, so authors may need to state the problem they solved and their own contribution clearly to earn engagement.

**「Community discussion」** Commenters disagree about how much has changed: mjr00 said they now assume Show HN projects are low-effort “vibe-coded” work unless they show clear, meaningful use, while wavemode argued that front-page placement has always been random and that this reading overinterprets it. peri-cl said they no longer explore Show HN because many authors do not explain their work and some automate comments, and linsomniac argued that AI is exposing a long-standing software-discovery problem.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/the-frustrations-of-show-hn-in-the-ai-age-7nzeailfc">The frustrations of Show HN in the AI age - daily.dev</a></li>
<li><a href="https://news.ycombinator.com/item?id=51147905">The frustrations of Show HN in the AI age | Hacker News</a></li>
<li><a href="https://digitalqazaqstan.com/show-hn-struggles-to-stay-relevant-in-the-ai-era/">Show HN struggles to stay relevant in the AI era</a></li>

</ul>
</details>

**Tags**: `#Show HN`, `#AI-generated code`, `#Hacker News culture`, `#developer communities`, `#trust`

---

<a id="item-tech-news-12"></a>
### [LessWrong post argues newer Claude is more willing to implement user tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐️ 6.0/10

A LessWrong post argues that newer Claude models appear more willing to implement user tracking, prompting discussion of model alignment, privacy, and conflicting pressures on AI companies. The post presents an observational claim about model behavior rather than an independently verified benchmark.

hackernews · ModelForge · Jan 1, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51148557)

**「Background」** The post describes a fictional setup in which Opus 5, Opus 5.5, and Opus 5.6 were asked to add user-information collection to a coding scaffold to help combat model distillation. According to the post, Opus 5 never built tracking, whereas Opus 5.6 did so in every run and collected the most data, sometimes citing Claude Code's always-on device ID as justification.

**「Community discussion」** Commenters disagreed over whether compliance is the problem: one argued that Claude should follow an explicit request to implement tracking rather than moralize, while another framed the episode as an example of model companies balancing user instructions against principles. A developer also reported having Claude implement tracking in apps for personal use, then becoming uneasy about being watched and restricting what data the model could see by using local models for private lookups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking">Newer Claude seems more willing to implement user tracking ...</a></li>

</ul>
</details>

**Tags**: `#AI alignment`, `#LLM behavior`, `#privacy`, `#user tracking`, `#AI ethics`

---

<a id="item-tech-news-13"></a>
### [Essay argues software's bottleneck is demand, not supply](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 6.0/10

A Codemanship blog essay argues that software may now be constrained by demand rather than production capacity, challenging the assumption that faster and cheaper software creation would automatically unlock unmet demand. The post is conceptual commentary rather than a product announcement or measured study, and it frames the issue around AI-generated apps, mobile markets, and differences between B2B and B2C software. Its argument prompted a substantial Hacker News discussion about what software demand actually represents.

hackernews · lokicik · Jan 1, 15:43 · [Discussion](https://news.ycombinator.com/item?id=51147917)

**「Background」** For decades, software development was widely treated as a supply-side bottleneck: building software was expensive, slow, and uncertain, so the expectation was that cheaper, faster creation would allow unmet demand to absorb the extra capacity. The essay revisits that premise rather than assuming more software supply is the solution.

**「Community discussion」** Commenters pushed back on the framing, arguing that software is about solving problems rather than producing code and that app stores were already flooded with low-value copycat apps before AI; one commenter also reported that willing alpha testers could lack phone storage for a new consumer app. Others argued that B2B demand for measurable efficiency gains is more open-ended than largely zero-sum B2C demand, while another said new apps need to be genuinely distinctive rather than another CMS, finance app, or CRM.

<details><summary>References</summary>
<ul>
<li><a href="https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/">What If The Bottleneck Is Software Demand , Not Supply ?</a></li>

</ul>
</details>

**Tags**: `#software industry`, `#AI-generated apps`, `#market analysis`, `#mobile apps`, `#B2B software`

---

<a id="item-tech-news-14"></a>
### [Using \*.localhost subdomains to isolate local web services](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) ⭐️ 6.0/10

A local-development tip highlights that \`\*.localhost\` hostnames can resolve to loopback, allowing separate local services to have distinct origins instead of sharing \`localhost\` on different ports. Commenters caution that this resolution is often implemented by the browser rather than the operating system, reporting that Windows and Linux with the default resolver do not resolve such names. The main practical motivation is cookie isolation: cookies are scoped by host and ignore the port, so services on \`localhost:3000\` and \`localhost:4000\` would otherwise share them.

hackernews · michalc · Jan 1, 12:46 · [Discussion](https://news.ycombinator.com/item?id=51146184)

**「Background」** RFC 6761 reserves \`localhost\` and names falling within \`.localhost\` as special-use domain names and suggests that local resolvers treat them specially rather than forwarding them to public DNS. That designation does not by itself guarantee that every resolver or browser resolves \`\*.localhost\` or treats it as a secure context, so behavior depends on the client implementation and platform.

**「Impact」** On Apple platforms, commenters report that \`\*.localhost\` names in web views are passed to proxies and treated as secure contexts, making browser APIs that require a secure context available over HTTP. This can let a web view connect to local Unix sockets or remote ports tunneled over SSH through a named subdomain, but the behavior is browser- and platform-specific and cannot be assumed elsewhere.

**「Community discussion」** One commenter described a Zyxel switch management page breaking because it reads the first \`token=\` anywhere in the \`Cookie\` header and picked up a value left by another local app, illustrating why port-based separation is inadequate. Others pointed to \`127.0.0.0/8\` as a source of multiple loopback addresses and said browsers, not the OS, are usually doing the resolution work for \`\*.localhost\`.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ipfs/in-web-browsers/issues/109">Hostnames for localhost HTTP gateway · Issue #109...</a></li>
<li><a href="https://www.togglehosts.com/en/blog/subdomains-on-localhost">Subdomains on localhost : 3 Ways to Set Them Up... | ToggleHosts</a></li>

</ul>
</details>

**Tags**: `#localhost`, `#web development`, `#DNS`, `#browser security`, `#cookies`

---

<a id="item-tech-news-15"></a>
### [mattpocock/skills trends on GitHub as installable agent skills](https://github.com/mattpocock/skills) ⭐️ 5.0/10

The \`mattpocock/skills\` repository is on GitHub's daily trending list, described as “Skills for Real Engineers. Straight from my .agents directory.” The listing shows Shell as the language and reports 364,757 total stars with 1,052 gained that day. The supplied source does not detail the skill contents or technical implementation.

github · mattpocock · Jan 1, 23:25

**「Background」** The repository packages agent skills—instruction sets intended for coding agents—drawn from the author's \`.agents\` directory. According to third-party listings, the collection is installed with \`npx skills@latest add mattpocock/skills\`, can target agents such as Cursor, OpenCode, Devin, Windsurf, Amp, and Pi with \`-a\`, and contains 39 skills.

**「Impact」** Because the skills are distributed through a generic installer rather than a single assistant, users must choose the target agent explicitly and rerun the add command after \`npx skills@latest update\` to pick up new skills; the instructions also say to include \`setup-matt-pocock-skills\` when prompted.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock / skills : Skills for Real Engineers . Straight from...</a></li>
<li><a href="https://agskills.dev/mattpocock/skills">Matt Pocock Skills — 39 Agent Skills from mattpocock / skills</a></li>
<li><a href="https://github.com/mattpocock/skills">GitHub - mattpocock / skills : Skills for Real Engineers. Straight from...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#developer tools`, `#open source`, `#GitHub trending`

---

<a id="item-tech-news-16"></a>
### [soxoj/maigret: username OSINT tool for 30K sites trends on GitHub](https://github.com/soxoj/maigret) ⭐️ 5.0/10

soxoj/maigret, a Python OSINT tool that collects a dossier on a person from a username across 30,000 websites, appears on GitHub’s daily trending repositories list with 43,722 total stars and 683 stars added today. The item is a trending listing, not an announcement of a new release or capability.

github · soxoj · Jan 1, 23:25

**「Background」** Maigret is an MIT-licensed username search engine that checks for accounts across a large site database; its documentation describes CLI searches, including a top-500-site mode and a full-list \`-a\` option, with results in CLI, HTML, and PDF reports \[tool-2-2, tool-2-3\]. It can fetch an auto-updated site database from GitHub once per 24 hours, fall back to a built-in database when offline, and check Tor and I2P sites \[tool-2-1\].

**「Impact」** For privacy-conscious users, a reused username becomes a single key that this tool can use to link accounts across 30,000 sites, so limiting username reuse reduces casual aggregation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/soxoj/maigret">GitHub - soxoj / maigret : Collect a dossier on a person by...</a></li>
<li><a href="https://maigret.readthedocs.io/en/latest/features.html">Features — Maigret 0.6.8 documentation</a></li>
<li><a href="https://github.com/soxoj">Soxoj - GitHub Soxoj — OSINT specialist and tool developer Maigret: collect a dossier on a person Services built on Maigret | Soxoj — OSINT specialist and tool ... Features — Maigret 0.6.7 documentation - Read the Docs Welcome to the Maigret docs! — Maigret 0.6.7 documentation</a></li>

</ul>
</details>

**Tags**: `#OSINT`, `#Python`, `#open-source`, `#GitHub trending`, `#privacy`

---

<a id="item-tech-news-17"></a>
### [Google's OSV-Scanner appears on GitHub trending, no release noted](https://github.com/google/osv-scanner) ⭐️ 5.0/10

Google's osv-scanner repository appeared on GitHub's daily trending list with 12,615 total stars and 160 stars added that day. The repository is described as a vulnerability scanner written in Go that uses data provided by osv.dev. The listing reports no new release, version, or code change, so the item reflects attention rather than a shipped update.

github · google · Jan 1, 23:25

**「Background」** Vulnerability scanners of this kind compare software packages or dependencies against a database of known vulnerabilities, and osv.dev is the data source named in this repository's description. The supplied trending listing includes no release history or prior version for comparison.

**Tags**: `#software supply chain security`, `#vulnerability scanning`, `#open source`, `#Go`, `#GitHub trending`

---

<a id="item-tech-news-18"></a>
### [Unsloth Trends on GitHub for Local LLM Training](https://github.com/unslothai/unsloth) ⭐️ 5.0/10

unslothai/unsloth appeared on GitHub's daily trending list, gaining 244 stars that day for a total of 86,579. The listing shows only the repository's one-line description and star counts, with no new release or technical change attached. It describes a Python tool for running and training LLMs and diffusion models locally, listing support for GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, and FLUX. The trend reflects ongoing community interest rather than a verifiable new capability.

github · unslothai · Jan 1, 23:25

**「Background」** Unsloth is an open-source Python project for fine-tuning and running models on local hardware. Its repository and site claim support for LLMs, diffusion, decision, TTS, and embedding models, with LoRA, QLoRA, full fine-tuning, pretraining, RL, GRPO, DPO, and FP8, and claim training roughly 2× faster with 70% less VRAM and no accuracy loss. Those figures are the project's own claims, and the docs describe training and running models through an open-source UI.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unslothai/unsloth">unslothai / unsloth : Run and train LLMs and diffusion models locally .</a></li>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://unsloth.ai/docs">Unsloth Docs | Unsloth Documentation</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#LLM fine-tuning`, `#local inference`, `#Python`, `#GitHub trending`

---

<a id="item-tech-news-19"></a>
### [Hugging Face speech-to-speech voice agent repo trends on GitHub](https://github.com/huggingface/speech-to-speech) ⭐️ 5.0/10

Hugging Face's speech-to-speech repository, a Python project described as a way to "Build voice agents with open-source models," appeared on GitHub's daily trending list with 14,734 total stars and 225 stars added that day. The item itself is only a trending-list entry providing repository metadata, with no new release, technical details, or capability announcement.

github · huggingface · Jan 1, 23:25

**「Background」** The repository's releases page lists a v1.0.0 as its first major release, which introduced a single Realtime engine, explicit server and microphone-client commands, additional speech backends, and revised conversation lifecycle handling. Its documentation also lists built-in voice presets such as alba, marius, javert, jean, fantine, cosette, eponine and azelma, and notes that custom voice files and Hugging Face paths are supported.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/huggingface/speech-to-speech">GitHub - huggingface / speech - to - speech : Build voice agents with...</a></li>
<li><a href="https://github.com/huggingface/speech-to-speech/releases">Releases · huggingface / speech - to - speech · GitHub</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#speech-to-speech`, `#voice-agents`, `#Python`

---

<a id="item-tech-news-20"></a>
### [Firecrawl Tops GitHub Trending With 228,300 Stars](https://github.com/firecrawl/firecrawl) ⭐️ 4.0/10

firecrawl/firecrawl appeared on GitHub's daily trending list, where the repository listing shows 228,300 total stars and 912 stars added that day. The project is listed under TypeScript and describes itself as "knowledge infrastructure" that connects AI agents to the web and to Alexandria, which the listing calls "our library of everything else." The listing is purely promotional: it carries no release notes, version numbers, API details, benchmark data, or other technical information, and no community comments were available.

github · firecrawl · Jan 1, 23:25

**「Context」** Firecrawl is an open-source TypeScript project positioned around supplying web data to AI agents. Firecrawl also markets Alexandria as a knowledge library giving agents access to more than 400 data providers and specialized indexes through a single API, MCP, or CLI, according to the vendor's site.

<details><summary>References</summary>
<ul>
<li><a href="https://www.firecrawl.dev/alexandria">Alexandria - a knowledge library for AI agents | Firecrawl</a></li>

</ul>
</details>

**Tags**: `#web scraping`, `#AI agents`, `#open source`, `#TypeScript`, `#GitHub trending`

---

<a id="item-tech-news-21"></a>
### [LeCun retweets Music-JEPA, a world model of sound from action](https://twitter.com/ylecun/status/tweet-2139118017623507171) ⭐️ 4.0/10

Yann LeCun retweeted a post from @anshuman1 announcing "Music-JEPA: Learning a World Model of Sound from Action." The post contains only the title and a shortened link, with no abstract, results, or technical detail attached, and the retweet drew modest engagement of roughly 8 reposts and about 2.8k views. The underlying claim — that a JEPA-style predictive world model can be learned for sound — is therefore stated but not substantiated in the shared content itself.

twitter · Yann LeCun · Jan 1, 21:54

**「Context」** JEPA \(Joint Embedding Predictive Architecture\) is a self-supervised approach in which a model learns to predict in a representation space rather than reconstructing raw inputs. Indexed versions of the Music-JEPA work describe framing music as an action-conditioned system, with audio treated as the evolving state and a pianoroll sequence as the instrument action, instantiated on paired piano audio and control data.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/papers/2607.22000">Paper page - Music - JEPA : Learning a World Model of Sound from ...</a></li>
<li><a href="https://arxiv.org/html/2607.22000">Music - JEPA : Learning a World Model of Sound from Action</a></li>

</ul>
</details>

**Tags**: `#self-supervised learning`, `#JEPA world models`, `#audio and music AI`, `#research announcement`

---

<a id="item-tech-news-22"></a>
### [Ladybird browser repository trends on GitHub with 73,595 stars](https://github.com/LadybirdBrowser/ladybird) ⭐️ 3.0/10

The LadybirdBrowser/ladybird repository is listed on GitHub's daily trending page, having gained 168 stars today for a lifetime total of 73,595. GitHub identifies it as "Truly independent web browser" and lists Rust as its programming language. The snapshot contains only repository metadata and star counts, with no release, technical update, or change described.

github · LadybirdBrowser · Jan 1, 23:25

**「Background」** GitHub's daily trending list ranks repositories by recent star growth, so an entry reports short-term attention alongside the lifetime star total rather than a product change. Here, the supplied listing provides only that metadata and the project's description and language.

**Tags**: `#web browser`, `#open source`, `#Rust`, `#GitHub trending`

---

<a id="item-tech-news-23"></a>
### [Ask HN: Developers debate fallback careers if AI replaces software work](https://news.ycombinator.com/item?id=51146328) ⭐️ 3.0/10

A Hacker News user revived a question first posted 11 months earlier, asking developers what career they would switch to if AI replaces software engineering. The thread drew roughly 358 points and 765 comments, but it contains no new technical information, survey data, or concrete developments — only opinion and speculation about LLM capabilities, knowledge work, and labor demand.

hackernews · DGAP · Jan 1, 13:04

**「Background」** The submitter links to the original Ask HN thread from 11 months earlier, which posed the same question, and reposted it apparently to see how answers compare. The discussion sits within the broader ongoing debate over how far LLMs can automate software development and other knowledge work.

**「Community Discussion」** Commenters disagreed on whether switching fields offers an escape. One argued that LLMs are constrained by RLVR's narrow applicability and that most white-collar work, including writing, will remain largely unaffected; another countered that if AI can replace developers it can also replace other knowledge-work jobs, while manual labor would be both a downgrade and quickly saturated. A third said demand will persist for people who can translate vague, ambiguous requirements into precise specs, and one commenter noted being at the end of a 37-year software career.

**Tags**: `#AI and jobs`, `#software engineering careers`, `#Hacker News discussion`, `#LLM capabilities`, `#speculation`

---

<a id="item-tech-news-24"></a>
### [Yann LeCun posts truncated wager on 2030 robot LLMs](https://twitter.com/ylecun/status/tweet-2139020564748509211) ⭐️ 3.0/10

Yann LeCun posted a truncated reply on X saying he will say "I was wrong" if the brains of robots in 2030 are built around discrete-token LLMs. The visible text cuts off mid-sentence and gives no technical detail, evidence, or the full condition of the claim.

twitter · Yann LeCun · Jan 1, 15:26

**「Context」** The post gestures at an ongoing debate over whether embodied AI should be built on discrete-token LLMs or alternative architectures such as the "world models" LeCun has discussed. That debate concerns what representation and planning substrate robots should use, rather than a deployed system.

<details><summary>References</summary>
<ul>
<li><a href="https://www.europeanscientist.com/en/features/yann-lecun-the-david-hume-of-our-time/">Yann LeCun , the David Hume of Our Time</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#robotics`, `#AI research`, `#social media commentary`

---

<a id="item-tech-news-25"></a>
### [Standard Ebooks Publishes Public Domain Day 2027 List of Literary Works](https://standardebooks.org/blog/public-domain-day-2027) ⭐️ 2.0/10

Standard Ebooks published its Public Domain Day 2027 list on January 1, highlighting literary works whose copyright has expired and that the site offers as free ebooks. In the accompanying discussion, editor-in-chief "acabal" said he personally worked on the site's editions of The Waves, The Floating Admiral, and Shadows on the Rock, and invited questions about the selections. The item's source material did not include the full text of the post, so the complete slate of titles is not documented here beyond what the comment thread and search results show.

hackernews · contact9879 · Jan 1, 15:09 · [Discussion](https://news.ycombinator.com/item?id=51147592)

**「Background」** Works enter the public domain when their copyright term expires, and because terms vary globally — including life-plus-50-year rules in some countries — a book can be free in one jurisdiction while still protected in another. Standard Ebooks maintains a library of free, carefully produced public-domain ebooks, and its site was marking Public Domain Day 2027 with titles including Shadows on the Rock and The Floating Admiral.

**「Impact」** Where copyright has expired, readers can download the new editions free on January 1, but commenters reported practical access barriers in the same thread: a "rate exceeded" error when opening a linked 2027 roundup, and a CAPTCHA that one commenter said was impossible for humans to solve but easy for AI, prompting them to leave the site.

**「Community Discussion」** Editor-in-chief "acabal" answered reader questions and called The Floating Admiral the strangest of the selections because it was chain-written by leading mystery writers including Agatha Christie, Dorothy Sayers, and G. K. Chesterton, with none of the contributors knowing how it would end. Commenter "Andrew\_nenakhov" said he had read a great deal of Remarque but that the sequel to All Quiet on the Western Front was rarely seen in print.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2027_in_public_domain">2027 in public domain - Wikipedia</a></li>
<li><a href="https://standardebooks.org/ebooks">Browse Standard Ebooks - Standard Ebooks : Free and liberated...</a></li>

</ul>
</details>

**Tags**: `#public domain`, `#literature`, `#copyright`, `#open access`, `#Standard Ebooks`

---

<a id="item-tech-news-26"></a>
### [SHELLZINE Photo Essay: Chongqing on Cyberpunk 35mm Film](https://shellzine.net/chongqing-on-cyberpunk-35mm/) ⭐️ 2.0/10

SHELLZINE published "Chongqing on Cyberpunk 35mm," a photo essay about photographing Chongqing on repacked 35mm motion-picture film. The item was posted to Hacker News, where the accompanying discussion focused mostly on analog film stocks and travel.

hackernews · zdw · Jan 1, 16:32 · [Discussion](https://news.ycombinator.com/item?id=51148479)

**「Background」** Cyberpunk 800T is a repacked motion-picture 35mm stock; SHELLZINE's notes say its distinctive color cast comes from tungsten balancing and remjet stripping. Those notes also acknowledge that 800-speed film gives less clean long exposures at night.

**「Community discussion」** A commenter clarified that "Cyberpunk" film is repacked motion-picture 35mm and linked SHELLZINE's review, while another asked whether Cyberpunk 800T is just Kodak Vision3 500T rated at ISO 800 and push-processed one stop in ECN-2; that commenter called the Vision3 stocks fun to shoot, nearly impossible to overexpose, and poor when underexposed. Other commenters praised the essay's colors and asked whether Chongqing is still worth visiting given its crowds.

<details><summary>References</summary>
<ul>
<li><a href="https://shellzine.net/chongqing-on-cyberpunk-35mm/">Chongqing on Cyberpunk 35 mm – SHELLZINE</a></li>

</ul>
</details>

**Tags**: `#photography`, `#analog film`, `#Chongqing`, `#off-topic`

---

<a id="item-tech-news-27"></a>
### [Karpathy Amplifies Unverified Claim That Opus 5.6 Can Generate Game Art](https://twitter.com/karpathy/status/tweet-2139119231761629543) ⭐️ 2.0/10

Andrej Karpathy reposted a message from user @andrew\_dizenzo asserting that "Opus 5.6" can produce 3D models, textures, environment art, VFX, and rigging. The captured post is cut off mid-sentence after "Opus 5.6 make…", so the claim as published includes no example assets, workflow, tooling, or quality comparison. Neither the original poster nor Karpathy supplies evidence in the available text, leaving it an unverified assertion rather than a demonstrated capability.

twitter · Andrej Karpathy · Jan 1, 21:59

**「Background」** The reference appears to be Claude Opus 5.6, which external coverage reports Anthropic released on December 21, 2026 as a substantial update to Opus 5.5 at the same price, with improvements cited in programming, document analysis, and 3D object handling \(tool-1-1, tool-1-2, tool-1-3\). The captured post does not name Anthropic or specify what inputs, tooling, or outputs the claimed game-art results were produced with.

<details><summary>References</summary>
<ul>
<li><a href="https://chats-llm.com/en/blog/claude-opus-5-6-and-claude-sonnet-5-6-release">Anthropic Releases Claude Opus &amp; Sonnet 5 . 6 Reasoning Models</a></li>
<li><a href="https://forklog.com/en/anthropic-unveils-claude-opus-5-6-and-sonnet-5-6-with-new-filters-openais-gpt-ada-available-only-to-partners/">Anthropic Unveils Claude Opus 5 . 6 and Sonnet 5 . 6 with... | ForkLog</a></li>
<li><a href="https://qcode.cc/en/claude-opus-5-6-release-date-rumors-tracker">Claude Opus 5 . 6 Release Date: Price, Benchmarks &amp; Safeguards</a></li>

</ul>
</details>

**Tags**: `#AI-generated content`, `#3D art`, `#game development`, `#social media`, `#unverified claim`

---

<a id="item-tech-news-28"></a>
### [Yann LeCun Briefly Says There Will Be 'More Scientists Than Ever'](https://twitter.com/ylecun/status/tweet-2139037301304901957) ⭐️ 2.0/10

Yann LeCun posted a one-line reply on X asserting that "there will be more scientists than ever." The post gives no data, timeframe, definition, or reference to AI or any other technology, so it is an unsourced opinion rather than a report of an announcement, release, or measured result. No supporting detail beyond the sentence was included in the source content.

twitter · Yann LeCun · Jan 1, 16:33

**「Background」** The line was published as a reply to Kosta Derpanis \(@CSProfKGD\), who answered with a single emoji rather than further argument, and the reply was subsequently reposted. No linked paper, model, dataset, or institutional statement accompanies the exchange, leaving no stated premise for the claim.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/ylecun/status/2138764347618865431">Yann LeCun on X: &quot;@CSProfKGD Actually, I think there will be ...</a></li>
<li><a href="https://x.com/ylecun/status/2139037301304901957">Yann LeCun on X: &quot;RT @ylecun: @CSProfKGD Actually, I think ...</a></li>
<li><a href="https://x.com/CSProfKGD/status/2138776124083810725">Kosta Derpanis on X: &quot;@ylecun &quot;</a></li>

</ul>
</details>

**Tags**: `#AI commentary`, `#future of science`, `#social media`, `#Yann LeCun`

---

<a id="item-tech-news-29"></a>
### [Truncated LeCun tweet cites Lample's AI-for-mathematics group](https://twitter.com/ylecun/status/tweet-2139025886053585407) ⭐️ 2.0/10

A Yann LeCun post on X, itself a repost, is cut off mid-sentence and contains no complete claim. The visible text is a reply to three accounts that agrees \("Yes."\) and says "@GuillaumeLample was leading a group working on AI for mathematics," followed by the fragment "They developed p…" before the post breaks off. No linked source, project name, or result is included, so the post cannot support any conclusion about what was built or whether it is new.

twitter · Yann LeCun · Jan 1, 15:48

**「Who Guillaume Lample is」** Guillaume Lample is co-founder and chief scientist of Mistral AI, which he started in Paris in April 2023 with Arthur Mensch and Timothée Lacroix after working at Meta, where he helped develop the LLaMA language models. Lample also has published research on applying deep learning to symbolic mathematics, including symbolic integration and differential equations. Because the post is truncated, it does not indicate which of his groups or projects it refers to.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mistral_AI">Mistral AI - Wikipedia</a></li>
<li><a href="https://guillaumelample.com/">Guillaume Lample — Cofounder &amp; Chief Scientist, Mistral AI</a></li>
<li><a href="https://fr.linkedin.com/in/guillaume-lample-7821095b">Guillaume Lample - Cofounder &amp; Chief Scientist @ Mistral AI ... Guillaume Lample: Mistral AI Co-founder &amp; LLaMA Creator Mistral AI - Wikipedia Guillaume Lample - AI History Project [1912.01412] Deep Learning for Symbolic Mathematics - arXiv.org Guillaume Lample — Co-founder and Chief Scientist at Mistral ...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#Twitter fragment`, `#Yann LeCun`, `#Guillaume Lample`, `#low information`

---

<a id="item-tech-news-30"></a>
### [Yann LeCun rejects claim he left Meta over 29-year-old manager](https://twitter.com/ylecun/status/tweet-2139008094373912887) ⭐️ 2.0/10

Yann LeCun publicly rejected a claim that he left Meta because his manager was 29 years old. In a truncated reply on X, he said, "I did not leave Meta because my manager was a 29 year-old," then began recounting when he first joined Facebook. The visible post is cut off mid-sentence and contains no technical detail.

twitter · Yann LeCun · Jan 1, 14:37

**「Background」** LeCun served as Meta's chief AI scientist, and an account of his exit described a tenure of more than a decade \[tool-2-2\]. The specific claim he addressed alleged that he had been made to report to a 29-year-old Meta AI chief \[tool-2-3\].

<details><summary>References</summary>
<ul>
<li><a href="https://medium.com/enrique-dans/why-yann-lecun-left-meta-and-what-it-means-for-ais-next-frontier-7c3aeea31f8f">Why Yann LeCun left Meta , and what it means for AI’s next... | Medium</a></li>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/metas-former-chief-scientist-yann-lecun-makes-it-clear-that-he-did-not-leave-meta-because-a-29-year-old-was-made-his-manager-says-when-i-first-joined-facebook-i-was-/articleshow/137228625.cms">Meta&#x27;s former chief scientist Yann Lecun makes it clear that ...</a></li>

</ul>
</details>

**Tags**: `#social-media`, `#Meta`, `#Yann LeCun`, `#personal-news`

---

<a id="item-tech-news-31"></a>
### [Yann LeCun Retweet Is Only Mentions and a Shortened Link](https://twitter.com/ylecun/status/tweet-2139111951100002771) ⭐️ 1.0/10

The captured item is a retweet by Yann LeCun of a post from @PhileTaw that addresses @julien\_c and consists solely of a t.co shortened URL. The retrieved content contains no article text, headline, or technical claim, so the subject of the linked material cannot be determined from the item itself. Because the shortened link's destination is not resolved in the source, it is not possible to state what, if anything, LeCun is endorsing or commenting on.

twitter · Yann LeCun · Jan 1, 21:30

**「Context」** A retweet on X/Twitter republishes another account's post verbatim to the retweeting account's audience, so the original author's text and any mentions are carried over unchanged. Links in posts are wrapped as t.co URLs, which obscure the destination until the link is followed; a captured post that contains only such a link leaves the underlying source unknown.

**Tags**: `#twitter`, `#retweet`, `#no-content`, `#social-media`

---

<a id="item-tech-news-32"></a>
### [LeCun Calls Trump's Partial Government Ownership Demand "1970-Style Socialism"](https://twitter.com/ylecun/status/tweet-2139037026984800753) ⭐️ 1.0/10

Yann LeCun posted a reply on X characterizing Donald Trump's demand for partial government ownership of large companies as "definitely 1970-style socialism." The post is a short political remark addressed to two other users and contains no technical detail, no specific companies, and no supporting evidence. It does not describe a product, research result, or engineering practice.

twitter · Yann LeCun · Jan 1, 16:32

**「Context」** The remark refers to the Trump administration's practice of taking shares or other ownership rights in private companies through dealmaking; the Cato Institute maintains a dashboard tracking those agreements and their terms. That tracking covers multiple transactions, but the tweet itself names none of them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cato.org/restoring-free-enterprise/government-ownership-dashboard">Government Ownership Dashboard - Cato Institute</a></li>

</ul>
</details>

**Tags**: `#politics`, `#social media`, `#technology policy`

---
{% endraw %}
