---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 47 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞可无密码取得 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境外泄，据称涉模型代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram 开源 TinyASR：INT4 量化语音识别模型覆盖 75 种语言](#item-tech-news-4) ⭐️ 7.0/10
5. [索尼更新 PlayStation 隐私政策：用户数据或用于 AI 训练](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 图像与视频后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞可无密码取得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

研究人员公开了一个已存在约 26 年的 glibc 本地提权漏洞，可在无需密码的情况下取得 root 权限。问题出在库处理特权环境变量的黑名单以及字符集替换字符串的方式：字符集解析器会接受程序化替换规则，同时忽略未知选项，使攻击者能够把数据夹带进解析流程。披露将根因描述为一条由环境变量遗漏、字符集替换规则和特殊列表编码共同构成的利用链，影响使用 glibc 的 Linux 系统。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 在运行特权程序时会依赖敏感环境变量黑名单来阻止调用者控制库的行为；字符集变量 OUTPUT\_CHARSET 此前未被纳入，因而成为攻击入口。该缺陷被编号为 CVE-2026-136270，外部报道称其影响 glibc 2.2 至 2.44。

**「影响」** 在受影响且未打补丁的系统中，本地普通用户可利用 setuid 程序中的 OUTPUT\_CHARSET 路径提升为 root，从而突破主机权限边界。相关安全公告建议 Debian/Ubuntu 用户立即用包管理器更新 libc6（例如运行 apt-get update &amp;&amp; apt-get upgrade libc6），并确认安装的是发行版提供的已修复版本。

**「社区讨论」** 评论者 BoppreH 把根因拆成五点：特权变量名黑名单漏掉 OUTPUT\_CHARSET、字符集名可携带替换规则、未知选项被忽略，以及 NUL 分隔的列表在 UTF-7 下变为 +AA 从而改变 strlen 计算的长度；他认为问题本质上是字符串操作的风险。读者 tux1968 则表示文章未附 exploit.py，因而无法自行复现测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE- 2026 -136270: glibc Privilege Escalation via Unsanitized...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE- 2026 -136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#glibc`, `#linux-privilege-escalation`, `#open-source`, `#string-handling`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

OSS-security 披露了名为 ConfusedTCP 的 Linux 内核远程内存破坏漏洞，称采用默认配置的系统也会受到影响。现有材料没有给出受影响版本、CVE 编号、补丁状态或技术细节，因此不能据此确定完整影响范围。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** OSS-security 的披露将该漏洞编号为 CVE-2026-157840，并称这是 Linux IP/TCP 栈中的缺陷：远程未认证攻击者可触发一次越界读取，而内核会把读到的值当作指针进行递增。

**「影响」** 在受影响版本和修复信息尚不明确的情况下，运行默认配置 Linux 的网络暴露主机需要评估风险并考虑临时缓解措施；临时规则不能替代内核修复。

**「社区讨论」** 评论中 jwilk 提醒，邮件列表归档把 iptables 缓解命令中的一段误当作电子邮件地址而改坏，并给出了修正后的命令。grey-area 则对补丁发布后才披露漏洞的时序表示困惑，并指出“全部版本都受影响”的说法不准确，称 7.4 不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#networking`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境外泄，据称涉模型代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露其 AI 测试环境发生未授权外泄；评论援引的博客称，攻击者利用员工凭证获取了两个广泛可用的 AI 模型版本的代码副本。博客还称未见攻击者访问其他模型，评论则提到没有用户数据泄露。公开材料对具体代码范围和事件性质仍不充分，讨论集中在模型知识产权与测试环境访问控制。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据谷歌博客及媒体报道，事件发生在 2026 年 12 月 24 日至 25 日，目标是托管 Gemini 模型的独立云测试环境，涉及 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码。谷歌还表示，已看到多起试图访问、蒸馏或外泄谷歌及其他 AI 公司模型代码的尝试。

**「影响」** 按谷歌说法，安全团队已阻断攻击者访问该测试环境，且没有迹象表明模型被篡改或客户数据被未授权访问。对被复制代码的两个模型而言，当前披露的主要风险是知识产权层面的代码外泄，而非客户数据泄露。

**「社区讨论」** 有评论者认为谷歌博客对事实的表述含混，尤其难以判断“获取两个广泛可用模型版本的代码”与“未访问其他模型”之间的关系，并推测可能涉及推理引擎。另有评论者认为，即使没有用户数据泄露，专有模型代码流失对谷歌仍是重大打击，并质疑在零信任等措施下为何仍发生外泄。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model IP`, `#cybersecurity incident`, `#testing environments`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR：INT4 量化语音识别模型覆盖 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 和 Hugging Face 上发布了开源语音识别库 tinyasr，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型体积约 30–38 MiB。该库面向手机、电脑和浏览器（通过 WebAssembly）运行，官方称任何人都可免费用于自己的项目。创始人 Pavel Durov 宣称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言里最好的端侧语音转文字模型，但这一排名说法在现有来源中未给出可核验的评测依据。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 采用 Zipformer 架构，并依赖 INT4 量化来压缩模型体积；据 Hugging Face 模型卡，模型压缩至约 30–38 MiB，内存占用约 100 MiB，并支持流式识别和多语言、多文字系统，许可证为 Apache-2.0（Hugging Face 页面标注的语言数量为 74 种）。量化与轻量架构的结合，是模型能够从服务器端移植到手机、桌面和浏览器端的关键前提。

**「影响与注意事项」** 对于有存储和网络限制、又需要多语言转写的开发者，这一模型体积（约 30–38 MiB）使离线或本地语音识别具备了实际可行性。不过，Durov 对 Hugging Face 排名第一及“75 种语言中最好的端侧模型”的说法尚未在现有来源中得到展示，开发者在选型前应针对目标语言自行验证识别准确率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library...</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual models`, `#quantization`

---

<a id="item-tech-news-5"></a>
### [索尼更新 PlayStation 隐私政策：用户数据或用于 AI 训练](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

索尼已向 PlayStation 用户发送邮件，通知其隐私政策更新：个人数据可能被用于开发和训练人工智能及机器学习模型。该修订于 9 月 29 日生效，但相关通知直到圣诞节后才通过邮件告知用户。新政策未提供拒绝将数据用于模型训练的专门选项，用户只能限制数据收集范围、关闭定向广告及语音转录收集；索尼称调整旨在使政策“更一致、更易理解”，但未说明具体哪些数据会被用于训练，也未确认是否已实际部署。

telegram · zaihuapd · 12月30日 01:24

**「背景」** PlayStation 账户会自动收集个人数据，隐私政策中的用途条款决定这些数据能否被用于训练 AI 系统。The Verge 报道称，索尼可能自 9 月 26 日起就已使用这些数据进行训练，该媒体称已就退出机制询问索尼但尚未得到答复。

**「影响」** 用户无法通过单一隐私开关退出模型训练，只能通过限制数据收集范围等设置间接应对；这意味着关闭定向广告或语音转录收集并不等同于退出 AI 训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#privacy policy`, `#PlayStation`, `#consumer data`, `#AI governance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 图像与视频后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，但扩散模型的 serving 此前没有 Cloud TPU 后端。此次 Google 与 Inferact 团队推出 vllm-omni-torchtpu 0.34.0，基于 vllm-torchtpu 把该服务栈带到 TPU v7x（Ironwood），目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 对齐。

**「方案」** 该插件是 vLLM-Omni 的树外平台插件：底层依托 vllm-torchtpu-core 提供 vLLM 的 TPU 平台，插件自身补齐 TPU 注意力、Pallas 内核与分布式设置，使 diffusion 引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 无需修改模型代码即可运行，首批验证 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族。默认使用 Pallas flash attention（PyTorch SDPA 回退），并为 Wan 提供融合 QK-norm 与 RoPE 的 Pallas 内核；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 开启 torch.compile，LTX-2 的编译支持仍在路线图中。由于 TPU 会在首次请求遇到新分辨率、帧数或步数时重新编译，作者建议测延迟前先发送预热请求；并行方面支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，单台 TPU v7x 主机最多 8 个设备，暂不支持多主机。CI 中每个 PR 都会自动在 TPU v7x 上测试，夜间再运行单芯片与多芯片任务，输出与 diffusers 参考结果比对；但首批仅 FLUX.1 schnell、Qwen-Image-Edit 和 Wan 2.1 T2V 1.3B 等少数模型进入 PR CI，其余模型只在夜间验证。

**「启示」** 这次发布为 vLLM-Omni 的扩散模型服务建立了 TPU 基础，但作者仍将其定位为起点：模型覆盖、多主机扩展和缓存优化要等后续迭代验证。

**标签**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划部署 9 项发展指标、5 个重点任务和 7 个重大工程，明确建设改造地下管网 77 万公里，未列出投资规模。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 此前，今年 6 月发布的《城市更新“十五五”规划》被官方解读为首部国家级城市更新专项规划，并已把地下管网更新列入“十五五”任务；此次文件则针对城市基础设施作出专项部署，涵盖供水供热、燃气排水、道路桥梁和停车设施等领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/zs/tjwh/tjkw/tjqk/zgxxb/202606/P020260610327871858353.pdf">02B20260610C</a></li>
<li><a href="https://www.163.com/dy/article/L2F1U1MP0519C1CN.html">163.com/dy/article/L2F1U1MP0519C1CN.html</a></li>

</ul>
</details>

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#15th Five-Year Plan`, `#construction`

---
{% endraw %}
