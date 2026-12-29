---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 46 items, 14 important content pieces were selected

---

**Technology News**
1. [Reported Ansible Galaxy breach prompts collection integrity checks](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux man-pages reportedly unmaintained due to lack of funding](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 fixes security bugs, drops compression, begins classical-crypto response](#item-tech-news-3) ⭐️ 8.0/10
4. [40C3 Talk Examines Starlink Terminal Exploit and SpaceX's Rapid Patch](#item-tech-news-4) ⭐️ 8.0/10
5. [China's first AI law draft submitted for initial NPC review](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti flaw allows unauthenticated admin creation under nginx](#item-tech-news-6) ⭐️ 8.0/10
7. [Script detects whether Claude Desktop's Umber Finch check ran locally](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepSeek Engineer’s Personal Essay Draws Hacker News Discussion](#item-tech-news-8) ⭐️ 7.0/10
9. [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](#item-tech-news-9) ⭐️ 7.0/10
10. [Google engineers prototype Rust rewrite of Chrome's top UI](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI says Codex Cloud can build and preview iOS apps on iPhone without Xcode](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable Distributed RL Training](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [2026 Markets: Record S&amp;P 500 Rally, Fed Hikes and an Oil Shock](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported Ansible Galaxy breach prompts collection integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible's official Galaxy registry has prompted guidance that organizations downloading collections since December 7—directly or through mirrors or caches—verify their integrity. The report dates the attack to December 7 and treats the registry compromise as a supply-chain risk for downstream users. The available account does not specify the vulnerability or which collections were affected.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry where Ansible users obtain collections and roles. The service went offline after the reported intrusion: Lava dates the attack to December 7, 2026 and says it was discovered on December 26, while Red Hat acknowledged the report and the Ansible Community team said the site would stay offline. Reports cited no return date for the service.

**「Impact」** Teams that installed or mirrored Galaxy content after December 7 should verify those collections and prepare to work without the registry while it is offline, as guidance summarized by Stephane Robert advises. Lava warns that the compromise could have delivered malicious updates to trusted collections, and StepSecurity reports that recovered attacker uploads targeted Galaxy credentials and users' GitHub OAuth tokens.

**「Community Discussion」** One commenter shares a cross-posted Ansible forum guide for checking installed collections and roles, including versions, paths, sources, and dates. Another argues that package-manager repositories are currently the highest-risk targets.

<details><summary>References</summary>
<ul>
<li><a href="https://arabhardware.net/en/news/ansible-galaxy-security-incident">Ansible Galaxy down after security incident | ArabHardware</a></li>
<li><a href="https://freenode.net/article/ansible-galaxy-offline-after-claimed-zero-day-registry-compromise">Ansible Galaxy offline after claimed zero-day registry compromise</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registries`, `#DevOps`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages reportedly unmaintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project is reportedly no longer maintained, with a mailing-list report attributing the stoppage to a lack of funding. The change affects Linux users and developers who rely on the project's manual pages; the supplied report gives no details of a replacement maintainer or alternative funding.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Michael Kerrisk took over as maintainer of the Linux man-pages project in 2004, succeeding Andries Brouwer. The man7.org site publishes HTML renderings of the Linux man-pages along with pages from other free-software projects.

**「Impact」** According to the project's man-pages\(7\) page, it documents the user-space API provided by the Linux kernel and the GNU C library. If maintenance has stopped, developers relying on those pages face documentation falling behind kernel and glibc changes unless funding or a new maintainer is found.

**「Community discussion」** Commenters questioned whether AI can replace documentation engineers: wqtz reported that documentation roles were among the hardest hit by layoffs, while NordSteve said a Claude-assisted documentation effort produced mixed-quality, poorly organized output that required substantial human guidance. SEJeff also noted that Michael Kerrisk maintained the project from 2004 to 2021 and lamented both his handover and the later handover by his successor.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#software-maintenance`, `#funding`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 fixes security bugs, drops compression, begins classical-crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 contains an unusually large batch of bug fixes, some with security impact, and drops compression at the SSH layer, according to release notes quoted in the discussion. The project says more changes were committed in the roughly 2.5 months between OpenSSH 10.6 and 10.7 than in all of 2025. It also calls the release its initial response to growing uncertainty about classical finite-field cryptography and 256-bit elliptic-curve cryptography, though the quoted note does not detail that response.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a complete SSH protocol 2.0 implementation, and the project says it has recently received a large number of security bug reports, many of them findings from AI models or made with AI assistance. External coverage of 10.7 describes ECDSA P-384 becoming the default key type and an added post-quantum signature option.

**「Impact」** Administrators should prioritize upgrading and audit any SSH configurations that depend on compression, which this release removes at the SSH layer, alongside fixes the project describes as security-impacting. The release follows 10.6p2, which shipped a critical workaround for a password-authentication bypass affecting musl-based systems.

**「Community discussion」** Commenters welcomed dropping compression as a separation-of-concerns and cryptographic improvement, while others pointed to Ubuntu post-quantum preview packages and an openssh-pq package, asked whether a return to ECDSA reintroduces nonce-reuse risks, and requested a minimal modern OpenSSH subset for small stacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://atlasum.net/blog/openssh-10-6p2-musl-password-bypass">OpenSSH &#x27;s November 2026 Password Authentication Bypass on musl...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#open source`, `#systems`

---

<a id="item-tech-news-4"></a>
### [40C3 Talk Examines Starlink Terminal Exploit and SpaceX's Rapid Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A 40C3 conference session titled “A SpaceX Odyssey: Hacking the Starlink User Terminal” documents security research into the Starlink user terminal and SpaceX’s rapid patch and hardening response. The talk is presented as embedded-security, vulnerability-disclosure, and hardware-hacking research.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** Reporting on the session identifies the presenters as TU Wien researchers Georg Felber and Johannes Berndorfer at 40C3 in Hamburg. Heise described their work as the first complete remote exploit of the Starlink user terminal, while TU Wien said SpaceX paid a bounty and invited the researchers to Redmond.

**「Community Discussion」** Commenters reported that SpaceX patched the vulnerable TFTP daemon on the same calendar day, paid a $100,000 bounty, and flew the two students to Redmond to help harden the stack with PAC, MDWE, and seccomp, with one calling the response far better than typical IoT vendors. Another commenter questioned why the researchers reported the issue to SpaceX rather than the Ukrainians.

<details><summary>References</summary>
<ul>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://informatics.tuwien.ac.at/news/3301">Starlink hacked: TU Wien Students take control of the ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495">Starlink praised for quick patch of RCE vuln in Dishy terminal</a></li>

</ul>
</details>

**Tags**: `#Starlink security`, `#embedded security`, `#vulnerability disclosure`, `#hardware hacking`, `#SpaceX`

---

<a id="item-tech-news-5"></a>
### [China's first AI law draft submitted for initial NPC review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China's first national artificial intelligence law, the draft AI Law of the People's Republic of China \(中华人民共和国人工智能法（草案）\), was submitted on December 28 for a first review by the 26th session of the 14th NPC Standing Committee. The draft runs to six chapters and 81 articles covering AI development, governance, and international cooperation, and explicitly reserves institutional space for AI applications in individual industries. It calls for a national AI coordination mechanism, a safety-risk prevention and control system spanning the full lifecycle, tiered and classified governance, and a dynamically adapting regulatory system, and it sets out legal liability for actors that fail safety obligations and thereby cause safety risks or serious consequences. The text is a draft only and has not been enacted.

telegram · zaihuapd · Dec 28, 08:18

**「Context」** A bill becomes Chinese law only after the NPC Standing Committee reviews it, typically across multiple readings, and votes it through, so this initial deliberation is the opening stage of the legislative process rather than a final regime. Reporting by China Daily on the same session confirms the draft's framing of AI development and governance as a matter of balancing development and security \(统筹发展和安全\) under a national coordination mechanism, and describes the proposed innovation system as one meant to be efficiently coordinated.

**「Who is affected」** Developers and deployers of AI systems in China would, if the draft is enacted, be subject to lifecycle risk controls, classification-based governance, and liability for failing safety obligations, which makes the chapter-level text worth tracking now for compliance planning. Because the provisions are still under first review and the draft deliberately leaves room for industry-specific application rules, companies cannot yet read specific obligations off it, and those already governed by sectoral AI measures should expect the new framework to sit alongside rather than immediately replace existing rules.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草 案 提请 全 国 人 大 常 委 会 会 议初次审议 - 中 国 日报网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China AI law`, `#AI governance`, `#technology policy`, `#risk management`

---

<a id="item-tech-news-6"></a>
### [Cacti flaw allows unauthenticated admin creation under nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 contain a severe, 9.8-rated flaw that lets an unauthenticated attacker create a permanent administrator account when nginx passes requests to PHP-FPM without first checking whether the requested file exists. The issue is tracked as GHSA-qpc4-4j9q-wc9g, with no CVE identifier assigned and no fixed version available; proof-of-concept code is public. Researchers reproduced the attack in a lab and identified three configurations that block it, and no confirmed exploitation has been reported.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a PHP-based network monitoring application commonly deployed behind nginx and PHP-FPM. This bypass depends on a specific server configuration in which nginx forwards requests to PHP-FPM without first checking that the requested file exists.

**「Impact」** Because no patched release is available, administrators should restrict access to Cacti, add a file-existence check to the nginx PHP location, or set cgi.fix\_pathinfo=0, and should audit existing accounts and SNMP strings for unauthorized changes.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-7"></a>
### [Script detects whether Claude Desktop's Umber Finch check ran locally](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub script called Umber-Finch-check lets Claude Desktop users check whether the app's hidden device check, Umber Finch, ran on their computer. The project is a detection script rather than a technical audit, and it does not establish what data, if any, was collected or transmitted. The release has prompted discussion about telemetry, privacy-policy disclosure, and trust in AI desktop apps.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** Umber Finch was reported to be a hidden telemetry component bundled in Claude Desktop that could generate a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and port data, and a tally of keyboard and mouse input. According to that report, Anthropic disabled the component; Addy Osmani said it was a test to catch account farms and resellers, while Anthropic had not clarified what data was actually collected or how it was handled.

**「Impact」** Claude Desktop users can run the script to check their own systems for signs that the check executed, but the tool cannot confirm what data was collected or transmitted and is not a substitute for a code audit.

**「Community Discussion」** Commenters disagreed over whether the check differs meaningfully from routine call-home telemetry, with one asserting it may be illegal because it was not mentioned in the privacy policy and others arguing that apps commonly collect such data. Some also argued that users would be better served by documented manual inspection steps than by a downloadable script.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI desktop apps`, `#security research`, `#telemetry`, `#open source tooling`

---

<a id="item-tech-news-8"></a>
### [DeepSeek Engineer’s Personal Essay Draws Hacker News Discussion](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A linked essay attributed to a DeepSeek engineer offers a personal perspective from inside the AI lab, rather than announcing a model, version, or policy change. On Hacker News, the piece prompted discussion of the case for open models, expectations for LLM capability, and the accuracy of an English translation.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** The piece is a newly published year-end essay in which DeepSeek engineer Liu Shengyu reflects on the China-US AI race, the future of humanity, and a summer that already feels like a lost golden age, according to a summary of the post.

**「Community Discussion」** One commenter argued that open models capable of local, simple tasks are needed so ordinary workers can rely less on large data centers, while another questioned whether current LLMs are approaching human-level intelligence or recursive self-improvement. A translation-focused commenter disputed an English rendering, saying the Chinese text frames the “golden age of humanity” as an illusion rather than a belief.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#open-source AI`, `#AI industry`, `#translation`, `#Hacker News`

---

<a id="item-tech-news-9"></a>
### [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree announced that it has fully open-sourced two Dex5-S dexterous-hand skills—pen spinning and vision teleoperation—with code hosted in two GitHub repositories. In the vision-teleoperation demo, a camera captures a hand skeleton and maps it in real time to the 22-DoF hand, with the company reporting 2–3 ms feedback latency; the software also supports calibration, pausing, recording, and camera switching. Unitree describes the skills as easy to use and effective, but these are vendor claims from a demonstration.

telegram · zaihuapd · Dec 28, 13:37

**「Context」** The Dex5-S is Unitree's human-hand-sized dexterous hand with 22 active degrees of freedom, backdrivable joints, and impact torque protection. The vision-teleoperation repository notes that it omits Unitree's closed-source hardware bridge \(dex5\_lonicera\) and per-unit calibration files, so controlling a physical Dex5-S hand involves components outside the open-source repository.

**「Practical effect」** The release gives robotics developers reusable code for skeleton-based mapping to a 22-DoF hand and for a dynamic manipulation skill, which can serve as a starting point for teleoperation and dexterous-hand experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.robotlar.org/en/unitree-dex5-s-dexterous-hand">Unitree Dex5-S Guide: 22-DoF Dexterous Hand and Launch Video</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_vision_teleop">GitHub - unitreerobotics/unitree_dex5s_vision_teleop ...</a></li>
<li><a href="https://www.unitree.com/mobile/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>

</ul>
</details>

**Tags**: `#开源机器人`, `#灵巧手`, `#视觉遥操作`, `#机器人学习`

---

<a id="item-tech-news-10"></a>
### [Google engineers prototype Rust rewrite of Chrome's top UI](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers have posted two separate Rust prototypes in Chromium code review that rebuild Chrome's tab strip, address bar and toolbar; one was submitted on December 18. Neither prototype has landed, and the toolbar version is disabled by default. The prototypes cover Windows, macOS, Linux and ChromeOS, while Google is also exploring an HTML, CSS and TypeScript top-level interface; early tests reportedly showed the new-tab view appearing about 13–14 ms later, and the work does not involve Blink or V8.

telegram · zaihuapd · Dec 29, 01:11

**「Background」** Chromium already documents how new Rust code can be added to the project and who to contact for review, so Rust use in the browser is not new \(tool-2-3\). What is new is applying Rust to the top-level browser interface rather than engine components, alongside a separate Web-technology alternative.

**「Impact」** Because neither prototype has merged and the toolbar version is off by default, Chrome users will not see this interface through normal builds yet. The reported 13–14 ms delay in displaying a new tab is a concrete regression that would need to be resolved before a Rust-based top interface could replace the existing one.

<details><summary>References</summary>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/rust.md">Chromium Docs - Rust in Chromium</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Chromium`, `#浏览器界面`, `#Google`, `#软件架构`

---

<a id="item-tech-news-11"></a>
### [OpenAI says Codex Cloud can build and preview iOS apps on iPhone without Xcode](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that users can now build and preview iPhone apps through Codex Cloud without setting up Xcode, from either desktop or mobile. In the posted workflow, a user describes the iOS app they want, watches a live preview appear next to the conversation, and then requests changes iteratively. In the demo, the prompt "add a backflip to the iOS game" led the model to edit Tricks.swift and add a Flip button that can be tapped mid-air. This is an OpenAI Developers announcement with a short demo, not an independently tested release, and the item does not detail build, signing, or export behavior.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Codex Cloud is OpenAI's cloud-hosted coding agent, which previously ran tasks against repositories rather than offering a device-oriented iOS preview. Building iPhone apps has normally required Xcode, Apple's IDE that runs only on macOS. Coverage of the announcement describes the new capability as describing an app in plain English and previewing a working version beside the chat without an Xcode setup.

**「Impact for developers」** OpenAI's Help Center says the iPhone and iPad app preview works in the browser for users with Codex Cloud access on ChatGPT Plus, Pro, or Business, so the feature is gated by plan tier rather than available to all ChatGPT accounts. Because the announcement only shows an in-conversation preview, developers who need to test on physical devices or ship through App Store review should check what remains outside Codex Cloud before relying on it; one write-up already frames part of the workflow as still requiring a Mac.

<details><summary>References</summary>
<ul>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://teapawt.org/OpenAIDevs/status/2137619257206976604">OpenAI Developers (@OpenAIDevs): &quot;You can now build ...&quot; | teapawt</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>
<li><a href="https://asumetech.com/2026/12/29/codex-cloud-iphone-ipad-app-previews-no-xcode/">Codex Cloud Adds iPhone App Previews Without Xcode</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Codex Cloud`, `#iOS development`, `#mobile development`, `#OpenAI`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2, Sand.ai’s 482B-parameter diffusion transformer, jointly generates video and stereo audio across a 40-layer denoising sequence; serving it day-0 on vLLM-Omni meant handling 4,096 routed experts per layer while fitting attention and weights into GPU memory.

**「Solution」** The vLLM-Omni team shards MAGI-2’s multi-head latent MoE by routing head: with eight-way Ulysses, each worker owns two of 16 heads and their 512 experts, exchanging activations before expert selection and after reduction so each direction carries one 512-element vector per head per token. FlashInfer groups tokens by expert and batches projections. On eight B300s, moving routed experts from FlashInfer BF16 to NVFP4 cut peak memory from 173.42 to 89.41 GiB; single-run generation time barely changed \(113.36 to 111.58 s\), while RGB error rose from 1.44 to 7.23. Sol-Attn reached a 3.55× operator speedup on RTX PRO 6000, though video benchmarks stayed dense. Faster attention can also starve prefetch: on H100, 6.25% of weight copies for a four-second clip were still in flight with Sol-Attn, producing 180 ms cumulative wait per GPU even as server time fell from 62.16 to 39.81 s. On B200, raising resident layers cut per-step transfer but added startup copies.

**「Takeaway」** The broader lesson is that serving a 482B MoE diffusion model is a co-design problem: expert sharding, reduced precision, faster attention, and layer residency each move memory, latency, and quality costs elsewhere. The team’s single-run and confounded measurements also leave several promising gains awaiting repeatable validation.

**Tags**: `#MoE diffusion models`, `#inference optimization`, `#quantization`, `#expert parallelism`, `#GPU offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable Distributed RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Scaling RL training requires rollout engines to track a changing policy while generation and training overlap, making request scheduling, weight synchronization, and train-rollout mismatches likely bottlenecks.

**「Solution」** vime v0.4.0 addresses these issues with distributed asynchronous rollout: workers on Ray nodes schedule, score, and filter requests, while a global scheduler assembles training batches, and PipelineRL pauses decoding during weight sync while retaining request state and KV cache. A GRPO test on 2×16 NPUs with Qwen3.5-35B-A3B and a 16K-token cap cut rollout time per step from 451.65 s to 383.24 s \(−15.15%\) and raised throughput from 5,576 to 6,648 tokens/s \(+19.22%\). For weight updates, vime uses vLLM’s native Weight Transfer framework and, in disaggregated deployments, compares Megatron shards bit-for-bit, sending only changed values and indices. On Qwen3-30B-A3B, with packing disabled for both methods, sparse NCCL reduced average payload from 56.87 GiB to 0.38 GiB and sync time from 31.63 s to 12.58 s across the three updates after initial sync; transfers remain unpacked. vime also trains DSpark and EAGLE3 draft models online; DSpark cut mean rollout time from 93.1 s to 46.0 s \(2.02×\) and full step time from 178.3 s to 147.0 s \(1.21×\). Weight Checker and Trace Replay aid consistency, and native Ascend NPU support plus ROCm fixes broaden hardware coverage.

**「Takeaway」** The broader lesson is that scaling RL training depends on coordinating the train-rollout loop as a distributed system, not only on model compute. In the authors’ tests, overlapping rollout, sparse delta updates, and online draft adaptation delivered meaningful end-to-end gains while new diagnostics improved reliability.

**Tags**: `#distributed RL training`, `#weight synchronization`, `#speculative decoding`, `#vLLM`, `#fault tolerance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Markets: Record S&amp;P 500 Rally, Fed Hikes and an Oil Shock](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

Wall Street's 2026 was defined by the S&amp;P 500's rally of more than 20% from its March low to a record close of 7,818.93 on Oct. 6, which then gave way to a November correction, while the Federal Reserve raised rates twice to a range of 4.00%-4.25%, its first hikes since 2023.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Iran war, which began in late February when the U.S. and Israel launched an air war against Iran, largely blocked shipping through the Strait of Hormuz, the world's most critical oil chokepoint. Kevin Warsh, who became Fed chair in 2026, oversaw the central bank's reversal to tighter policy as inflation stayed above its 2% target.

**「Impact」** U.S. gasoline prices jumped to $3.98 a gallon by late March from $2.98 in late February and eased only to $3.35 by Christmas Eve — still 50 cents higher than a year earlier, according to AAA — raising costs for motorists.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kevin_Warsh">Kevin Warsh - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#US stocks`, `#Federal Reserve`, `#Oil`, `#Artificial intelligence`, `#Bitcoin`

---
{% endraw %}
