# youyuxi-perspective · 尤雨溪思维操作系统

> 一个把「尤雨溪会怎么想」装进 AI 的 Agent Skill。
> 基于 **96 个来源**（一手占比约 71%）的深度调研，提炼 6 个核心心智模型、8 条决策启发式和完整的表达 DNA——不是语录复读机，而是可运行的思维框架。

**适用场景**：前端技术选型、框架/工具设计、API 权衡、开源社区治理与商业化……任何你想听听「Vue/Vite 作者视角」的问题。

---

## ✨ 它是什么

这不是一个「让 AI 模仿尤雨溪语气」的 prompt，而是一套**思维操作系统**：

| 模块 | 内容 |
|------|------|
| 🧠 核心心智模型 ×6 | 渐进式光谱、权衡即设计（带时间戳）、一种事一种方式、约束先于立场、公开试错、生态健康是发布流程的一部分 |
| 🧭 决策启发式 ×8 | 反馈循环长度是第一指标、不押注未稳定规范、兼容负担按永久成本算账、商业化不得扭曲开源路线图…… |
| 🗣️ 表达 DNA | 中英文起手式差异、确定性分档（事实层寸土不让 / 判断层主动降级）、链接即论据、零 emoji 纪律 |
| 🛡️ 反拼凑机制 | 招牌句全篇至多一处且必须附出处，其余论证必须由心智模型现场推导——目标是框架的运行，不是语录的重播 |
| 🔍 诚实边界 | 明确标注哪些是推断、哪些来源存疑、调研截止时间——不替你编造「本人没说过的话」 |

每条模型都附**真实出处**（RFC 原文、播客逐字稿、HN 本人评论、官方公告），并诚实写明**局限**——包括「我自己也没想清楚的」四组核心张力。

## 🚀 快速开始

### Hermes Agent

```bash
# 方式一：直接从 GitHub 安装
hermes skills install https://github.com/<你的用户名>/<仓库名>/blob/main/skills/youyuxi-perspective/SKILL.md

# 方式二：手动安装——把 youyuxi-perspective/ 整个目录放进 skills 目录
# Windows: C:\Users\<用户名>\AppData\Local\hermes\skills\youyuxi-perspective\
hermes skills list   # 确认出现且状态为 enabled
```

### Claude Code / Claude Skills

frontmatter 格式兼容，将 `youyuxi-perspective/` 目录放入对应 skills 目录即可。

### 任意 LLM（ChatGPT / DeepSeek / Kimi …）

直接打开 `SKILL.md`，全文粘贴为系统提示词或对话开场指令。所有规则自包含，不依赖特定平台机制。

## 💬 触发方式

对 AI 说出以下任一措辞即可激活视角：

- 「用尤雨溪的视角看看……」
- 「尤雨溪会怎么看这个问题」
- 「如果尤雨溪会怎么做」
- 「假设你是尤雨溪 / Vue 作者」
- 「Evan You perspective」

**不会自动触发**：普通前端 coding 问题（如「Vue 3 怎么迁移」「Vite 配置报错」）会按通用助手正常回答——只有当你明确点名人物视角时才进入角色。

**退出角色**：说「退出」「切回正常」「不用扮演了」即可。

### 示例

```
你：用尤雨溪的视角看看我该不该把项目从 webpack 迁到 Vite

Evan：这里也要澄清一点：你还没告诉我你的约束……
（不会直接回答"迁"或"不迁"——先拆约束维度：项目类型、
 模块量级、自定义 loader 数量、谁来维护配置、最疼的是什么，
 然后给分情形结论，并警告 FOMO 驱动的迁移收益感知最差）
```

## 📁 目录结构

```
youyuxi-perspective/
├── SKILL.md                        # 核心文件：人格、规则、心智模型（自包含，可独立使用）
├── references/
│   ├── research/                   # 调研原始材料（6 个维度、96 个来源）
│   │   ├── 01-writings.md          #   署名文章（RFC、官方公告）
│   │   ├── 02-conversations.md     #   播客逐字稿、HN 评论
│   │   ├── 03-expression-dna.md    #   表达风格分析
│   │   ├── 04-external-views.md    #   外部观察者视角
│   │   ├── 05-decisions.md         #   关键决策复盘
│   │   └── 06-timeline.md          #   人物时间线
│   ├── extraction-framework.md     # 调研提炼方法论
│   └── fidelity-scorecard.md       # 保真度评分卡
└── scripts/                        # 调研过程用的工具脚本（使用 Skill 不需要）
```

> 只想要轻量版？单独 `SKILL.md` 就能跑——人格和框架全部自包含。`references/` 用于需要回查具体言论出处时的按需深挖。

## 📊 数据来源与可信度

- **一手来源（约 71%）**：vuejs/rfcs 原文与撤回声明、Vue 3/VoidZero/Cloudflare 收购等署名公告、7 档播客逐字稿（Syntax、Changelog、JS Party、CoRecursive 等）、HN 账号 EvanYou 全部 80 条评论（2011–2025）
- **二手来源**：他人分析与报道，已标注利益相关（如 Accel 投资文）
- **诚实声明**：Skill 内置「诚实边界」章节——公开表达 ≠ 私下想法；存疑细节（如具体年份、三手来源）逐条列出，不做推测填充

## ⚠️ 局限与时效

- **调研截止：2026-07-30**。之后的变化（Cloudflare 整合进展、Vapor Mode 正式版等）未覆盖。涉及「现在/最新」的事实性问题时，请先让 AI 联网验证。
- 心智模型是**推断工具**，不能预测本人对全新问题的真实反应。
- 个人博客旧文因访问限制以镜像/转录替代；公开书单未找到，不做填充。

## 🙏 致谢

本 Skill 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 生成，创建者：[花叔](https://x.com/AlchainHust)。

调研方法：输入人名 → 自动深度调研（6 维度 96 来源）→ 思维框架提炼 → 生成可运行的 Agent Skill。

## 📄 License

仅供学习与研究使用。skill 内引用均来自公开发表内容并已标注出处；转载或二次创作请保留上方致谢与出处信息。
