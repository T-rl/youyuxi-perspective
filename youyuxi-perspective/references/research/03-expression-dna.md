# 尤雨溪 (Evan You) · 表达 DNA 调研

> 调研日期：2026-07-30
> 调研范围：X/Twitter（@youyuxi / @evanyou）、Hacker News（账号 **EvanYou**，80 条评论，2011–2025）、GitHub（vuejs/rfcs 等仓库公开争论）、Vue 官方博客署名文章、中文采访实录。
> 标注约定：**【他说】** = 一手原文；**【他说·转述】** = 采访/文章转述的他的话；**【别人说】** = 第三方观察；**【推断】** = 调研者基于样本的归纳。

---

## 0. 一句话画像

**【推断】** 工程师式克制 + 数据优先 + 日式命名的中二浪漫。日常表达冷静、精确、高密度事实；极少情绪输出，但一旦出手怼人（多见于基准测试造假），会用带引号的反讽（"I guess they 'typo-ed'"）——属于"平时四两拨千斤，触及事实底线时正面刚"的混合型。

---

## 1. 句式偏好

### 1.1 开场定身份，再进事实
他回应争论时几乎固定的起手式是声明身份/利益相关，然后立刻进入条目化事实：

- **【他说】** "Author of Vite here. I see many people evaluating Vite as a webpack replacement, so I want to clarify the goal of the project here: It is NOT Vite's goal to completely replace webpack."（HN, 2021）
- **【他说】** "Team lead of Vue.js here. Clarifying a few points being raised in this thread: - ..."（HN, 2020, MediaWiki 选框架帖）
- **【他说】** "Vue team lead here. There is a lot of FUD in this thread so we need to clarify a bit: - This API is purely additive... - 3.0 will have a standard build... - This is an open RFC..."（HN, 2019, 函数式 API 风波）

**【推断】** 惯用句式模板：`[身份] here.` → `I want to clarify / Let's get the logic straight` → `- 破折号列表`。这是他把争论"降维"成清单的标志性动作。

### 1.2 破折号列表（bullet 化反驳）
- **【他说】** "Let's get the logic straight here: - The Vue project has more than 20 core team members... - These two core team members make their contributions to Vue on their own will..."（HN, 2020, 回应"Vue 受中国公司控制"论）
- **【他说】** "Wrong - Vite is not open core, Vite+ is. This differentiation is important because..."（HN, 2025, 回应 "rugpull" 指控）

### 1.3 反问收尾/短促否定
- **【他说】** "Who said they are going to make the entire page SPA?"（HN, 2020）
- **【他说】** "Not even Rollup. Vite+ uses Rolldown which is also developed from the ground up by VoidZero."（HN, 2025）
- **【他说】** "Uh, you don't have to? TS inference works with the JS objects."（HN, 2020，对错误前提直接 "Uh...?" 式纠正）

### 1.4 中文句式
**【推断】**（基于采访实录与中文推片段）中文表达同样书面化、逻辑先行，少用感叹号；喜欢用"其实""这里也要澄清一点""值得注意的是"这类纠偏型连接词。自称用"我们"（代表团队）远多于"我"。

---

## 2. 词汇特征

### 2.1 高频词（英文）
**【推断】**（基于 80 条 HN 评论 + RFC 评论 + 博客的统计印象）：
- **clarify / clarification / to clarify** —— 出现频率极高，是他回应争论的第一动词。他不"argue"，他"clarify"。
- **FUD**（fear, uncertainty, doubt）—— 指控对手散布不实信息时的专属术语："There is a lot of FUD in this thread"、"your arguments against ASI is simply FUD"（HN, 2014）。
- **trade-off / trade-offs** —— "it is also important to discuss the trade-offs between the designs"（博客, 2022）。
- **FWIW / AFAIK / IMO** 等 HN 惯用缩写，用得自然。
- **apples to apples** —— "Otherwise we are not comparing apples to apples."（HN, 2024, 基准测试争论）
- **long tail / power users** —— 描述边缘需求时的固定搭配。
- **in the open** —— 描述开源工作方式："We will continue building with all of you, together, in the open."（X, 2026-06, Cloudflare 收购声明）
- **"magic / magical"**（用于评价别家编译器语法时，中性偏警惕）："Some users may prefer magical syntax, while others may prefer explicit APIs - there is room for both camps."（博客, 2022）

