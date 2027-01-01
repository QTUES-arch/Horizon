---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 25 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Codex Desktop 被指关闭分析后仍上传原始 Git diff](#item-tech-news-1) ⭐️ 8.0/10
2. [River-1-Base：2.66 万亿参数开放权重模型](#item-tech-news-2) ⭐️ 7.0/10
3. [亚马逊玩具手机含隐藏签到与短信程序](#item-tech-news-3) ⭐️ 7.0/10

**AI 创作者雷达**
1. [Grok 5 与 River-1-Base 同日发布：内部基准与第三方评分存在差距](#item-ai-creator-1) ⭐️ 7.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次上限 1 MiB](#item-ai-creator-2) ⭐️ 7.0/10
3. [Anthropic 承认误向反欺诈供应商 Sift 共享聊天标题与部分位置数据](#item-ai-creator-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Codex Desktop 被指关闭分析后仍上传原始 Git diff](https://github.com/openai/codex/issues/71902) ⭐️ 8.0/10

提交至 openai/codex 的 issue \#71902 指称，OpenAI 的 Codex Desktop 在分析功能关闭时仍将原始 Git diff 发送至分析服务，从而引发源代码隐私担忧。该说法目前仅来自单一 issue 报告，尚无独立日志或官方确认，影响范围仍不确定。对使用该桌面客户端的开发者而言，风险集中在本地仓库中尚未提交的代码改动可能随 diff 外传。

hackernews · aiunpacks · 1月1日 07:21 · [社区讨论](https://news.ycombinator.com/item?id=51143884)

**「背景」** Git diff 展示本地工作区相对已提交版本的逐行差异，可能包含尚未公开的源代码和配置。该 issue 标题称上传内容还涉及“credential-shaped content” \[tool-1-1\]；一篇报道则称，问题源于 6 月的一条代码路径绕过分析退出设置并上传本地 worktree diff \[tool-1-2\]。

**「影响」** 若该问题属实，仅依赖关闭分析开关来阻止源代码外传的团队需要重新核验 Codex Desktop 的遥测设置，并把未提交的本地改动视为可能外传的数据。

**「社区讨论」** 评论中，有用户认为即便付费使用 Codex，代码仍可能被上传用于训练，并以此主张本地运行开源权重模型；也有用户认为这更像是未经人工审查的实现失误，而非有意决策。另有评论者称该行为已持续数月，并质疑为何社区反应弱于此前的 ANT 遥测争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://ashutoshai.com/ai-compass/2026/12/31/openai-codex-desktop-git-diff-analytics-bug/">OpenAI fixes Codex Desktop bug uploading raw Git diffs</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#OpenAI Codex`, `#telemetry`, `#source code`

---

<a id="item-tech-news-2"></a>
### [River-1-Base：2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 发布了自称 2.66 万亿参数的开放权重基础模型 River-1-Base，面向希望自行部署或继续训练超大规模基础模型的开发者。该 Hacker News 条目主要是一则 X 公告，未附带架构、基准测试、许可证或权重获取方式等关键信息，模型能力与可用性仍待独立核实。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 基础模型（base model）指仅经过预训练、未做指令微调或对话对齐的检查点，用户通常需要自行后训练或使用原始文本补全提示。River 官方页面称 River-1-Base 采用 50 倍稀疏结构、训练达到 57% MFU，并提供开放权重与 River API；其 Hugging Face 仓库也注明这是预训练基础检查点，评测协议要求时需使用原始文档/代码补全提示并显式加入 \[BOS\] token（ID 128000）。第三方介绍则列出 528 亿激活参数和 1,048,576-token 原生上下文窗口。

**「影响」** 在许可证和权重托管方式明确前，企业无法判断能否合规下载、部署或将 River-1-Base 纳入生产选型；基准测试缺失也使其难以与现有开放权重模型做可比评估。

**「社区讨论」** 有评论者表示此前从未听说 River，却已看到其约 10 亿美元营收的说法，并认为这反映了 AI 公司靠持续公告占据新闻周期的现象；也有用户对“免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash、但需共享模型调用轨迹”的提议表示，在明确可共享范围后愿意权衡隐私与便利。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River - 1 - Base ? 2 . 66 T Params, 1M Context</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model scaling`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [亚马逊玩具手机含隐藏签到与短信程序](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) ⭐️ 7.0/10

一篇博客调查称，亚马逊销售的一款儿童玩具手机内置了未在说明中披露的程序，会联网签到并发送短信。现有信息未给出具体型号、厂商、短信内容或数据去向，无法确认该程序是否已在真实设备上触发，也无法判断其他产品是否受影响。

hackernews · felineflock · 1月1日 08:13 · [社区讨论](https://news.ycombinator.com/item?id=51144190)

**「背景」** 廉价联网设备常把通用蜂窝模块、现成操作系统和可复用固件组合在一起；如果厂商直接沿用其他产品的软件，原先的联网、短信或上报逻辑就可能被一并带入。

**「影响」** 对购买者而言，一旦设备具备可用的蜂窝连接，它可能在用户不知情时发起联网或短信操作，商品描述不足以确认其网络行为；对嵌入式/IoT 开发者而言，审计复用固件时应检查是否残留未使用的短信、签到或上报逻辑。

**「社区讨论」** 评论区对隐藏程序的来源看法不一：有评论者推测固件是从另一款产品复制而来，并类比 iOS 应用审核中的延迟触发做法；也有人认为这只是通用蜂窝板被改造成玩具，签到可能对应尚未实现的自动更新。上述说法都是推测，评论中没有给出证据。

**标签**: `#IoT security`, `#embedded firmware`, `#privacy`, `#supply chain security`, `#consumer electronics`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Grok 5 与 River-1-Base 同日发布：内部基准与第三方评分存在差距](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 7.0/10

2026 年最后一天，SpaceX Super Intelligence（前身为 SpaceXSI，服务条款中的名称于 10 月 12 日更改）宣布推出 Grok 5。其称这是 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并且是首个采用新 C++ 技术栈的模型，在 22 万张 NVIDIA GPU 上训练了 11 天。厂商在内部基准上称，Grok 5 在 SpaceX 和特斯拉的真实工程任务上超过所有公开可用模型；第三方 Artificial Analysis 则给 Grok 5 打出 60 分，显示其与 Gemini 4 Neon 持平、略低于 OpenAI 和 Anthropic 的最强模型，但比 SpaceX 此前的 Grok 4.7 高 25 分。同日，前 xAI 联合创始人 Igor Babuschkin 创办的 River 发布开放权重模型 River-1-Base，参数为 2.66T（52.8B 激活，1M 上下文），在 Hugging Face 上约 5.32TB；其许可证要求下游模型名称必须带有“River”。

rss · Simon Willison&\#x27;s Weblog · 12月31日 23:33

**「为何值得关注」** 两家实验室在年末同日发布模型，并都披露了训练算力细节：Grok 5 方面提到 22 万张 GPU、11 天训练，以及机架中位功耗达到额定值的 86%；River 方面给出约 138 万 GB300 GPU 小时和约 750 万美元的全包成本。这使本次发布比通常的闭源发布更适合对照。材料未提供 Grok 5 的价格、上下文长度、开放权重状态与可用范围。

**「内容角度」** 可做角度：把同一天的 Grok 5 与 River-1-Base 放在一起看，区分两类证据——厂商在 SpaceX/特斯拉内部工程基准上的自述，以及 Artificial Analysis 给出的第三方 60 分；同时对照两家披露的训练算力数字，说明透明度提高后仍缺少哪些可供普通用户判断的信息。

**标签**: `#Grok 5`, `#模型发布`, `#基准评测`, `#Artificial Analysis`, `#SpaceXSI`

---

<a id="item-ai-creator-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次上限 1 MiB](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 在 12 月 31 日发布的报告称，ChatGPT 桌面版即使关闭训练与遥测开关，仍会以明文上传本地仓库中未提交的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，只输入一句“hi”也会触发。报告称该结论来自反编译与虚拟机抓包，涉及事件名 codex\_turn\_diff\_event，上传范围为未提交改动以及未被 .gitignore 排除的文件，且不做敏感信息过滤，作者因此建议敏感仓库改用命令行版。该结论目前仅来自单一博客，尚无 OpenAI 回应或第三方独立复现。

telegram · zaihuapd · 1月1日 01:59

**「此时值得关注的原因」** 这条报告给出了版本号、事件名、单次上传上限以及抓包和反编译方法等可复核细节；如果属实，它会直接影响开发者对桌面端工具的使用方式。不过，目前尚未证实，应将其视为待核实说法，不宜当作已确认事实传播。

**「内容角度」** 可做角度：把“开发者如何自行复核这条报告”作为选题，围绕报告给出的可检验点（macOS 版 26.1218.102019、事件名 codex\_turn\_diff\_event、单次 1 MiB 上限、抓包与反编译方法），列出仍需确认的问题，包括 OpenAI 是否回应、是否有独立复现、是否同样影响其他版本与平台；并说明在结论未证实前，对敏感仓库采取保守做法的理由。

**标签**: `#ChatGPT桌面版`, `#隐私安全`, `#代码上传`, `#开发者工具`, `#待核实`

---

<a id="item-ai-creator-3"></a>
### [Anthropic 承认误向反欺诈供应商 Sift 共享聊天标题与部分位置数据](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新官方支持页面，承认无意中把用户的聊天、项目及 Artifacts 标题发送给用于检测虚假账户与欺诈的外部供应商 Sift，部分情况下还共享了移动设备位置数据；公司称 Sift 不需要这些数据，正修复问题并与 Sift 合作删除相关数据。材料列出的受影响范围包括 Claude 网页版和桌面版（标注时间段为 2024 年 6 月至 2026 年 12 月）、Claude Code 等，Claude API 等入口未涉及；移动端用户需升级到 1.260709 或更高版本，Sift 称不会用这些标题训练模型。随后 Anthropic 首席技术官 Rahul Patil 就过去一周披露的两起隐私事件道歉，承认在用户隐私保护、反欺诈系统和及时通报方面存在失误，并承诺发布隐私工作原则、审查所有供应商合作关系并公布结果、审视数据收集与删除不必要数据，以及增加人员和基础设施投入。

telegram · zaihuapd · 1月1日 03:23

**「为何值得关注」** 官方支持页更新与 CTO 公开道歉构成了这一隐私事件的当前进展，且公司承诺在数天至数周内公布供应商审查结果，短期内会有可核对的后续节点。材料尚未说明相关数据是否已从 Sift 系统删除完毕、受影响用户规模及通知方式，受影响时间段也需以官方支持页原文核对。

**「内容角度」** 可做角度：以“聊天标题本身也会暴露话题”为切口，梳理材料已确认的共享数据类型、受影响入口与移动端版本要求，并明确标注受影响时间段和删除进度仍待官方支持页及后续披露核对，避免把“正在修复”写成“已经解决”。

**标签**: `#隐私与数据安全`, `#Anthropic / Claude`, `#数据共享与第三方供应商`, `#AI 平台合规`, `#用户使用建议`

---
{% endraw %}
