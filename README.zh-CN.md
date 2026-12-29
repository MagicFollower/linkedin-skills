<p align="center">
  <img src="assets/linkedin-skills-hero.png" alt="12 个面向 Claude Code 与 Codex 的 LinkedIn 营销技能 — 开源、MIT 协议" width="900" />
</p>

# LinkedIn 营销技能集（Claude Code 与 Codex 版）

<p align="center">
  <a href="https://github.com/hesreallyhim/awesome-claude-code"><img src="https://awesome.re/mentioned-badge.svg" alt="收录于 Awesome Claude Code"></a>
  <img src="https://img.shields.io/github/v/release/sergebulaev/linkedin-skills?color=1E40AF&label=release" alt="最新版本">
  <img src="https://img.shields.io/badge/Claude_Code-Compatible-D97757?logo=anthropic&logoColor=white" alt="兼容 Claude Code">
  <img src="https://img.shields.io/badge/Codex-Compatible-111827" alt="兼容 Codex">
  <img src="https://img.shields.io/badge/Claude-Skills-8A63D2" alt="Claude Skills">
  <img src="https://img.shields.io/badge/License-MIT-22C55E.svg" alt="MIT 协议">
  <img src="https://img.shields.io/github/stars/sergebulaev/linkedin-skills?style=social" alt="GitHub Stars">
  <img src="https://img.shields.io/badge/PRs-welcome-F59E0B.svg" alt="欢迎 PR">
</p>

**为 LinkedIn 打造的 Claude 技能。** 12 个 Claude Code 与 Codex 技能，用你自己的语气撰写 LinkedIn 帖子、评论和回复。它们负责起草内容、剔除 AI 痕迹，并在任何内容发布之前等待你的批准。无需会写代码。