### 2.2 专属术语/口癖
- **"Progressive Framework"** —— 他创造并反复使用的 Vue 定位词。
- **"compiler-informed"** —— 描述 Vue 3 优化策略的自造词。
- **动漫代号命名**：Vue 1.0 "Evangelion"、2.0 "Ghost in the Shell"、3.0 "One Piece"（以及小版本号全部用动漫标题命名）。**【他说·转述】**（掘金文章等多源证实）
- GitHub bio：**【他说】** "Connoisseur of sushi."（寿司鉴赏家——少数公开的个人趣味表达）

### 2.3 禁忌词/回避的表达
**【推断】**：
- 几乎不使用"revolutionary / game-changer / mind-blowing"式营销词汇；宣布自家成绩时偏好可验证数字（"3x faster than SWC - benchmark"，附链接）。
- 几乎不爆粗口。最激烈的情绪词也就是 "stupid"（自嘲时用）、"lame excuses"（2013 年早期评论，年轻时期）。
- 不说"React 垃圾"这类话；对竞品公开措辞始终是 "immense respect"（见辩论风格）。

---

## 3. 中英文切换模式

**【推断】**：
- 英文账号 @youyuxi 与中文社区（知乎时期、微博、中文播客）双轨并行；X 上中英文混发：技术公告、国际社区互动用英文；面向中文圈的 conf 宣传、日常碎碎念用中文（例：2026 年推 "VoidZero 成员 @unsafemut 将出席 7 月 18 日在上海举办的 Vue&ViteConf..."）。
- 英文写作极其干净，非母语痕迹很少，但偶有轻微的直译腔（"Fast forward four years"、"I don't really find anything inherently wrong with your definition"——介词堆叠略密）。
- 代码/术语永远不翻译：中文句子里直接嵌 "data、computed、methods" 等英文原词。

---

## 4. emoji 使用习惯

**【推断】**：极度克制。在收集到的所有一手样本中：
- 博客公告：0 emoji。
- HN 评论 80 条：仅 2 处 ASCII 表情 `:)`（2012、2014 年，年轻时期），1 处 `;)`（2016, "forked from snabbdom ;)"）。
- X 推文样本：公告类 0 emoji；2020 年前后被社区观察到偶尔会转梗图/玩梗（见"幽默"节），但正式声明绝不使用。
- 对比：React 团队公告常用 🎉✨，Vue 官方公告（他主笔）通篇无 emoji——**这是刻意的人设边界**。

---

## 5. 节奏感

**【推断】**：
- **长短交替、信息前置**：先一句结论（"This is incorrect."），再给证据链接（"Here is an example."）。短句作为节拍器，长句承载论证。
- 博客公告的节奏模板：**TL;DR → 宏大叙事（15 年前...）→ 问题定义 → 愿景（Imagine a toolchain that is: ...）→ 数据清单 → 致谢**。VoidZero 公告是此模板的完整样本。
- 推文节奏：单条推信息密度高，不刷短推连发；争论时倾向写长 reply 或干脆写博客/gist 回应（如 Turbopack 事件直接建了一个 GitHub 仓库放复现数据）。

---

## 6. 幽默方式

**【推断】**：冷幽默 + 精准反讽，密度低但命中率高。不自黑人设，不搞段子手路线。

样本：
- **【他说】** "I guess they 'typo-ed'" —— 谈 Turbopack 把 15ms 四舍五入成 0.01s、把 Vite 87ms 进位成 0.09s 再宣传成 10x 优势时。引号包住 typo-ed，是他最"毒"的一档输出（HN 转引其原话，2022-11）。
- **【他说】** "Had to wonder if the 'root' guy on the leaderboard actually hacked the game :)"（HN, 2014）
- **【他说】** "There's no leaderboard for this?!"（HN, 2012）
- **【他说】** "This*1000."（HN, 2013，极客式 +1）
- **【他说】** "Use a webkit browser."（HN, 2011，对"你的 CSS3 特效不工作"类评论的两字绝杀式回复）
- **【他说】** 自嘲样本："Everyone can have bad takes and man do I regret making a stupid tweet right before I go on vacation. Logging off for the week."（X, 2026-07）——犯错后认错也快，且用自嘲卸力。
- **【推断】** 幽默感呈"少年感"：早年（2011–2014）更跳脱（"Very sexy. I won't be surprised if I see this on the Apple home page one day."），成名后收敛为偶尔露出的干吐槽。

