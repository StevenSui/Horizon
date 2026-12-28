---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [JSON Huang：在 GPU 上解析 JSON 的算法](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux 发布 7.4 版本进展报告](#item-tech-news-2) ⭐️ 8.0/10
3. [SHA-512 降至 38 轮的新碰撞攻击研究](#item-tech-news-3) ⭐️ 7.0/10
4. [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1%飙升至 6-9%](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [特朗普称不会签署限制人工智能芯片出口的法案](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者介绍了 JSON Huang，这是一款旨在实现高吞吐量和高能效的 GPU JSON 解析算法及相关开源库 \`pleasant\`。该项目利用并行扫描和状态机等底层算法在 GPU 上直接处理 JSON 解析，作者正致力于使其在原始吞吐量和能效上超越 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统 JSON 解析通常在 CPU 上串行或利用 SIMD 指令进行，而将复杂的文本解析任务转移到 GPU 上需要克服并行化与状态机转换等技术挑战。

**「影响」** 对于需要处理大规模自由形式 JSON 数据并桥接 OLTP 与 OLAP 的高性能计算和数据库场景，该 GPU 解析方案提供了一种新的探索方向，但其收益高度依赖于文件大小、批处理规模以及数据传输开销的权衡。

**「社区讨论」** 社区讨论主要集中在与现有工具（如 simdjson 和 cuJSON）的性能对比上。评论者指出，对于小文档而言，GPU 传输开销可能会抵消并行带来的收益，但该算法对前缀和及并行状态机的解释获得了好评。

**标签**: `#GPUs`, `#JSON`, `#Algorithms`, `#Performance`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 发布 7.4 版本进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 版本的进展报告，详细介绍了针对 Apple Silicon 硬件复杂的逆向工程工作。报告重点解析了触控板和音频子系统的技术突破，并持续向内核邮件列表提交补丁以推动上游化进程。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景信息」** Asahi Linux 是一个致力于将 Linux 完整带入 Apple Silicon Mac 设备的开源项目，其进展报告通常会深入剖析苹果定制硬件的底层逆向工程细节。

**「社区讨论」** 社区评论高度赞赏了该项目报告中展现出的极高技术深度，特别是关于苹果触控板及音频采样率的详细逆向工程解析。与此同时，部分用户表示仍在等待 Touch ID 等特定硬件支持再进行日常安装。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Reverse Engineering`, `#Hardware Support`, `#Linux Kernel`

---

<a id="item-tech-news-3"></a>
### [SHA-512 降至 38 轮的新碰撞攻击研究](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

最新的密码学研究表明，针对简化轮数的 SHA-512 算法实现了新的碰撞攻击，攻击范围已推进至 38 轮（总共 80 轮），且计算复杂度大幅降低。尽管完整的 80 轮 SHA-512 算法依然安全且未被完全破解，但该进展显著缩减了该哈希函数的安全裕度。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是属于 SHA-2 家族的密码学散列函数，标准版本包含 80 个处理步骤（或称轮数）。密码分析学者长期通过研究针对该算法部分轮数的简化版本，来评估其整体结构抵抗碰撞攻击的长期安全性。

**「社区讨论」** 评论指出，虽然完整的 80 轮 SHA-512 远未被攻破，且 38 轮攻击与实用化尚有距离，但近年来的进展速度引人注目——38 轮碰撞的计算成本在一年内从 $2^\{99\}$ 大幅降至 $2^\{53.58\}$。部分用户认为这凸显了采用更大安全参数和冗余度（即所谓 cryptomaxxing）的重要性。

**标签**: `#cryptography`, `#security`, `#sha-512`, `#hash-functions`

---

<a id="item-tech-news-4"></a>
### [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1%飙升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

根据 Epoch AI 的分析，英伟达 AI 芯片占全球极紫外（EUV）光刻机产能的份额已从 2023 年的约 1% 跃升至 2026 年的 6% 至 9%。这项硬件供应链分析显示，高带宽内存（HBM）的制造同样占据了先进制造产能的大部分份额，凸显出 AI 数据中心硬件对最尖端半导体制造资源的高度集中使用。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV 光刻技术是制造最先进半导体芯片（如尖端 GPU 和处理器）不可或缺的核心工艺。近年来，随着生成式人工智能和大语言模型的快速发展，市场对高性能 AI 芯片及配套高带宽内存的需求呈现爆发式增长。

**「影响」** AI 芯片和高带宽内存对先进制程产能的强劲需求，可能对依赖大宗商品硬件进行创新的初创企业和普通消费者构成资源压力，同时也让全球半导体供应链的高度集中风险更加凸显。

**「社区讨论」** 评论区讨论了半导体供应链过度集中于单一荷兰供应商的潜在脆弱性，并指出高带宽内存占用了大量先进产能，导致普通消费者和小微企业难以获取同等水平的创新硬件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://ai-tldr.dev/releases/epoch-nvidia-euv-capacity-share/">Epoch AI — Nvidia&#x27;s AI chips use 6–9% of world EUV capacity ...</a></li>

</ul>
</details>

**标签**: `#hardware`, `#artificial intelligence`, `#semiconductors`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称不会签署限制人工智能芯片出口的法案](https://www.bbc.co.uk/news/articles/cr4ggw79p2qvo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

美国当选总统特朗普表示，尽管他认为一项关于对人工智能芯片出口施加严格限制的法案会损害美中关系，但他仍会允许该法案在没有他签字的情况下通过并生效。

rss · BBC Business · 12月27日 22:57

**「背景」** 人工智能芯片出口限制是美国政府旨在控制关键技术流向特定国家的技术贸易政策的一部分。

**「影响」** 相关科技企业和半导体制造商将面临更明确的出口合规要求，这可能会对涉华芯片供应链和国际贸易产生实质性影响。

**标签**: `#artificial intelligence`, `#export controls`, `#us-china relations`, `#technology policy`

---
{% endraw %}