> **还活跃在其他平台？** 同一个团队也为这些平台推出了配套的技能包：[X (Twitter)](https://github.com/sergebulaev/x-skills) · [Instagram](https://github.com/sergebulaev/instagram-skills) · [YouTube](https://github.com/sergebulaev/youtube-skills) · [TikTok](https://github.com/sergebulaev/tiktok-skills) · [Threads](https://github.com/sergebulaev/threads-skills) · [Facebook](https://github.com/sergebulaev/facebook-skills)。同一套语气引擎，同样的"先批准再发布"流程。

[English README](README.md)

## 安装

按你使用 Claude Code 或 Codex 的方式任选其一：

### Codex CLI

```bash
codex plugin marketplace add sergebulaev/linkedin-skills
codex plugin add linkedin-skills@linkedin-skills
```

想在发布改动之前测试本地克隆：

```bash
git clone https://github.com/sergebulaev/linkedin-skills.git
cd linkedin-skills
codex plugin marketplace add .
codex plugin add linkedin-skills@linkedin-skills
```

### claude.ai（网页版）

1. 打开 [claude.ai](https://claude.ai)，点击侧边栏的 **Customize**（自定义）
2. 切换到 **Plugins**（插件）标签
3. 点击 **Add**（添加）
4. 选择 **Add marketplace**（添加市场）→ **Add from a repository**（从仓库添加）
5. 粘贴 `sergebulaev/linkedin-skills` 并同步
6. 在 **Discover**（发现）中找到本插件，点击 **Add**
7. 完成。之后你询问 LinkedIn 相关问题时，技能会自动激活。

> 注意：Skills/Plugins 需要付费的 Claude 订阅方案（Pro、Max、Team 或 Enterprise），且需开启代码执行。

### Claude Desktop（Mac / Windows）

1. 打开 Claude Desktop
2. 点击左侧边栏的 **Customize**，切换到 **Plugins** 标签
3. 点击右上角的 **Add** 下拉菜单，选择 **Add marketplace**
4. 选择 **Add from a repository**，粘贴 `sergebulaev/linkedin-skills`，然后同步
5. 切换到 **Discover** 标签，在列表中找到本插件
6. 点击插件卡片上的 **+** 完成安装
7. 切回 **Yours**（你的）标签，确认插件已列出且处于启用状态
8. 完成。新建一个对话，让 Claude 写一篇 LinkedIn 帖子试试。

> 最容易踩坑的是第 5 步和第 7 步的标签切换：同步市场后，插件会进入目录（**Discover**），而不是你的已安装列表（**Yours**）。第 6 步的 **+** 在插件卡片本身上，不在分区标题旁边。

### OpenClaw

1. 打开你的 OpenClaw 工作目录
2. 把技能克隆进去：
   ```bash
   git clone https://github.com/sergebulaev/linkedin-skills.git
   ```
3. 在 OpenClaw 设置中，把下面这段加入系统提示词：
   ```
   You have LinkedIn marketing skills in ./linkedin-skills/.
   For any LinkedIn task, read the relevant skills/*/SKILL.md first.
   Use lib/url_parser.py for URL parsing,
       lib/apify_client.py for reading posts / comments / engagers,
       lib/publora_client.py for publishing actions.
   ```
4. 完成。直接让 OpenClaw 写一篇 LinkedIn 帖子或评论即可。

### Claude Code（CLI / VS Code / JetBrains）

```
/plugin marketplace add sergebulaev/linkedin-skills
/plugin install linkedin-skills@linkedin-skills
```

也可以克隆仓库并直接把它作为工作目录打开——无需安装插件即可激活技能，这是 `/plugin` 不可用环境下的替代路线：

```bash
git clone https://github.com/sergebulaev/linkedin-skills.git
cd linkedin-skills
```

仓库自带 `.claude/skills/` 符号链接镜像，Claude Code 因此能自动发现全部 12 个技能。

**在 Windows 上**，除非 git 能创建符号链接，否则这些链接检出后会变成十二个单行文本文件；
创建符号链接需要开启开发者模式，或以管理员身份运行 shell 并执行 `git config core.symlinks true`。
不满足条件时，普通克隆不会加载任何技能。要么开启符号链接支持再克隆，要么用目录联接
（junction）替代镜像，联接无需管理员权限：

```cmd
for /d %s in (skills\*) do mklink /J .claude\skills\%~nxs ..\..\%s
```

### Hermes Agent

Hermes Agent（Nous Research）遵循 agentskills.io 开放标准，可直接加载 `skills/*/SKILL.md`。把技能包克隆到你的 Hermes 技能目录即可：

```bash
git clone https://github.com/sergebulaev/linkedin-skills.git ~/.hermes/skills/linkedin-skills
```

从 OpenClaw 迁移过来？`hermes claw migrate` 会自动导入这些技能。之后在任意 Hermes 聊天界面输入 `/<skill-name>` 即可调用。

### 任意 Agent（skills CLI）

一条命令，适用于 Claude Code、Codex、Cursor 以及任何能读取 SKILL.md 文件的 Agent：

```bash
npx skills add sergebulaev/linkedin-skills
```

> **觉得有用？[给仓库点个 Star](https://github.com/sergebulaev/linkedin-skills)。** 各类 Claude Code / Codex 精选目录按 star 数排序和筛选，一个 star 就是让下一个人发现这些技能的关键。这是我们唯一的请求，无需注册、无需留邮箱。

## 你能做什么

安装完成后，直接向 Claude Code 或 Codex 提出 LinkedIn 相关需求即可，正确的技能会自动激活。

**写一篇帖子：**
> "帮我写一篇关于 AI 代理机构为何正在取代传统代理公司的 LinkedIn 帖子，要能火。"

**评论别人的帖子：**
> "评论这个帖子：https://linkedin.com/posts/... — 我想给出一个有深度的观点。"

**发布前检查草稿：**
> "帮我审计这篇帖子草稿的 AI 痕迹和算法问题：[粘贴你的文本]"

**逆向拆解爆款帖：**
> "这个帖子用了什么开头钩子公式？https://linkedin.com/posts/..."

**规划一周内容：**
> "制定一份 7 天 LinkedIn 内容计划。我是 B2B SaaS 创始人，目标受众是市场副总裁。"

**重写你的主页：**
> "把我的 LinkedIn 主页优化成能带来入站线索的样子：https://linkedin.com/in/yourname"

**教它你的规则，再用规则检查草稿：**
> "根据这三篇我自己写的帖子和它们的创作笔记，帮我建立评审规则：[粘贴]"
> "按我的规则评审这篇草稿：[粘贴]"
> "这是我实际发布的内容，从我的修改中学习：[粘贴]"

**为任意文本去除 AI 痕迹：**
> "把这段文字人性化：[粘贴 AI 生成的草稿]"

每个技能都会先给你看草稿，得到你的确认后才采取行动。未经批准，什么都不会被发布。

## 12 个技能

| 技能 | 功能 |
|---|---|
| **Post Writer（帖子写作）** | 按互动目标从 20 个经过验证的 2026 爆款钩子公式（排比复读、R.I.P. 讣告式、逐年转折、好奇缺口、情绪冷开场、受控 A/B、伪二选一，以及另外 13 个）外加创始人专属角度库中挑选，起草具备爆款潜质的帖子。基于你素材中不同的想法给出 2-3 个钩子；在你观点缺失处标注 `[MY TAKE]` 而不是替你编造；引用原文逐字保留。另有 `--mode transcript`（语音备忘录转帖子）和 `--mode pair`（你来写，它按 `[FIND]` / `[EXPAND]` / `[CHART]` 指令补位）两种模式 |
| **Comment Drafter（评论起草）** | 根据任意 LinkedIn 帖子的 URL 起草一条评论 |
| **Reply Handler（回复处理）** | 为任意评论起草回复，正确处理 LinkedIn 的两级楼层压平问题。也可以只给它帖子 URL，它会扫完整个评论区——每条一级评论及其回复——过滤掉低价值的，其余批量起草 |
| **Post Audit（帖子审计）** | 发布前对照 2026 算法规则与 AI 检测特征检查你的草稿 |
| **Humanizer（人性化改写）** | 去除人类读者和 LinkedIn 灌水过滤器会反应的 AI 痕迹：按段落密度打分的 2026 AI 高频词、揭秘式过渡句、短促碎片句堆叠、三连排比堆叠、表演式真诚；对破折号做限量而非禁绝。不承诺骗过检测器（没有任何改写能可靠做到）。内置三个子工具：AI 表情密度评分器、多检测器分歧测试器（GPTZero、Originality.ai、ZeroGPT、Sapling、Copyleaks，如实记录它们的分歧程度）、用于辩护风格选择的规则解释参考。此外还能建立你的评审规则（`--mode rubric-setup`）、在干净上下文中对照规则评审草稿（`--mode judge`）、从你的修改中学习规则（`--mode learn`），且永远等待你的确认 |
| **Hook Extractor（钩子提取）** | 从任意爆款帖中逆向还原钩子公式，返回一个可填入你自己主题的空白模板 |
| **Content Planner（内容规划）** | 生成 7 天计划：每日帖子主题、形式、钩子、发布时间和评论区目标 |
| **Engagement Monitor（互动监控）** | 两个只读工作流：(1) 跟踪你的评论串是否收到作者回复，在 6-24 小时窗口内起草跟进回复；(2) 拉取任意帖子的点赞者和评论者，按 ICP 契合度分组（同行 / 向往对象 / 潜在客户） |
| **Profile Optimizer（主页优化）** | 按 2026 转化模式重写你的头衔、关于、精选区和经历 |
| **Employee Advocacy（员工推广）** | 规划团队 LinkedIn 项目：14 天启动、发布节奏、品牌管控、ROI 追踪 |
| **Repurposer（跨平台改写）** | 把其他平台的内容（推文、推文串、YouTube 视频、博客、newsletter）改写成原生的 LinkedIn 帖子：为折叠线重新设计钩子、扩写到 900-1300 字符的甜区、把链接挪到首条评论、并跑一遍人性化改写 |
| **Interviewer（素材访谈）** | 对你做访谈并把答案存进故事库（Story Bank）：履历、带真实数字的凭据、转折点、伤疤、你愿意据理力争的立场。其他所有技能都会读取它，草稿不会再写到一半跟你要某个具体数字。也能针对单一话题做聚焦访谈，产出一条帖子骨架。它是唯一在你从没发过帖子时也能用的技能，因为它需要的是职业经历而非内容存档 |

## 为创始人打造

如果你是创始人，本技能包内置了专门的创始人层。你的真实瓶颈很少是曝光量，而是为数不多的高 stakes 读者：下一位投资人、下一位关键雇员、可能变成案例的设计伙伴。创始人层为这群窄受众优化"信任"，而非"展示量"。

- **10 个创始人角度**（`references/founder-topics.md`），均为可填空模板：重给品类定价、内容到销售管道、单一受众、稀缺出手的算术、不体面的押注、授权的边界、设计偶遇、闪避句测试、授权分界线、学习关口。每个角度都对应一个互动目标和一个钩子公式。
- **4 个结构性钩子公式（F17-F20）**，塑造帖子的论证逻辑：受控 A/B 轶事、伪二选一消解、轶事接证据桥、分叉曲线收尾。
- Content Planner 中的**创始人版内容计划**（信念 / 公开建设 / 算术 / 证据）。

只需告诉 Post Writer 你是创始人，或向 Content Planner 要一份"创始人计划"，技能就会优先调用这些内容。

## 社区技能

由他人基于本技能包的约定（同一套语气规则、同一套批准卡片流程、同样的 `Not for X (use Y)` 消歧句式）开发的独立技能。它们存放在作者的仓库中，因此核心保持 12 个技能、一条读写管线。安装方式与本包并列即可。

- [linkedin-outreach](https://github.com/smfardeen7/linkedin-skills/tree/add-linkedin-outreach-skill/skills/linkedin-outreach)，作者 [@smfardeen7](https://github.com/smfardeen7) — 起草 300 字符的好友申请附言（10 个场景模板），以及带天数间隔和终止规则的通过后跟进序列。仅起草：LinkedIn 没有好友申请或私信 API，由你粘贴发送。

自己也做了一个？提一个只增加一行内容的 PR。

## 可选：用 Apify 读取 LinkedIn 数据

其中四个技能（Comment Drafter、Reply Handler、Hook Extractor、Engagement Monitor）可以读取帖子正文、评论串、你自己最近的评论，以及任意帖子的点赞者或评论者。没有 Apify token 时，它们会退回到请你粘贴相应文本；有了 token，则自动抓取。

[Apify](https://console.apify.com/sign-up) 免费层每月赠送 $5 额度，按每 1000 条结果 $1-$5 的单价够你用很久。这些技能使用四个无需 cookies 的 actor：

| 用途 | Actor | 价格 |
|---|---|---|
| 按 URL 抓帖子正文 | `apimaestro/linkedin-post-detail` | $1 / 1,000 |
| 帖子的评论 + 回复 | `apimaestro/linkedin-post-comments-replies-engagements-scraper-no-cookies` | $5 / 1,000 |
| 你自己最近的评论 | `apimaestro/linkedin-profile-comments` | $5 / 1,000 |
| 任意帖子的点赞者 + 评论者 | `scraping_solutions/linkedin-posts-engagers-likers-and-commenters-no-cookies` | $5 / 1,000 |

配置：把 `APIFY_TOKEN=apify_api_...` 写进你的 `.env`。`lib/apify_client.py` 中的轻量客户端提供 `fetch_post`、`fetch_post_comments`、`fetch_user_recent_comments` 和 `fetch_post_engagers` 四个方法。

**在 claude.ai 上，请改用 Apify MCP 连接器而不是 token。** Python 客户端从环境变量读 `APIFY_TOKEN` 并需要运行进程，而 claude.ai 两样都不给技能。Apify 现已发布 MCP 服务器，读取能力在 claude.ai 上也可用。把下面地址添加为自定义连接器：

```
https://mcp.apify.com?actors=apimaestro/linkedin-post-detail,apimaestro/linkedin-post-comments-replies-engagements-scraper-no-cookies,apimaestro/linkedin-profile-comments,scraping_solutions/linkedin-posts-engagers-likers-and-commenters-no-cookies
```

首次使用时通过 OAuth 登录，密钥不落盘。请保留 `?actors=` 过滤参数：裸的 `https://mcp.apify.com` 还会把 `search-actors` 和 `call-actor` 交给 Agent，那两个工具能以任意价格运行 Apify Store 里的任何 actor。加上过滤的 URL 只暴露这四个，也不会自行挑选 actor。

连接器存在时技能会自动使用它，不存在时依然退回请你粘贴文本。细节与字段映射见 `references/mcp-read-layer.md`。

一位典型的创作者每天跑评论运营 + 每周做一次互动者分析，花费不超过 $2/月，远在免费额度之内。

## 可选：用 Publora 自动发布

默认情况下，技能只起草内容供你复制粘贴到 LinkedIn。如果你想让 Claude Code 或 Codex 直接发布到你的 LinkedIn（以及可选地同步到 X、Threads、Instagram），请接入 Publora，大约需要 2 分钟。

### Publora 是什么？

[Publora](https://publora.com/?utm_source=github&utm_medium=readme&utm_campaign=linkedin-skills) 是一个发布 API，专门处理 LinkedIn 的各种怪癖（3 种不同的 URL 格式、reaction 类型不一致、评论楼层压平的 bug）。免费层提供每月 15 篇帖子。

Publora 也发布了[官方 MCP 技能](https://github.com/publora/skills)（`npx skills add publora/skills`）：每个平台一个技能，只覆盖发布侧。本技能包是位于其上的层，额外提供读取、写作手法和批准流程。

### 配置（2 分钟）

在做下面任何一步之前或之后，一条命令就能告诉你当前状态：

```bash
python3 scripts/selftest.py          # 安装、账号、测试，以及现在哪些技能可用
python3 scripts/selftest.py --fresh  # 克隆到临时目录，检查一个真正干净的安装
```

它会分别报告 Apify、Publora 和 Pixfaro 的状态，使用只验证密钥、不执行任何操作的免费端点，并且指出具体缺了什么，而不是只说"有问题"。即使某个技能依赖的层你还没接入，它依然能工作——改为你手动粘贴的起草模式——报告里会列出是哪些技能。

### 两种接入方式，任选其一

**用连接器**，如果你在 claude.ai 或 Claude Code 上。Publora 和 Pixfaro 都发布了连接器。在连接器设置里授权一次，技能即可使用：密钥不落盘、无需 `.env`、无需轮换。Publora 的连接器还带 `post_stats` 和 `profile_stats`，是下面的 REST 路径所没有的。

**用 API key**，如果你在其他任何环境——普通终端、CI、脚本，或者你更愿意把凭据放在自己掌控的文件里。那就是下面的七步。

两者并不互斥，也没有主次之分。有一个注意事项值得知道：`scripts/check_config.py` 和 `scripts/selftest.py` 只读 `.env` 和 shell 环境，看不到连接器的存在。如果它们显示"手动"而你的帖子确实在发出去，那是连接器在干活，一切正常。


**第 1 步。** 在 https://app.publora.com/signup?utm_source=github&utm_medium=readme&utm_campaign=linkedin-skills 注册（免费）

**第 2 步。** 连接 LinkedIn：点击左侧边栏的 **Channels**（渠道），再点 **Add Channel**（添加渠道），选择 **LinkedIn** 并授权。

**第 3 步。** 找到你的 Platform ID：进入 **Channels**，点击你的 LinkedIn 账号。ID 形如 `linkedin-ABC123DEF`。连同 `linkedin-` 前缀一起完整复制。

**第 4 步。** 获取 API key：点击 **Settings**（左下角齿轮图标），进入 **API**，点击 **Create Key**。复制 `sk_...` 字符串。

**第 5 步。** 在 linkedin-skills 文件夹中创建 `.env` 文件：

```
PUBLORA_API_KEY=sk_paste_your_key_here
LINKEDIN_PLATFORM_ID=linkedin-paste_your_id_here
```

如果你克隆了仓库，可以直接复制模板：

```bash
cp .env.example .env
```

然后打开 `.env`，把占位符替换成你的真实值。

**第 6 步。** 安装两个小的 Python 包：

```bash
pip install requests python-dotenv
```

**第 7 步。** 测试一下。问 Claude Code 或 Codex：

> "通过 Publora 排期一条 24 小时后的测试 LinkedIn 帖子：'测试 API 连接——稍后会在后台取消'。"

如果 Publora 返回了排期帖子的 ID，就配置成功了。记得在排期时间之前到 Publora 后台取消该帖子。如果收到 HTTP 401，说明 API key 有误；如果收到关于缺少 platformId 的 HTTP 400，说明你的 `LINKEDIN_PLATFORM_ID` 没有设置。见[故障排查](#故障排查)。

## 可选：用 Pixfaro 生成配图

带视觉元素的帖子停留时间更长。Post Writer 可以为草稿生成一张插图（信息流配图、轮播页，或把你钩子做成金句卡），并在发布时自动附带。没有 key 时，它会起草好图像提示词并请你自己生成，一切照常运转。

[Pixfaro](https://pixfaro.com) 是一个聚合多种模型的单一图像 API（从 $0.004 的 `flux-schnell` 到 `gpt-5-image`）。它能把你的用户名、品牌色或 logo 以**像素级精确的叠加层**合成到图上，所以即使使用便宜的基础模型，金句卡或缩略图上的文字依然锐利。从你的[语气与品牌档案](references/voice-profile.md)（第 6 节）提取这些品牌字段，每张素材都保持品牌一致。

配置：在 [api.pixfaro.com/signup](https://api.pixfaro.com/signup?ref=linkedin-skills) 注册，创建一个 key（命名为 `linkedin`，权限范围选 **Generate**），把 `PIXFARO_TOKEN=pf_live_...` 写入**位于 `linkedin-skills` 根目录**的 `.env`（和本 README 同级；key 只显示一次）。之后 `python3 scripts/check_config.py` 会调用 Pixfaro 的 `GET /v1/key`，key 正确时打印其名称和权限范围。`lib/pixfaro_client.py` 中的轻量客户端以及 `lib.illustrate(prompt, kind=...)` / `lib.refine(image_id, instruction)` 包装函数返回一个托管 URL，可直接流入 `lib.publish(..., media_urls=[url])`。`refine` 按 id 编辑此前生成的图片（比重新生成更便宜）；返回结果携带 `cost`、`balance_after` 和 `premium` 标记，技能绝不会悄悄花大钱用贵的模型。

对于**文字为主的视觉**（把你钩子做成金句卡），技能会完全跳过图像模型，改用 Pixfaro 的设计模板：`lib.quote_card("<hook>", handle="@you", style="brand")` 在服务端排版（`POST /v1/renders`），任何长度下文字都清晰——同样是托管 URL 流程。`lib.available_templates()` 列出可用模板和实时价格。品牌 logo 可用 `lib.brand_logo("logo.png")` 上传一次（需全权限 key）；返回的 `logo_id` 写入语气与品牌档案第 6 节，此后每张叠加图都盖上有真实标识。

## 你的规则、评审员，以及从修改中学习

通用的语气规则只能让草稿达到"还行"；你自己的规则才能让草稿达到"像我写的"。技能包把它们保存在一个私有记忆文件夹（默认在你的工作目录下叫 `linkedin-memory/`，已加入 gitignore），你纠正得越多，它就越贴近你的语气。详情：[`references/memory.md`](references/memory.md)。

**你的评审规则（rubric）。** 该文件夹中的 `rubric.md` 逐条列出你的规则：规则本身、严重程度（`severe`：带此问题不能发布；`mild`：值得修）、来源（你做过的修改、表达过的不满，或对其手写作品的分析）和日期。它就是一个普通文件，归你所有：随时打开、改写某条规则、调整严重度、删掉你不认同的。手动编辑它是流程的一部分，不是什么变通办法。

**规则如何进入，以及唯一的承诺。** 没有任何技能会擅自写入 `rubric.md`。技能只会提议、展示每条提议的依据、把它实际观察到的与对原因的猜测分开存放，然后等待。只有你明确说"是"，规则才会被写入。

| 步骤 | 你做什么 | 技能做什么 |
|---|---|---|
| 建立（`linkedin-humanizer --mode rubric-setup`） | 交出你修改过的草稿，或 2-3 篇你自己写的帖子及其素材来源 | 读取你保留、删减、重排、新增的内容，提议规则及严重度 |
| 批准 | 删改、重写措辞、说是 | 只写入你说"是"的部分 |
| 写作（`linkedin-post-writer`） | 从 2-3 个钩子中选一个（每个基于你素材中的不同想法）；补全所有 `[MY TAKE]` | 绝不替你编造观点，引用逐字照抄，记录你选了哪个钩子及原因 |
| 评审（`linkedin-humanizer --mode judge`） | 阅读评审结论 | 在干净上下文中（全新的子 Agent、独立进程，或你粘贴进去的新会话）对照你的规则和你最好的帖子检查草稿：按严重度列问题、语气评分 1-5、总分 10 分制、三条最优先修改项。0 个 severe 且 mild 不超过 5 个即通过，阈值可在 `profile.md` 调整。最多三轮"修改-评审"，之后草稿连同未解决问题一并交还给你 |
| 发布 | 批准；愿意的话可再修改终稿 | 把批准的帖子存入 `gold/`（你的范例库，保留最近 20 篇生效）；你实际发布的版本会取代它 |
| 学习（`linkedin-humanizer --mode learn`） | 粘贴你实际发布的内容，或让它从 Publora 拉取该帖 | 对比草稿与终稿，提议带日期的规则修订，仅在你同意后写入 |

**与你并肩写作。** `linkedin-post-writer --mode pair` 适用于你自己写帖子的场景。你的文字永远不会被改写。在你需要帮助的地方放下指令：`[FIND: 一个关于流失率的数字]` 负责找例子或引文并附上来源链接，`[EXPAND]` 只围绕你那一点、用你自己的笔记展开，`[CHART: 按月留存]` 用你素材中的数据做一张数字、表格或清单卡片。`--mode transcript` 把语音备忘录或通话转写稿变成一篇建立在你真实说过的话上的帖子。

**数字部分。** `python3 scripts/voice_stats.py --draft draft.md` 将草稿与你的已批准帖对比：句子与段落长度、长短句占比、空行、表情、问句。同样的输入、同样的输出，所以评审员在不需要品味的那部分依赖它。

**你的档案和故事库在更新后依然存在。** 一次插件更新会替换技能包的整个文件夹，所以技能从不会把你的文件写进包里。你的语气档案、故事库、评审规则和已批准帖子会放进你的记忆文件夹：有则用工作目录下的 `./linkedin-memory/`，否则用插件自己的数据文件夹（更新不会动它；shell 中的 `LINKEDIN_MEMORY_DIR` 可指定别的位置）。你在 `references/` 里已经填写过的档案或故事库仍会被读取，包括遗留在旧版本安装文件夹里的那些；`python3 scripts/memory.py where` 会显示当前在用哪个文件以及如何迁移。详情：[`references/memory.md`](references/memory.md)。

**规则放在哪里。** Claude Code 只加载每个 `skills/<name>/SKILL.md`，从不加载技能包根部的 `SKILL.md`，所以每个技能都以自行读取 [`references/voice-rules.md`](references/voice-rules.md)、[`references/operating-rules.md`](references/operating-rules.md) 和 [`references/precedence.md`](references/precedence.md) 开头。`python3 evals/plugin_evals.py` 会在移除根文件的情况下以已安装插件的形式运行技能，并验证规则依然生效。

## 语气规则

每个技能都会自动遵循这些规则：

1. 破折号限量约为每 100 词 1 个。这个字符在 2026 年已不再是 AI 特征，密度才是。
2. 人名一律大写首字母。小写读起来显得不尊重。
3. 禁用 AI 高频词："leverage"、"fundamentally"、"streamline"、"harness"、"delve"、"unlock"、"foster"。
4. 具体数字胜过形容词。"$14,200" 胜过"显著的节省"。
5. 一条尖锐的洞见胜过三条含糊的。
6. 评论 200-350 字符，帖子 900-1,300 字符。

## 故障排查

| 问题 | 解决办法 |
|---|---|
| 问 LinkedIn 相关问题时技能不激活 | 确认你是通过 Skills 面板、`/plugin install` 或 `codex plugin add` 安装的。试着新开一个对话。 |
| "Publora API key not provided" | `.env` 文件缺失或放错了位置。它应当位于 `linkedin-skills/` 根目录。 |
| Publora 返回 "401 Unauthorized" | API key 已过期。前往 Publora Settings > API 新建一个 key。 |
| 已经添加了 Pixfaro key，图像技能仍说 "No Pixfaro key set" | key 没有被加载：`.env` 必须位于 `linkedin-skills/` 根目录，且需安装 `python-dotenv`。`python3 scripts/check_config.py` 现在会精确指出问题所在——有 key 时还会告知 Pixfaro 是否接受它（`GET /v1/key`）。 |
| Pixfaro 返回 "401" | key 复制不完整或已被吊销。key 只显示一次——在 Pixfaro 后台新建一个，粘贴完整的 `pf_live_...` 字符串。 |
| "404 on comment/post" | 你的 `LINKEDIN_PLATFORM_ID` 有误。去 Publora Channels 复制完整的 `linkedin-...` 字符串。 |
| "400 reactionType" 错误 | 已知的 Publora 怪癖，技能会自动处理。若你手动调用 API，请用 PRAISE（而非 CELEBRATE）、INTEREST（而非 INSIGHTFUL）。 |
| `pip install` 失败 | 使用虚拟环境：`python -m venv venv && source venv/bin/activate && pip install requests python-dotenv` |

## 跨技能参考文档

- [`references/industry-benchmarks.md`](references/industry-benchmarks.md) — 按粉丝量与形式划分的互动率、信号权重和触达倍数
- [`references/engagement-metrics-taxonomy.md`](references/engagement-metrics-taxonomy.md) — 帖子 / 账号 / 团队 / 业务四个层面分别该衡量什么

---

<details>
<summary><b>给开发者：运行时兼容性、URL 解析与内部机制</b></summary>

## 运行时兼容性

```
linkedin-skills/
├── skills/          ← SKILL.md frontmatter；Claude Code 与 Codex 原生支持，其他运行时按 markdown 读取
├── .codex-marketplace/ ← 生成的 Codex 内嵌包（运行 scripts/sync_codex_marketplace.py）
├── lib/             ← 纯 Python，任何 Agent 运行时都可用
├── references/      ← 纯 markdown，随处可用
└── scripts/         ← 纯 Python CLI，随处可用
```

| 运行时 | 自动发现技能？ | 配置方式 |
|---|---|---|
| **Claude Code**（CLI、Desktop、Web、IDE） | 是 | 通过插件安装或直接克隆仓库。技能在匹配的提示下激活。 |
| **Codex CLI** | 是 | `codex plugin marketplace add sergebulaev/linkedin-skills` 加 `codex plugin add linkedin-skills@linkedin-skills`。 |
| **Anthropic Managed Agents**（`/v1/agents`） | 是 | 把技能文件放入 Agent 上下文。 |
| **OpenClaw** | 手动 | 挂载仓库，在系统提示词中指向 `skills/*/SKILL.md`。 |
| **Cursor / Cline / Aider** | 手动 | 把 `SKILL.md` 作为提示词上下文读取；把 `lib/` 作为 Python 包导入。 |
| **Manus** | 否 | 把 `references/` 上传为知识库，直接调用 Publora API。 |
| **LangChain / AutoGen** | 否 | 把 `lib/` 当作包使用；把 `references/` 作为提示词上下文喂入。 |

### OpenClaw 快速上手

```bash
git clone git@github.com:sergebulaev/linkedin-skills.git

# 加入 OpenClaw 系统提示词：
# "You have LinkedIn marketing skills in ./linkedin-skills/.
#  Read the relevant skills/*/SKILL.md before any LinkedIn task.
#  Use lib/url_parser.py for URL parsing,
#      lib/apify_client.py for reading posts / comments / engagers,
#      lib/publora_client.py for publishing."
```

### 通用 Python Agent 快速上手

```python
import sys; sys.path.insert(0, "path/to/linkedin-skills")
from lib import parse_linkedin_url, PubloraClient, ApifyClient

parsed = parse_linkedin_url("https://www.linkedin.com/posts/slug-activity-7448808898326654978-iW20")
print(parsed["post_urn"])  # urn:li:activity:7448808898326654978

# 读取侧 (Apify)
apify = ApifyClient()  # 从环境变量读取 APIFY_TOKEN
post = apify.fetch_post(post_url="https://www.linkedin.com/posts/...")
engagers = apify.fetch_post_engagers(post_url="https://www.linkedin.com/posts/...", max_items=50)

# 写入侧 (Publora)
client = PubloraClient()  # 从环境变量读取 PUBLORA_API_KEY
client.create_comment(post_urn=parsed["post_urn"], message="draft", platform_id="linkedin-xxx")

# 图像侧 (Pixfaro) — 可选，从环境变量读取 PIXFARO_TOKEN
from lib import illustrate
img = illustrate("Minimal flat-vector lighthouse, calm blue palette", kind="wide")
# img["url"] -> 传给 publish(..., media_urls=[img["url"]])
```

## URL 处理

LinkedIn 的帖子有三种 URN 类型。`lib/url_parser.py` 全部支持：

| URL 片段 | URN |
|---|---|
| `/posts/slug-activity-7448...` | `urn:li:activity:7448...` |
| `/posts/slug-share-7449...` | `urn:li:share:7449...` |
| `/feed/update/urn:li:ugcPost:7447...` | `urn:li:ugcPost:7447...` |

评论 URL 带有 `commentUrn` 查询参数。解析器会同时提取 `post_urn` 和 `comment_id`。

## 评论楼层压平

LinkedIn 会把回复楼层压平成两级。回复"某条回复"时，`parentComment` 必须指向一级评论的 URN，而不是那条回复本身的 URN。`linkedin-reply-handler` 技能会正确处理这一点。

## 测试解析器

```bash
python lib/url_parser.py "https://www.linkedin.com/posts/<author-handle>_activity-<id>"
```

</details>

## 参考资料

- [Publora API 文档](https://docs.publora.com/?utm_source=github&utm_medium=readme&utm_campaign=linkedin-skills) — 发布层的端点参考
- [Apify 控制台](https://console.apify.com) — 管理读取层的 actor、token 和用量
- [360Brew 论文](https://arxiv.org/abs/2501.16450) — LinkedIn 的排序基础模型
- [AuthoredUp 2026 触达数据](https://authoredup.com/) — 按形式划分的触达基准

## 谁在做这个项目

这些技能出自 [Creative Content Crafts](https://cccrafts.ai)，一家工程公司。我们构建的是一个公司公开声音之下的机器：ICP 解析、互动系统、内容护栏和发布基础设施。我们不出卖文字本身。

我们把这一层称为**内容工程（content engineering）**。写作的价值已塌缩到一份聊天订阅的价格；仍然有价值的是它之下的一切：拉取你的市场这一周写过的每一篇帖子、维护一份重要人物的实时名单、每天带着人在环路中的判断去互动、并在平台出手之前拦下有风险的草稿。

具体到 LinkedIn，这就是全部工作。我们是 LinkedIn 增长的工程师，不是代笔机构。

这个仓库是那座技术栈最薄的顶层，已开源。底层的引擎是我们为客户构建的东西。

## 许可

MIT。由 [Publora](https://publora.com/?utm_source=github&utm_medium=readme&utm_campaign=linkedin-skills) 提供发布支持。

## 相关开源技能包

本仓库是一个面向 Claude Code 与 Codex 的 AI 社交媒体营销技能系列之一：

- **linkedin-skills — LinkedIn（本仓库）**
- [x-skills](https://github.com/sergebulaev/x-skills) — X (Twitter)
- [instagram-skills](https://github.com/sergebulaev/instagram-skills) — Instagram
- [youtube-skills](https://github.com/sergebulaev/youtube-skills) — YouTube
- [threads-skills](https://github.com/sergebulaev/threads-skills) — Threads
- [tiktok-skills](https://github.com/sergebulaev/tiktok-skills) — TikTok
- [facebook-skills](https://github.com/sergebulaev/facebook-skills) — Facebook 公共主页

另见：[Anthropic Skills 仓库](https://github.com/anthropics/skills)、`awesome-claude-skills` 目录。