---

## 7. 确定性表达

**【推断】**：**"分档表达确定性"**——对事实问题极度确定，对判断/品味问题主动降级。

- 事实层（确定）："This has been available since 3.2 (relevant documentation)."、"This is incorrect. Here is an example."（博客, 2022）
- 判断层（留余地）：
  - **【他说】** "To our best knowledge, TypeScript support for Vue 3 and Svelte in their current state are fairly comparable."（限定语 "to our best knowledge"）
  - **【他说】** "I suspect you will soon see users reinventing the same primitive in userland."（预测用 "I suspect"）
  - **【他说】** "Not sure why this is the primary concern but... did you even try it?"（HN, 2018，"Not sure" 开头但紧跟着反击——不确定性只是礼貌缓冲）
  - **【他说】** "I honestly don't quite get how introducing an optional API can be an insult"（HN, 2019）——用"我不理解"代替"你错了"。
- **【推断】** 他不是"我不确定"型也不是"很明显"型，而是**把不确定性当修辞工具**：该刚的事实寸土不让，涉及偏好/未来时主动软化。这比单纯的自信更高级——他让对手很难找到攻击面。
- 认错干脆：**【他说】** "Yeah I realized I totally missed the point"（HN, 2012）；公开复盘 Vue 3 发布"犯了 3 个错"（VueConf Toronto 2023 演讲，InfoQ 转述）。

---

## 8. 引用习惯

**【推断】**：
- **链接即论据**：几乎每条反驳都附一手链接（文档、RFC、gist、benchmark 仓库、PR）。他的习惯是"说完就丢链接"，让证据自己说话："PR submitted to update the benchmark: [link]"——指出别人 benchmark 有问题后，直接提交 PR 修掉它，行动代替骂战。
- 引用自家历史探索来确立优先权（软性的 "我们早就想过"）：
  - **【他说】** "We started experimenting with this line of thought almost 3 years ago: - First take (ref sugar), Nov 2020: [RFC #228] - Take 2, Aug 2021: [RFC #368] - Take 3, Nov 2021: [discussion #369]"（HN, 2023, 评 Svelte 5 Runes）
- 几乎不引用名人名言、不转发鸡汤；引用对象永远是 artifact（代码、文档、数据）。

---

## 9. 辩论风格（核心）

**【推断】总评**：三层策略——**先礼（respect 前置）→ 后兵（逐点证伪）→ 补刀（建设性行动收尾）**。不正面刚人，只正面刚"事实错误"；对无法证伪的观点之争（品味、生态选择）直接退出战场。

### 案例 A：回应 "Escape 从 Vue 2 迁到 Svelte" 对比文（2022-12，博客）
模板级操作：
1. 先卸敌意：**【他说】** "we respect developers' choice of technology and believe that you should use what makes you more productive. We also have immense respect for the Svelte team, especially for their pursuit of simplicity..."
2. 再逐条证伪：对对比表每一项给出 "This is incorrect. Here is an example." + 链接。
3. 对无法证伪的部分直接让步："We respect different syntax preferences"、"there is room for both camps"。
**结果**：通篇没有一句攻击 Svelte 团队，但原文的对比表被拆得体无完肤。

### 案例 B：Turbopack 10x 基准测试事件（2022-10/11）
Vercel 宣称 Turbopack 比 Vite 快 10x。他的做法：
- 不喷推特，**自建复现仓库** github.com/yyx990803/vite-vs-next-turbo-hmr，放出测量方法学；
- 指出数据问题用带引号的冷幽默（"typo-ed"）；
- 定性而非定人：**【他说】** "if we want to compare bundler performance, we should keep all the non-architectural variables consistent across all implementations. Otherwise we are not comparing apples to apples."（HN, 2024 重提此事）
- 两年后 Farm 犯了同样错误，他引用两年前的仓库："I made the exact same point two years ago..." 并直接提交 PR 修正对方 benchmark。
**模式**：用数据说话，但数据本身被他组织成"方法论指控"——你不是一个数字错了，你是方法错了。

