---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Morris 蠕虫原始源代码在 38 年后被恢复](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌称攻击者复制 Gemini 4 Hydrogen 与 Carbon 模型代码](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 移除 Claude 桌面端未披露的设备扫描模块](#item-tech-news-3) ⭐️ 7.0/10

**AI 创作者雷达**
1. [OpenAI 称可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用](#item-ai-creator-1) ⭐️ 7.0/10
2. [Telegram 开源 TinyASR 多语言语音识别模型](#item-ai-creator-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Morris 蠕虫原始源代码在 38 年后被恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

Stratosphere IPS 的一项档案恢复工作重建了 Morris 蠕虫的原始源代码及相关材料，并在 40C3 的演讲中公布了原始代码。此时距该蠕虫最初传播已 38 年。项目称恢复内容包含原始二进制、反编译材料和多个蠕虫版本，使研究者得以直接对照原始实现，而不只依赖既有分析。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫于 1988 年执行，是网络安全史上的早期重大事件；此前的公开报告被认为不完整或有误，因为一直没有研究者见过其原始源代码（tool-2-1）。这次工作被描述为近乎考古的追查，目标不仅是蠕虫本身，还包括此前被忽略的相关材料（tool-2-3）。

**「影响」** 对研究者和安全史学者而言，原始源码与多个版本的可获得性，使他们能直接核对既有二进制和反编译分析中的差异，而不只依赖二手报告。

**「社区讨论」** 研究者在评论中表示，演讲时间有限，完整故事尚未讲完，希望以后能补充。另一位评论者根据文中“约 300 个文件”的说明提醒，这个包还包含原始二进制、Berkeley 反编译、加密文件、程序、文章和信件，因作者做过 tar 备份才有 6 个版本；因此“缺失”的文件可能只是没有公开，不能单凭文件数判断源码是否完整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/">[40c3] Hunting for the Worm: The Recovery of the Morris Worm ...</a></li>

</ul>
</details>

**标签**: `#Morris Worm`, `#source code recovery`, `#cybersecurity history`, `#reverse engineering`, `#archival research`

---

<a id="item-tech-news-2"></a>
### [谷歌称攻击者复制 Gemini 4 Hydrogen 与 Carbon 模型代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌表示，一名攻击者复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个模型的代码，并以“未授权外流”为题公开了这起事件。据社区评论引述的公告措辞，谷歌称“更广泛地看”，其已看到多起试图访问、蒸馏或外流谷歌及其他 AI 公司模型代码的行为。现有材料未给出被复制内容的范围、攻击者身份或入侵路径等技术细节，也未说明是否涉及用户数据。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌博客与媒体报道称，入侵发生在 2026 年 12 月 24 日至 25 日，目标是托管 Gemini 模型的独立云测试环境；攻击者利用一个涉及员工凭证的漏洞，取得两个“已广泛提供”的模型版本的代码副本，随后安全团队阻止了其访问。

**「影响」** 对同样把模型或训练资产托管在测试环境中的 AI 团队而言，这起事件说明测试环境也可能成为模型代码外流的入口，仅保护生产系统并不足以覆盖风险，因为已被复制的代码无法收回。

**「社区讨论」** 有评论者对谷歌安全团队以往阻断入侵的记录持肯定态度，但同时担忧零信任等流程未能阻止此次外流；也有人质疑谷歌为何要主动公开一起未影响用户数据的入侵（ljoshua、giwook）。另有评论根据公告措辞判断“模型代码”更可能指权重而非其他可蒸馏内容（rcr-anti），并把此事放到前沿实验室收紧访问权限、而开源权重模型被怀疑提取前沿权重的背景下讨论（gnfargbl）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Google says hackers stole code linked to Gemini AI models ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Google`, `#Gemini`, `#AI intellectual property`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [Anthropic 移除 Claude 桌面端未披露的设备扫描模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

Anthropic 已从 Claude 桌面应用中移除名为 Umber Finch 的未披露模块，使用该桌面客户端的用户不再运行这一组件。发现该模块的开发者称，它对其 PC 执行了 153 次本机系统查询，并生成包含 136 个数据字段的报告；事件随后引发了对遥测、设备指纹和反欺诈用途的隐私争议。

hackernews · frabjoused · 12月29日 11:12 · [社区讨论](https://news.ycombinator.com/item?id=51101985)

**「背景」** 桌面软件常通过系统配置检查来确认兼容性，但设备指纹和反欺诈检查会采集更多硬件、系统与活动特征，以识别滥用或自动化行为。ForkLog 报道称，Anthropic 将该模块描述为反欺诈实验，并承认代码可访问的信息超出必要范围。

**「影响」** 对使用 Claude 桌面版的用户，直接变化是该模块被移除；但现有信息未说明其生成的设备报告是否曾上传或留存，因此在受管或敏感设备上部署的组织应核对客户端的遥测与数据保留策略。

**「社区讨论」** robertclaus 质疑社区反应为何如此强烈，认为可远程切换的功能开关、系统配置检查、聚合遥测和机器人检测在桌面应用中并不罕见；pyronite 也认为这更像反欺诈设备指纹采集。rawsyn 与 AnthonyCregan 则分别称其更像恶意软件，后者表示已卸载 Claude 桌面版，stavarotti 还质疑报道特意点出“中国开发者”的用意。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/anthropic-removes-data-collection-module-from-claude-desktop/">Anthropic Removes Data Collection Module from Claude ... | ForkLog</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic Claude`, `#telemetry`, `#device fingerprinting`, `#software security`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [OpenAI 称可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 12 月 28 日称，用户可在 iPhone 上通过 Codex Cloud 直接构建并预览 iOS 应用，无需配置 Xcode。OpenAI Developers 的演示显示，用户在桌面端或移动端描述需求后，可在对话旁看到实时预览并迭代；输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增 Flip 按钮。但目前该说法仅见社交平台帖子和演示，官方文档、可用范围、限制条件及独立验证均缺失。

telegram · zaihuapd · 12月29日 02:35

**「内容角度」** 可做角度：把这条演示当作一个待核实的开发工作流变化来写，逐条列出需要向 OpenAI 求证的具体问题，例如该能力是否需要桌面端配合、预览在 iPhone 上如何呈现、对签名和真机的要求是什么；同时区分已展示的流程与尚未公开的限制。

**标签**: `#OpenAI Codex`, `#iOS开发`, `#AI编程`, `#移动开发`, `#无Xcode工作流`

---

<a id="item-ai-creator-2"></a>
### [Telegram 开源 TinyASR 多语言语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 发布了开源语音识别库 tinyasr，其中内置 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。该模型被描述为可在手机、电脑和浏览器（WebAssembly）上运行，并且任何人都可以免费在自己的项目中使用。Telegram 创始人 Pavel Durov 称，该模型在 Hugging Face 全类别中排名第一，也是 75 种语言中最好的端侧语音转文字模型，但这些排名说法目前缺少独立基准验证。

telegram · zaihuapd · 12月29日 16:11

**「为何值得关注」** 这是 Telegram 新开源的语音识别项目，开发者和端侧应用团队现在可以直接获取代码与模型并进行测试；不过，性能排名仍属于创始人的主张，实际效果还需等待独立评测确认。

**「内容角度」** 可做角度：围绕“30–38 MiB、覆盖 75 种语言”与“排名第一但尚无独立验证”之间的落差，设计可复现的端侧多语言 ASR 对比测试，并重点记录模型体积、延迟、语言覆盖和实际准确率，而不是直接引用官方排名。

**标签**: `#开源语音识别`, `#端侧AI`, `#多语言ASR`, `#Telegram`, `#模型量化`

---
{% endraw %}
