---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 39 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP 漏洞导致 Linux 默认配置下出现远程内核内存损坏](#item-tech-news-1) ⭐️ 9.0/10
2. [GL\_n 数域上朗兰兹互反律与广义黎曼猜想的开源文稿发布](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌披露针对 Gemini 模型测试环境的网络入侵事件](#item-tech-news-3) ⭐️ 8.0/10
4. [Simon Willison 体验 OpenAI 语音控制 3D 打印](#item-tech-news-4) ⭐️ 7.0/10
5. [尼尔斯·普罗沃斯谈 bcrypt、蜜罐与 AI 漏洞挖掘](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 引入 Cloud TPU 后端支持图视频生成](#item-tech-blog-1) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP 漏洞导致 Linux 默认配置下出现远程内核内存损坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

研究人员披露了被称为 ConfusedTCP 的 Linux 内核远程内存损坏漏洞，该漏洞影响默认配置。攻击者可借此破坏内核内存，进而导致内核崩溃或潜在的远程代码执行。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 根据邮件列表披露的详细信息，自 2012 年 9 月发布的 Linux v3.6 内核引入相关机制以来，该远程内核内存损坏问题便已存在，内核在处理时会跟随指针查找每 CPU 统计计数器并进行递增操作从而引发损坏。

**「影响」** 使用默认配置运行受影响 Linux 内核系统的用户面临远程内核崩溃甚至代码执行的安全风险，需要尽快应用官方提供的修复补丁。

**「社区讨论」** 评论者指出邮件列表存档中的 iptables 命令因格式问题遭到损坏，并提供了正确的过滤命令；同时，有讨论对代码规模庞大的复杂系统是否能彻底避免此类安全漏洞表示担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#linux`, `#kernel`, `#security`, `#networking`, `#tcp`

---

<a id="item-tech-news-2"></a>
### [GL\_n 数域上朗兰兹互反律与广义黎曼猜想的开源文稿发布](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个名为 constantterm/gln 的公开代码库发布了据称未加掩盖的工作成果，涉及 GL\_n 在数域上的朗兰兹互反律（Langlands reciprocity）及广义黎曼猜想（Grand Riemann Hypothesis），引发了数学界的广泛关注与分析。评论指出该版本可能源自 Alpoge 及其合作者，并对应此前发布过的大规模数学证明的未脱敏版本。如果这些证明经受住检验，预计将解决多项数学界长期以来的核心公开问题。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领（Langlands program）是数学中一系列影响深远的宏大猜想，旨在连接数论与表示理论等核心领域。相关的 Lean 形式化工作致力于在数域上处理一般线性群 GL\_n 的互反律及诸如广义黎曼猜想等重要的分析性质。

**「社区讨论」** 社区讨论注意到该代码库与此前 Alpoge 发布的脱敏版本在排版行宽上高度吻合。评论者指出，如果该文稿最终成立，将一次性解决 ProofAtlas 前 100 大开放数学问题中的多项关键条目，包括朗兰兹互反律及其特例等。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/">The Langlands program over number fields: the Lean repository ...</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/GLN-overview.pdf">The Langlands program over number fields: Riemann, Ramanujan ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#research`, `#open source`

---

<a id="item-tech-news-3"></a>
### [谷歌披露针对 Gemini 模型测试环境的网络入侵事件](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露了一起发生在 2026 年 12 月 24 日至 25 日的网络入侵事件，攻击者利用员工凭据从独立的云测试环境中非法外泄了两个 Gemini 模型版本的代码。谷歌表示，此次事件未涉及客户数据、用户数据或模型训练数据的泄露，也没有发现模型被篡改或内部人员参与的迹象。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌在 Form 8-K 文件和联合安全博客中详细披露了这起针对其 Gemini 模型独立云测试环境的漏洞利用与未经授权的访问。

**「社区讨论」** 社区成员对谷歌选择公开披露这一未涉及用户数据泄露的安全事件感到意外，并讨论了测试环境安全、专有模型代码失窃对大模型厂商的影响，以及开源与闭源模型竞争之间的微妙关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/google-discloses-cyberattack-targeting-gemini-152618619.html?fr=sycsrp_catchall">Google discloses cyberattack targeting Gemini model testing ...</a></li>

</ul>
</details>

**标签**: `#security`, `#artificial intelligence`, `#machine learning`, `#industry news`, `#data breach`

---

<a id="item-tech-news-4"></a>
### [Simon Willison 体验 OpenAI 语音控制 3D 打印](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

Simon Willison 介绍了使用 OpenAI 的 Skydive 技术通过语音在 Mac 上控制 Bambu Studio 的体验。他通过口头描述一个简单的 3D 对象，系统便能对其进行建模并直接发送至 3D 打印机打印。整个过程展示了语音控制与生成式 AI 在实际硬件工作流中的结合。

rss · Simon Willison · 12月30日 01:28

**「背景」** 传统 3D 打印工作流通常需要用户手动使用 CAD 或建模软件设计对象，再导入切片软件如 Bambu Studio 进行处理和发送。近年来，多模态人工智能与语音识别技术的进展使得通过自然语言直接操控专业桌面软件和硬件设备成为可能。

**标签**: `#generative-ai`, `#openai`, `#3d-printing`, `#ai`, `#voice-control`

---

<a id="item-tech-news-5"></a>
### [尼尔斯·普罗沃斯谈 bcrypt、蜜罐与 AI 漏洞挖掘](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/) ⭐️ 7.0/10

GitHub 安全博客于 2026 年 12 月 29 日发布了 Pamela Fox 对安全专家尼尔斯·普罗沃斯（Niels Provos）的访谈。普罗沃斯在访谈中回顾了他早年开发 bcrypt 密码哈希算法、构建蜜罐以及参与 OpenBSD 项目的经历。他还谈到了 Anthropic 的 Mythos AI 模型在 2026 年 4 月发现了他于 1998 年 11 月在 OpenBSD 中引入并潜伏了 27 年的 TCP 漏洞。

rss · GitHub Blog · 12月29日 16:00

**「背景介绍」** 尼尔斯·普罗沃斯是计算机安全领域的知名工程师，曾共同创建自适应计算成本的 bcrypt 密码哈希算法，并曾领导 Google Safe Browsing 及 Stripe 的安全团队。OpenBSD 是一个以安全著称的开源类 Unix 操作系统，早期通过面对面的“黑客马拉松”等形式组织开发。

**标签**: `#security`, `#artificial intelligence`, `#open source`, `#vulnerabilities`, `#software engineering`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 引入 Cloud TPU 后端支持图视频生成](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** 为了将 vLLM-Omni 的全模态服务能力扩展至 TPU 硬件，Google 与 Inferact 团队推出了针对 Cloud TPU 的 vllm-omni-torchtpu 后端。该版本旨在让 vLLM-Omni 的流水线和调度器无需修改即可在 TPU v7x 上运行，从而支撑主流的图像与视频生成模型。

**「方案」** 该插件作为 vLLM-Omni 的外置平台插件，底层依托 vllm-torchtpu-core 提供 TPU 支持，实现了对 FLUX、Qwen-Image、Wan 以及 LTX-2 四大模型家族的 diffusion 阶段支持。为了加速推理，系统采用了专为 TPU 优化的 Pallas 注意力内核、融合的 QK-norm 与 RoPE 内核，并支持通过 torch.compile 进行图编译。在并行策略方面，该后端支持单机最多 8 个 TPU v7x 设备，并提供张量并行、CFG 并行、Ulysses 序列并行以及环形注意力机制来切分工作负载。

**「启示」** 该发布表明 vLLM 生态正在逐步完善异构硬件加速能力，使开发者能够在 Cloud TPU 上高效部署复杂的多模态生成模型。未来，该团队计划进一步拓展多机服务、TPU v6e 支持以及 FP8 量化等特性。

**标签**: `#TPU`, `#vLLM`, `#Model Serving`, `#Diffusion Models`, `#Hardware Acceleration`

---
{% endraw %}