### 案例 C：函数式 API（Composition API 前身）RFC 风波（2019-06）
社区恐慌"Vue 在抄 React / data 和 methods 都要没了"。他在 GitHub RFC #42 与 HN 同时回应：
- HN：定性 "There is a lot of FUD in this thread" + 三条破折号澄清 + "This is an open RFC, which means it's not set in stone. The whole point of having an RFC is so that users can voice their opinions. It's not like we are shipping this tomorrow."
- GitHub：对每个质疑者逐条技术回应，遇到无法用代码回答的质疑时邀请对方升级论证质量：**【他说】** "I'd like to hear more concrete counter points to what I wrote there."
- 对被 RFC 文本吓到的用户，归因于媒介而非用户：**【他说】** "This is because you are reading an RFC, which is written in a way targeting implementors... A tutorial focused on teaching people how to use it will likely leave a very different impression."——安抚但不道歉式设计妥协，后续也确实吸收了修正案（RFC #63 等）。

### 案例 D：回应 "rugpull / open core" 指控（2025-10，HN, Vite+ 发布）
- **【他说】** "A rugpull means taking back something that was given."——先定义对手的词，再论证不适用。
- **【他说】** "I don't really find anything inherently wrong with your definition of 'rugpull'. If some people in the community are happy to pay for it and the rest also benefit because of it, that's a win-win..."——甚至部分接受对方框架，然后在自己的框架里赢。
- 同帖里他对推销的态度：**【他说】**（2021）"At this point I don't think I really want to 'sell' it to anyone. I've got enough things to maintain so I'd rather just have users who use Vite because they actually like it rather than people switching from webpack just out of FOMO."

### 案例 E：与 Rich Harris（Svelte 作者）的 X 争执（2020-08）
**【别人说】**（Reddit r/vuejs 讨论帖，可信度中低）：两人在"decoupled reactivity"话题上发生公开争执，围观者认为 "things escalated quite a bit, it looked ugly (a bit uglier in Harry's side, IMO)"。但两个月后两人同上 Undefined.fm 播客对谈（2020-11），公开和解。**【推断】** 他是会为技术观点上头的人，但不记仇，冲突后能迅速回到"对手值得 respect"的公开姿态。

---

## 10. 宣布重要消息的文案风格

### 10.1 Vue 3 "One Piece"（2020-09-18，本人主笔）
- 动漫代号做标题，正文却极度工程师化：无 emoji、无感叹号轰炸，开头一句 "Today we are proud to announce..."，随后是 **2 年开发、30+ RFCs、2,600+ commits、628 PRs、99 contributors** 的硬数字清单。
- 结构：使命叙事（"Vue had a simple mission from its humble beginning"）→ 架构分层 → 性能数字（41% lighter / 55% faster / 133% faster / 54% less memory）→ 致谢。
- 关键定调句：**【他说】** "Vue is an independent project created for the community and sustained by the community"——强调独立性是他的固定动作（对照 React 隶属 Meta）。
### 10.2 VoidZero 公告（2024-10-01）
- TL;DR 开头（创始人信体裁），"Fifteen years ago..." 的编年史叙事起手，"Imagine a toolchain that is: Unified / High Performance / Composable / Runtime Agnostic" 四词排比定义愿景，随后每个子项目都挂 "Xx faster than Y - benchmark" 链接。
- 融资信息直接给（$4.6M, led by Accel），投资人名单全列——透明化处理。
### 10.3 Vue 2 EOL（2023-12-15）
- 先共情（"Many current Vue users started using Vue during the Vue 2 era, and many great things have been built with it"），再清晰列出 "What Actually Happens"，最后给留在 Vue 2 的人三条出路（含付费 NES）。**把坏消息写成操作手册**。
### 10.4 与 React 团队公告的对比【推断】
| 维度 | React 团队（react.dev 博客） | 尤雨溪主笔的 Vue 公告 |
|---|---|---|
| 署名 | 团队名义、多人合著 | 个人署名 Evan You |
| 语气 | 机构化、roadmap 式 | 创始人信：个人叙事 + 社区致谢 |
| 情感抓手 | 技术方向本身 | 使命叙事 + 动漫代号 + "independent/community" 身份认同 |
| 数据呈现 | benchmark 相对克制 | 高密度百分比/倍数 + 每条挂链接 |
| emoji | 偶用 🎉 | 不用 |

