---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 34 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [存在 26 年的 glibc 漏洞可让本地用户无密码取得 root 权限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 独立浏览器引擎推出 Windows Alpha](#item-tech-news-2) ⭐️ 7.0/10
3. [用代码击败神经网络的路线之争](#item-tech-news-3) ⭐️ 7.0/10
4. [特制转义序列可对终端模拟器进行指纹识别](#item-tech-news-4) ⭐️ 7.0/10

**AI 创作者雷达**
1. [Helen Toner 敦促 Google 澄清模型权重是否被窃](#item-ai-creator-1) ⭐️ 7.0/10
2. [阿里发布 Qwen-Audio-4 语音模型系列，TTS 宣称两项榜单第一](#item-ai-creator-2) ⭐️ 7.0/10
3. [报道称甲骨文拟向博通借款至多 157 亿美元采购 OpenAI 定制芯片并回租](#item-ai-creator-3) ⭐️ 7.0/10
4. [小米发布具身模型 Xiaomi-Robotics-2，称可连续作业 20 小时](#item-ai-creator-4) ⭐️ 7.0/10
5. [报道称 SpaceX 工程师被指用 Claude 训练 Grok，Anthropic 切断访问并取得审计权](#item-ai-creator-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [存在 26 年的 glibc 漏洞可让本地用户无密码取得 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

据 wakefield.co 报道，一个存在约 26 年的 glibc 漏洞可让本地用户在不提供密码的情况下取得 root 权限，并引起社区关注。社区讨论把问题指向环境变量与字符集名称的处理，但当前条目未附完整技术细节或受影响版本，实际影响范围仍需以厂商公告为准。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** Linux 在安全执行模式（AT\_SECURE）下会限制传给程序的运行环境，防止调用者影响特权程序的行为。该问题被追踪为 CVE-2026-136270（CVSS 7.8），据报影响 glibc 2.2 至 2.44：glibc 未在 AT\_SECURE 模式下从传给程序的运行环境中移除 OUTPUT\_CHARSET。Wakefield 的页面称 glibc 已于 2026 年 12 月 8 日修复。

**「影响」** 这让受影响系统上的本地用户可借助 setuid 程序提升权限；Ubuntu 和 Debian 已提供 glibc 修复，管理员应通过发行版更新尽快升级。

**「社区讨论」** 评论者 BoppreH 将问题归因于 glibc 在环境变量黑名单、字符集名称解析和以 NUL 分隔的列表上的一系列字符串操作，认为这类设计放大了漏洞面；WalterBright 则主张 printf 格式字符串应禁用 %n，并称 D 编译器会检查格式参数且不允许在 @safe 代码中使用它。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Ladybird 独立浏览器引擎推出 Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 的独立浏览器引擎现已提供 Windows Alpha 版本，Windows 用户可以直接下载试用。该版本仍处于早期测试阶段，主要面向愿意试用和反馈的用户。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** 根据项目此前公布的信息，Ladybird 于 2026 年 11 月 23 日面向 macOS 和 Linux 发布首个公开 alpha，当时 Windows 支持被列为后续计划。此次发布的 Windows 版本仍属 alpha 构建，延续了该项目分阶段扩展平台支持的做法。

**「影响」** 对 Windows 用户而言，最直接的变化是可在本机试用这一独立引擎；但 Alpha 定位意味着现阶段更适合兼容性测试和反馈，而不是替代成熟浏览器的日常使用。

**「社区讨论」** 多名评论者对独立引擎表示欢迎，认为更多浏览器引擎有利于生态多样性；一名用户称首次启动时未观察到立即产生的出站请求。也有用户报告被部分网站当作机器人拦截，并猜测这与非主流 User-Agent 有关，另有人希望浏览器优先允许用户覆盖网页样式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird Ladybird Browser – Independent Open-Source Web Browser Ladybird Browser Alpha: Independent Engine, Extension Support ... Ladybird Browser Alpha: Engine Benchmarks &amp; Caveats Ladybird Browser Alpha Launches for macOS and Linux: Windows ... Ladybird browser&#x27;s first downloadable alpha is surprisingly ...</a></li>

</ul>
</details>

**标签**: `#browsers`, `#open-source`, `#web-engines`, `#Ladybird`, `#desktop-software`

---

<a id="item-tech-news-3"></a>
### [用代码击败神经网络的路线之争](https://trinkle23897.github.io/beating-neural-nets/) ⭐️ 7.0/10

一篇题为《Beating Neural Nets with Code》的文章在 Hacker News 引发讨论，核心是能否用显式代码、逻辑规则或程序合成来复现甚至超越神经网络，并涉及 GPU 硬件约束和替代性 AI 表示。文章目前是概念性论证：现有材料没有给出可复现的实现或实测性能，不能视为已获验证的突破。

hackernews · piyh · 12月30日 06:35 · [社区讨论](https://news.ycombinator.com/item?id=51115249)

**「背景」** 神经网络通常由权重矩阵和非线性激活函数组成，而显式代码路线用 if-then-else、布尔规则或搜索得到的程序直接描述输入到输出的映射。评论指出，这类“专家系统”思路在计算史上已被反复提出和放弃，而 GPU 对矩阵运算的高效支持使神经网络成为当前主流。

**「影响」** 对希望提高模型可解释性或降低对 GPU 依赖的团队，显式规则和程序合成意味着可以逐条检查和修改决策路径，而不必只依赖权重矩阵；但评论中的历史教训和缺乏实测结果都表明，这仍是研究方向，不能作为生产替换依据。

**「社区讨论」** 评论区的主要分歧在于神经网络是否会被代码路线取代：有人主张神经网络本质上是嵌套 if-then-else 的高效矩阵编码，其成功源于 GPU 的“硬件彩票”，并援引 Wolfram 2024 年将神经网络离散化为布尔规则阵列的工作作为佐证。另一方则认为无约束潜空间中的函数表征仍有价值，且专家系统式路线在历史上已多次被放弃。

**标签**: `#neural networks`, `#program synthesis`, `#interpretability`, `#hardware lottery`, `#AGI`

---

<a id="item-tech-news-4"></a>
### [特制转义序列可对终端模拟器进行指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 的一场演讲展示，终端模拟器在接收数 KB 精心构造的转义序列时会泄露可用于识别其软件的信息，并演示了客户端泄露。演讲视频已发布，评论中有人贴出可自行尝试的在线指纹演示。具体能提取多少信息取决于终端实现，现有材料主要是演讲和演示而非厂商公告。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器需要解释颜色、光标移动等转义序列，其中部分序列会触发光标位置报告（CPR）等自动应答；外部程序可以观察这些应答的内容与延迟。搜索结果中的演讲简介也指出，终端转义序列长期存在安全问题，这使得它们成为可被滥用的指纹面。

**「影响」** 对于通过 SSH 连接远程主机或运行不受信任程序的用户，终端的可观察应答可能把模拟器实现暴露给对端；评估隐私时，应把响应内容、延迟和字符宽度处理与 TERM 变量一并考虑。

**「社区讨论」** 有评论者称自己研究该问题多年，并列出 Unicode 字符宽度测量和光标位置报告响应延迟作为识别终端模拟器的信号；另一位评论者则称自己使用 9term 和 Acme，而不是常规终端模拟器，因此几乎不泄露信息。还有评论者称赞客户端泄露演示并询问指纹识别代码是否会公开，另有人给出在线演示仪表盘链接。

<details><summary>参考链接</summary>
<ul>
<li>Ryan Castellucci (they/them) :nonbinary_flag: 40C3 (@ryanc@infosec.exchange)</li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Helen Toner 敦促 Google 澄清模型权重是否被窃](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

Simon Willison 引述 Helen Toner 对 Google 一则安全公告的回应。该公告题为“Unauthorized exfiltration from a testing environment”（测试环境发生未授权外泄），Helen Toner 认为公告措辞含糊，如果模型权重并未被窃，Google 应立即明确说明；否则，外界会认为权重可能已被拿走。她指出，若确有其事，这将是已知首例头部 AI 公司模型权重被窃事件。据现有材料，Google 公告只确认测试环境出现未授权外泄，权重是否被取走仍未得到证实。

rss · Simon Willison&\#x27;s Weblog · 12月30日 12:44

**「为何值得关注」** 该质疑紧接 Google 公告之后提出，把“测试环境未授权外泄”与“模型权重被窃”两个事实层级摆到台面上；公告本身没有给出明确答案，此事仍可能随 Google 的进一步说明而变化，但截至目前的影响仍属推断。

**「内容切入角度」** 可做角度：以事实层级为线索，逐项区分 Google 公告已确认的内容（测试环境出现未授权外泄）、Helen Toner 的公开质疑，以及尚未证实的部分（权重是否被取走），说明何种表述可以支持“权重被窃”的判断。

**标签**: `#AI安全`, `#Google Gemini`, `#模型权重泄露`, `#企业透明度`, `#行业评论`

---

<a id="item-ai-creator-2"></a>
### [阿里发布 Qwen-Audio-4 语音模型系列，TTS 宣称两项榜单第一](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

据 Telegram 转述 IT 之家的消息，阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，包含实时交互（Live）、语音合成（TTS）和语音识别（ASR）三款，部分后训练在自研平头哥真武 810 芯片上完成。报道称 TTS 模型在 Artificial Analysis 榜单的语音合成与声音复刻两项排名中位列全球第一，并支持 138 种语言和 24 种方言，中文错误率为 2.16%。三款模型已通过千问 AI 平台提供 API，其中 Live 的调用价格低至每分钟 0.18 元。上述内容目前只见于转述，尚未见到阿里原始公告或 Artificial Analysis 榜单的核验，语言覆盖范围、错误率与“全球第一”的统计范围也未说明。

telegram · zaihuapd · 12月30日 07:04

**「为何值得关注」** 该系列同时覆盖实时交互、语音合成与语音识别，是阿里一次集中发布语音模型，并给出语言覆盖范围、中文错误率与 API 定价，这些可验证数据比单一性能宣传更便于跟进。但“两项全球第一”目前只来自转述，尚未有榜单或官方公告证实。

**「内容切入角度」** 可做角度：围绕“两项全球第一”这一说法，对照 Artificial Analysis 榜单与千问平台 API 文档，逐项核对榜单统计范围、138 种语言与 24 种方言的支持范围、2.16% 中文错误率的测试范围，以及每分钟 0.18 元对应的模型与计费条件，并说明哪些说法目前仍只有单一来源。

**标签**: `#阿里`, `#Qwen-Audio-4`, `#语音合成`, `#语音识别`, `#API定价`

---

<a id="item-ai-creator-3"></a>
### [报道称甲骨文拟向博通借款至多 157 亿美元采购 OpenAI 定制芯片并回租](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 芯片，并可将这些芯片租给 OpenAI。报道称两家公司在监管文件中披露的相关条款一致，但文件未点名对方公司或芯片，甲骨文、博通与 OpenAI 均未公开确认这笔安排。该安排涉及定制芯片设计、资金借入与算力回租三个环节，影响面覆盖 AI 算力供应链及相关融资结构。

telegram · zaihuapd · 12月30日 07:31

**「可做角度」** 可做角度：以“报道称、条款未点名”为框架，拆解这笔至多 157 亿美元的借款如何把芯片采购与回租给 OpenAI 绑定在同一安排里，并明确列出目前无法确认的部分：借款方与芯片型号是否确为博通和 Jalapeño、租约规模与期限、三方是否会正式确认。

**标签**: `#OpenAI`, `#博通`, `#甲骨文`, `#定制芯片`, `#AI基础设施融资`

---

<a id="item-ai-creator-4"></a>
### [小米发布具身模型 Xiaomi-Robotics-2，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，并称其为国内首个“真实场景开箱即用”的具身模型。小米称，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂拆料箱工位，它驱动两台机器人连续 20 小时自主作业，折叠 3294 个料箱。小米还称，用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述指标和“国内首个”等说法均来自小米表述，当前来源为 Telegram 聚合帖转引新浪财经，未见原始公告、评测集细节或第三方复核。

telegram · zaihuapd · 12月30日 11:40

**「关注理由」** 这条消息值得注意的地方在于，小米同时给出了评测成绩和工厂连续作业的具体数字，并宣布计划开源模型、提供 API；但“开箱即用”和“国内首个”目前仍是小米自身的说法，实际表现和开源时间表尚未得到外部验证。

**「可做角度」** 可做角度：把“78.1% 平均任务进度、54.2% 成功率、连续 20 小时折叠 3294 个料箱、五分之一微调数据”这些指标放在一起分析：它们分别衡量能力、可靠性和数据效率中的哪一部分；再追问小米仍缺少什么信息才能支撑“开箱即用”，包括评测任务如何选取、失败如何界定、机器人是否需要人工介入。

**标签**: `#小米`, `#具身智能`, `#机器人模型`, `#开源计划`, `#工业落地`

---

<a id="item-ai-creator-5"></a>
### [报道称 SpaceX 工程师被指用 Claude 训练 Grok，Anthropic 切断访问并取得审计权](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》报道，SpaceX 和特斯拉的工程师被指在 Grok 训练中使用了 Anthropic 的 Claude 模型。11 月，这些工程师收到内部通知，Anthropic 模型访问被立即禁用；SpaceX 数百名参与 Grok 训练的数据标注人员被要求停用外部 AI 模型，相关项目关闭。几天后，特斯拉恢复访问，部分 SpaceX 工程师也恢复，但参与 Grok 训练者被永久切断访问，Anthropic 获得审计权。报道未说明 Claude 的具体用途，包括是用于蒸馏、生成训练数据还是标注；本条信息经 Telegram 二手转述，原文细节有待核对。

telegram · zaihuapd · 12月30日 15:59

**「为何值得关注」** 这条报道之所以值得关注，主要在于它引发了对既有模型服务条款执行机制的讨论。材料显示，访问限制与审计权是在投诉后实际发生的安排，涉及对外部模型的使用边界；至于报道中“用 Claude 训练 Grok”的具体做法和性质，目前仍属未经核实的指控。

**「可做角度」** 可做角度：以“模型服务条款如何真正执行”为主线，梳理报道中已确认的动作，包括访问被切断、标注项目关闭、恢复访问有条件、Anthropic 获审计权；同时明确标出报道未交代和未核实的内容，即 Claude 的用途、合同条款细节、双方回应；再讨论依赖外部模型做数据工作的团队会遇到哪些实际约束。不要直接下“蒸馏”或“违规”的结论。

**标签**: `#Anthropic`, `#xAI`, `#Grok`, `#AI服务条款与合规`, `#训练数据`

---
{% endraw %}