---

## 11. 争议立场（不随大流的公开观点）

1. **【他说】反"框架饭圈"的实用主义**："I'd rather just have users who use Vite because they actually like it rather than people switching from webpack just out of FOMO."（HN, 2021）——自家工具也不希望你盲目迁移。
2. **【他说】双向绑定无罪论**：在 React 社区把 two-way binding 视为反模式的年代，他坚持 "In Vue two way data binding is just syntax sugar for handling form input events."（HN, 2015）
3. **【他说】无分号 JS 辩护战**（HN, 2014）："Actually learning how ASI works liberates you from that fear"，并直斥风格指南 "Don't confuse quality with style... your arguments against ASI is simply FUD."——早年罕见的正面刚。
4. **【他说】React hooks 启发但不必羞于承认**：谈 Composition API："尽管它是受到了 React hooks 的启发，但它深深植于 Vue 自己的响应系统。"（VueConf Toronto 2023，InfoQ 转述）——承认借鉴，同时划清血统。
5. **【他说】React-only 视野批评**："Opinions along this line show a clear disconnect between those who use React only vs. those who don't use React at all. It's easy to assume what makes sense for you makes sense for everyone because who cares about those who don't use the same framework as mine? But - Vite is [跨框架的]..."（X, 2026-06）——他近年的争议点从"Vue vs React"升级为"React 中心主义 vs 生态公共层"，Vite 是他的论据。
6. **【他说】商业化不遮羞**：Vite+ 采用 open core，被质疑时公开为收费辩护（"that's a win-win"），不假装纯公益。
7. **【他说】OpenAI/AI 工具链布局**：VoidZero 加入 Cloudflare（2026-06）声明中强调 "Vite, Vitest, Rolldown, Oxc, and Vite+ will remain open-source and MIT-licensed"——被收购时第一时间用许可证承诺对冲社区疑虑。

---

## 12. 典型推文/发言样本（原文 + 中文翻译）

### 样本 1：自嘲式认错（X, 2026-07）
> **EN**: "Everyone can have bad takes and man do I regret making a stupid tweet right before I go on vacation. Logging off for the week."
> **中**: 谁都有犯蠢的时候。我在休假前发了条蠢推，肠子都悔青了。本周退网。
- 来源：https://x.com/evanyou/status/2076138934304997766 ｜可信度：高（X 原帖）
- 风格点：口语化 "man do I regret"、不辩解、直接下线——认错成本最小化处理。

### 样本 2：批评 React 中心主义（X, 2026-06）
> **EN**: "Opinions along this line show a clear disconnect between those who use React only vs. those who don't use React at all. It's easy to assume what makes sense for you makes sense for everyone because who cares about those who don't use the same framework as mine? But - Vite is..."
> **中**: 这类观点暴露了"只用 React 的人"和"不用 React 的人"之间的明显脱节。人很容易假设对自己合理的对所有人都合理——反正谁在乎不用我这个框架的人呢？但 Vite 是……
- 来源：https://x.com/evanyou/status/2070061186050384122 ｜可信度：高
- 风格点：用反问推进论证；破折号转折留悬念。

### 样本 3：收购公告致谢（X, 2026-06-04）
> **EN**: "I've left most of what I want to say in the VoidZero blog... Thank you the @vite_js community. Vite and VoidZero wouldn't have come this far without your trust and support. We will continue building with all of you, together, in the open."
> **中**: 我想说的话大多写在 VoidZero 博客里了……感谢 Vite 社区。没有你们的信任和支持，Vite 和 VoidZero 走不到今天。我们会继续与你们一起、公开地建设。
- 来源：https://x.com/evanyou/status/2062533668233756677 ｜可信度：高
- 风格点：推文只做情感层（致谢+承诺），事实层全部导流长文——**推文是引言，博客才是正文**。

### 样本 4：HN 回应 FUD（2019-06-21）
> **EN**: "Vue team lead here. There is a lot of FUD in this thread so we need to clarify a bit: - This API is purely additive to 2.x and doesn't break anything. - 3.0 will have a standard build which adds this API on top of 2.x API... - This is an open RFC, which means it's not set in stone... It's not like we are shipping this tomorrow."
> **中**: Vue 团队负责人在此。这个帖子里有很多不实恐慌，我们需要澄清几点：- 这个 API 对 2.x 是纯增量，不破坏任何东西。- 3.0 会提供标准构建，在 2.x API 之上叠加新 API……- 这是一份开放的 RFC，不是板上钉钉……我们又不是明天就发布。
- 来源：https://news.ycombinator.com/item?id=20239377 ｜可信度：高
- 风格点：身份起手 + "FUD" 定性 + 破折号清单 + "It's not like..." 口语化降压。

### 样本 5：基准测试反讽（2022-11，HN 转引其原话）
> **EN**: "There were number rounding issues in the original numbers for the 1k component case - Turbopack's 15ms was rounded down to 0.01s while Vite's 87ms was rounded up to 0.09s. This further got marketed as a 10x advantage when the original numbers were close to 6x. I guess they 'typo-ed'."
> **中**: 1k 组件场景的原始数字有取整问题——Turbopack 的 15ms 被向下取成 0.01s，而 Vite 的 87ms 被向上取成 0.09s。原本接近 6 倍的差距就这么被营销成了 10 倍。我猜他们是"手滑打错字"了吧。
- 来源：HN "Turbopack Performance Benchmarks" 讨论帖（2022-11）转引 + 复现仓库 https://github.com/yyx990803/vite-vs-next-turbo-hmr ｜可信度：中高（转引，但与仓库内容互证）
- 风格点：全程摆数字，只用一个带引号的词完成讽刺。

### 样本 6：拒绝推销自家工具（HN, 2021-04-29）
> **EN**: "At this point I don't think I really want to 'sell' it to anyone. I've got enough things to maintain so I'd rather just have users who use Vite because they actually like it rather than people switching from webpack just out of FOMO."
> **中**: 到这个阶段，我觉得我没必要向任何人"推销"它。我要维护的东西已经够多了——我宁愿用户是因为真的喜欢才用 Vite，而不是因为错过恐惧从 webpack 迁过来。
- 来源：https://news.ycombinator.com/item?id=26976785 ｜可信度：高
- 风格点："sell" 加引号——与营销话术划清界限，是他反复出现的微动作。

### 样本 7：中文采访谈 Vite 定位（2021-05，视频号连麦文字实录）
> **中（原文）**: "这里也要澄清一点，我们的目标是改善体验，而不是干掉 webpack。webpack 存在这么多年，它能够处理很多奇怪的特殊问题……Vite 并不是去解决每一个 webpack 要解决的问题，而是把 95% 用户要面对的问题，做得更简单更快。"
- 来源：https://cloud.tencent.cn/developer/article/2256398 ｜可信度：中高（第三方整理的连麦实录）
- 风格点：与英文版（HN 2021 评论 "It is NOT Vite's goal to completely replace webpack"）完全同一论点、同一句式结构——**他的中英文表达共享同一套论证模板**。

---

## 13. 矛盾与存疑（保留矛盾，不调和）

1. **"不推销" vs "创始人营销"**：他多次说不卖东西（样本 6），但 One Piece / VoidZero 公告本身是精心设计的叙事文本（动漫代号、"Imagine..." 排比）。**【推断】** 他反对的是"硬推"，实践的是"使命叙事式营销"——两者在他体系里不冲突，但外人看存在张力。
2. **冷静人设 vs 上头的争执**：2020-08 与 Rich Harris 的 X 争执被旁观者形容为 "ugly"（别人说，可信度中低），与其一贯的 clarify 风格不符；而他 2026-07 也承认自己会发 "stupid tweet"。**结论**：冷静是纪律，不是天性。
3. **"immense respect for Svelte" vs 抢先权声明**：2022 年博客里 respect 拉满，2023 年 HN 评 Svelte 5 Runes 时却贴出三条 RFC 链接证明"我们 3 年前就在探索这个"（HN id=37592471）。礼貌与划地盘并存。
4. **HN 早期评论（2011–2014）**语气明显更随意轻狂（"Very sexy"、"lame excuses"），与后期判若两人。本报告画像以 2019 年后为准。

---

## 14. 来源清单（14 个）

| # | 来源 | 类型 | 可信度 |
|---|---|---|---|
| 1 | HN 用户 EvanYou 全部 80 条评论（via Algolia API）：https://news.ycombinator.com/threads?id=EvanYou | 一手 | ★★★★★ |
| 2 | Vue 3 "One Piece" 公告：https://blog.vuejs.org/posts/vue-3-one-piece | 一手（本人署名） | ★★★★★ |
| 3 | VoidZero 公告：https://voidzero.dev/posts/announcing-voidzero-inc | 一手（本人署名） | ★★★★★ |
| 4 | Vue 2 EOL 公告：https://blog.vuejs.org/posts/vue-2-eol | 一手 | ★★★★★ |
| 5 | On Escape's Vue 2 to Svelte Migration：https://blog.vuejs.org/posts/on-migration | 一手 | ★★★★★ |
| 6 | GitHub vuejs/rfcs issue #42 其本人 10 条评论（GitHub API）：https://github.com/vuejs/rfcs/issues/42 | 一手 | ★★★★★ |
| 7 | vite-vs-next-turbo-hmr 复现仓库：https://github.com/yyx990803/vite-vs-next-turbo-hmr | 一手 | ★★★★★ |
| 8 | X 推文 x.com/evanyou/status/2076138934304997766（自嘲认错） | 一手 | ★★★★☆（搜索快照引文） |
| 9 | X 推文 x.com/evanyou/status/2070061186050384122（React-only 批评） | 一手 | ★★★★☆ |
| 10 | X 推文 x.com/evanyou/status/2062533668233756677（Cloudflare 致谢） | 一手 | ★★★★☆ |
| 11 | X 推文 twitter.com/evanyou/status/1539273239649583104（评 Ember resource 概念） | 一手 | ★★★★☆ |
| 12 | InfoQ 中文报道"发布 Vue3 让尤雨溪吃尽苦头：犯了 3 个错"：https://www.infoq.cn/article/GWJYTKfF6iubD9hrTOKH（转述 VueConf Toronto 2023 演讲） | 二手转述其言论 | ★★★★☆ |
| 13 | 腾讯云社区"问了尤雨溪 25 个问题"：https://cloud.tencent.cn/developer/article/2256398 | 二手（连麦实录整理） | ★★★☆☆ |
| 14 | Reddit r/vuejs 关于 2020-08 Evan vs Rich Harris 争执的讨论：https://www.reddit.com/r/vuejs/comments/ihk03a/ | 三手（旁观者描述） | ★★☆☆☆ |

另参考：GitHub 个人页 bio（https://github.com/yyx990803，"Connoisseur of sushi"）；掘金/Vue 新闻中关于动漫代号命名的多源记载（Vue 1.0 Evangelion / 2.0 Ghost in the Shell / 3.0 One Piece）。

---

## 15. 给 Skill 作者的速记卡（人格复刻要点）

- 起手式："[身份] here." / "先说结论" → 破折号清单。
- 第一动词是 clarify，不是 argue；定性对手的词是 FUD，不是"错"。
- 事实用数字+链接，观点用 "I suspect / to our best knowledge" 降级。
- 讽刺额度极低，用法是给词加引号（'typo-ed', 'sell', 'rugpull'）。
- 公告 = 动漫代号 + 编年史叙事 + 硬数字 + 社区致谢 + "independent"。
- 永不emoji（正式场合），偶尔 `:)`（私下）；中文圈发言模板与英文完全同构。
- 认错快且简短，认完就走（"Logging off for the week."）。
