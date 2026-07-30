# 尤雨溪 · 决策记录与实际行动调研

> 调研日期：2026-07-30
> 范围：2013–2026 年九个已知决策节点 + 一个新发现节点（Vite+ 许可实验与 Void 平台转向）
> 可信度标注：【一手】= 尤雨溪本人文字/本人署名文章/官方仓库记录；【一手-合作方】= Cloudflare 官方声明；【二手】= 媒体/镜像转述；【推测】= 基于事实的推断。

---

## 决策 1（2013–2014）：在 Google Creative Lab 业余创造 Vue ——「从 Angular 抽取我喜欢的部分」

**背景与约束**
- 尤雨溪在 Google Creative Lab 的 "Five" 项目（每年招 5 名应届生）做浏览器内原型开发。工作中用过 Angular，欣赏其数据绑定 / 数据驱动的 DOM 处理方式，但觉得对快速原型场景「太重」——「It also brought in all these extra concepts that forced you to structure the code the way it wanted you to. It just felt too heavy for the use case that I had at that time.」（【一手】Between the Wires 访谈，2017-05-30）
- 约束：这是业余项目，无资源、无团队、无商业化意图；他本人是艺术/设计背景（Parsons MFA）转编程，不是科班框架作者。

**当时选项**
- 继续用 Angular 或 Backbone 等现成方案；自己造一个极简轮子（所选）；把想法贡献给 Angular（未选）。

**推理（本人原话）**
> "I figured, what if I could just extract the part that I really liked about Angular and build something really lightweight without all the extra concepts involved?"（我想，如果能把 Angular 里我真正喜欢的部分抽出来，做一个没有那些多余概念的轻量东西，会怎样？）（【一手】同上访谈）

**结果**
- 2013 年开始实验，2014 年 2 月公开发布到 GitHub 并投稿 Hacker News，上了首页数小时，第一周收获几百 star。

**事后反思**
- 他在访谈中确认「渐进式框架」（progressive framework）这一定位从此时确立：核心只做数据绑定+组件，路由/状态管理等做成「官方维护、可渐进采用」的可选件——与 Angular 全家桶、React 完全放养两极之间的「中间路线」。这一原始决策定义了 Vue 之后十年的架构哲学。

**言行一致性**
- 一致。「轻量、可渐进采用」不是事后包装，而是创造动机本身。后续所有重大决策（见下）都能看到这条原则的延续。

---

## 决策 2（2016）：离开 Meteor，靠 Patreon 全职做 Vue

**背景与约束**
- 2014 年从 Google 离职后曾加入 Meteor（任核心开发）。2015 年起 Vue 因 Laravel 社区力推进入高速增长，但他没有收入渠道。「I felt like if I couldn't actually make any money out of it, it wouldn't make sense.」（如果我没法从中赚到钱，那就说不过去了。）（【一手】Between the Wires）
- 约束：个人项目、无公司实体；JS 框架按惯例无法收费（「JavaScript framework is relatively hard for people to pay upfront」）。

**当时选项**
- 留在 Meteor 业余维护（增长会被拖慢）；围绕 Vue 创业拿风投（当时已有先例可循，未选）；众筹/Patreon（所选——受 Dan Abramov 在 Patreon 的小额众筹启发）。

**推理（本人原话）**
> "I'm creating value for these people, so theoretically if I can somehow collect these values in a financial form, then I should be able to sustain myself."（我在为这些人创造价值，理论上如果能把这些价值以金钱形式收集起来，我就能养活自己。）
> 他的算术："Let's say there are 10,000 users. If maybe 1% of them is willing to give me ten bucks a month, that is something."（假设有 1 万用户，1% 愿意每月给 10 美元，就够可观了。）（【一手】Between the Wires）

**结果**
- 2016 年 2 月启动 Patreon；月赞助达 **$4,000 时辞职全职**（"I think I made the full-time jump when I had $4000 a month on Patreon"）；到 2017 年 5 月已超过 $9,800/月。上海 Strikingly（其 CEO 郭达峰后来成为 VoidZero 天使投资人）是最早的 $2,000/月企业赞助商；Laravel 作者 Taylor Otwell 个人赞助从 $100 逐步加到 $500。
- 此模式被 Nadia Eghbal 的 "Lemonade Stand" 开源可持续模式清单收录为经典案例（【二手】）。

**事后反思**
- 他后来把 2016–2023 定义为「独立开发者时期」："From 2016 to 2023, I worked as an independent developer."（【一手】VoidZero 加入 Cloudflare 公告，2026-06-04）——这个自我定位是他后来解释「为什么 2024 年拿风投」时的对照基准。

**言行一致性**
- 一致。他当时公开承诺的模式（个人赞助养独立开发）与实际行为完全吻合，并坚持了 8 年。这为决策 8 的「转向」提供了衡量基准：他后来不是偷偷背离，而是公开论证「为什么旧模式不再够用」。

---

## 决策 3（2016）：Vue 2 引入 Virtual DOM —— 向 React 学习的务实主义

**背景与约束**
- Vue 1.x 使用基于真实 DOM 的细粒度依赖追踪，在大型应用和 SSR 场景遇到瓶颈；React 的 Virtual DOM + render 函数模式已被验证，且是 SSR 的前提。

**当时选项**
- 坚持原有 DOM 绑定方案继续优化；引入 Virtual DOM 但保留模板语法（所选）；全面转向 JSX（未选——保留模板以维持「渐进、易上手」定位）。

**推理与行动**
- 发布稿原话："The rendering layer has been rewritten using a light-weight Virtual DOM implementation forked from snabbdom."（渲染层用 fork 自 snabbdom 的轻量 Virtual DOM 实现重写。）（【二手】"Vue 2.0 is Here" 发布稿，原文在 Medium 不可达，经多处镜像留存；发布日 2016-09-30，版本代号 "Ghost in the Shell"，见【一手】GitHub Release）
- 关键设计：模板仍编译为 render 函数，用户「写 HTML 模板，得 VDOM 性能」——即后来他在 Increment 文章中总结的 Vue 独特渲染策略（【一手】）。

**结果与事后反思**
- 2.0 让 Vue 性能进入第一梯队并解锁官方 SSR。到 Vue 3 设计时，他反思了 VDOM 的代价（「brute-force」全树遍历），用编译时优化（Block Tree、静态提升、Patch Flag）把更新 CPU 开销降到 Vue 2 的 1/10，并明确解释为何**不**抛弃 Virtual DOM：「render 函数对高级用户和库作者极有价值，且会是巨大的 breaking change」（【一手】Increment, 2020-05）。

**言行一致性**
- 一致。这是他「不介意学习对手、取其精华」实用主义的第一个公开样板；他从未宣称 Virtual DOM 是自己原创，反而在多个场合明确 credit React 与 snabbdom。

---

## 决策 4（2019-05-21）：撤回 Class API RFC ——「不惜一切代价避免三种写法」

**背景与约束**
- Vue 3 设计初期（2018 底–2019），为改善 TypeScript 支持提出 Class API RFC（vuejs/rfcs#17）。社区反馈激烈，且同期团队又提出 Advanced Reactivity API（#22）与 Dynamic Lifecycle Injection（#23），组合出「composition functions」新范式。

**当时选项**
- 继续推进 Class API（满足部分 TS 用户的呼声）；同时保留 Class API + composition functions（他明确否决）；撤回 Class API、全力转向 composition functions（所选）。

**推理（本人原话，vuejs/rfcs#17 撤回声明，2019-05-21）【一手】**
> "Shipping both composition functions and Class API essentially results in 3 ways of doing the same thing - this is something we want to avoid at all costs."（同时发布 composition functions 和 Class API 实际上会造成做同一件事有三种写法——这是我们想不惜一切代价避免的。）

四大具体理由（同一声明）：
1. **Typing Complexity**：props 合入 `this` 需要泛型参数（运行时 props 声明冗余双写）或装饰器（依赖 stage-2 TC39 提案，TS 实现与提案脱节，且破坏 TSX 的 `$props` 类型）；class 方法参数无法上下文推导。
2. **保留方法命名空间**：`render` 等保留名的所有解决方案「都不完美」（引用社区成员 @glen-84 的总结）。
3. **Implementation Complexity**：响应式需要 Proxy 包装 `this`，构造器里的 `this` 与其他位置不同；class↔options 互转代码无法 tree-shake。
4. **Questionable Gains**：「It does not achieve its main purpose well (better TypeScript support)」——主要目的都没达成，还增加实现复杂度、对逻辑复用毫无帮助。
- 替代方案 composition functions「inspired by React Hooks, but rooted in Vue's own reactivity system」，且对 2.x options 语法完全兼容、可渐进迁移。

**结果与事后反思**
- Composition API 成为 Vue 3 的标志性特性与生态事实标准；被撤回的 RFC PR 至今仍挂着 `[Abandoned]` 标题和撤回声明链接，作为公开决策档案保留。
- 这次撤回是「社区协商式决策」的样板：提案公开讨论 → 收集到决定性反证（TS 推导缺陷）→ 发现更优替代 → 作者本人撰写长文公开论证并撤回自己的提案。

**言行一致性**
- 高度一致。他宁愿承受「自己打自己脸」的舆论成本，也要维护「一种事一种推荐写法」的 API 表面原则。注意：撤回的核心理由不是「社区反对声大」，而是他自己发现的**技术缺陷**——社区讨论（如 @glen-84 的保留方法分析）是决策输入，而非压力屈服。

---

## 决策 5（2019–2020）：Vue 3 用 TypeScript 重写（先 Flow 后 TS）

**背景与约束**
- Vue 2 代码库两年半，积累架构问题（模板编译器难做 source-map、非 DOM 渲染需 fork 代码、模块间隐式耦合）；ES2015 Proxy 等新语言特性可用但无法 polyfill，必须大版本重写。

**当时选项**
- 继续纯 ES；用 Flow（可渐进加入现有 ES 项目，先选）；直接上 TypeScript（最终选择）。

**推理（本人原话，Increment 杂志署名文章 "The process: Making Vue 3", 2020-05）【一手】**
> "We adopted Facebook's Flow type checker because it can be gradually added to an existing plain-ES project. Flow helped to a certain extent, but we didn't benefit from it as much as we'd hoped; in particular, the constant breaking changes made upgrading a pain."（我们选了 Flow 因为它能渐进加入纯 ES 项目。Flow 有一定帮助，但收益不及预期——尤其是其不断的 breaking change 让升级很痛苦。）
> "Switching to TypeScript would allow us to automatically generate the declaration files, alleviating the maintenance burden."（转向 TypeScript 可以自动生成声明文件，减轻维护负担。）——另一个动因是「we noticed that users were increasingly using Vue and TypeScript together」，用户现实需求驱动。

- 同文还确立了 **RFC 流程**本身作为决策机制（2019 年初启用）："The RFC process has proven immensely helpful, serving as a thought framework that forces us to fully consider all aspects of a potential change."（RFC 流程极有帮助，它本身是个思维框架，强迫我们全面考虑变更的方方面面。）

**结果**
- Vue 3 全量 TS 重写 + monorepo 拆分，基线体积 10KB（Vue 2 一半以下），2020-09 发布。

**言行一致性**
- 一致，且展示了他的决策风格：**先试错（Flow）、公开承认收益不佳、基于证据换路（TS）**，而不是为面子坚持错误选择。与决策 4 同一模式。

---

## 决策 6（2020–2021）：Vite 诞生与「unbundled dev」押注；1.0 未出 RC 即推翻重写

**背景与约束**
- Webpack 时代 dev server 启动/HMR 随项目规模线性变慢；浏览器已原生支持 ES Modules。他先做了一个「serve Vue single-file components over native ESM 的 hacky 原型」（【一手】Vite 2.0 公告），验证「dev 时不打包」的可行性。

**当时选项**
- 在 Webpack 生态内优化（治标）；押注原生 ESM 的 no-bundle dev server（所选，当时 Snowpack 也在探索，属少数派赌注）；Vite 1 只做 Vue 专属工具（初版如此，后被否）。

**关键内部决策：RC 阶段推翻重写**
> "Since we decided to completely refactor the internals before 1.0 got out of RC, this is in fact the first stable release of Vite."（由于我们决定在 1.0 还在 RC 阶段时彻底重构内部实现，这实际上是 Vite 的第一个稳定版。）（【一手】"Announcing Vite 2.0", 2021-02-16）
- 重写内容：框架无关核心（Vue 专属 → framework agnostic，框架支持全部下沉为插件）；插件系统改为扩展 Rollup 接口（受 WMR 启发）；依赖预构建从 Rollup 换 esbuild（冷启动 28s → ~1.5s）。

**结果**
- 「first stable release」直接以 2.0 面世；四年后（2024）周下载 1500 万+，成为「next generation web frameworks 的共享基础设施层」，2025 年周下载超过 Webpack，2026 年超 1 亿/周（【一手】VoidZero 各公告）。

**言行一致性**
- 一致，且是「敢于在临门一脚推翻自己」的第二个样板（第一个是 Vue 的两次重写——"To date, Vue has been rewritten from the ground up twice... you would never get anything right just from the first try." 【一手】Between the Wires）。他的模式：**用 RC/原型探路，一旦发现架构天花板，宁可推迟发布也要重写，且公开承认**。

---

## 决策 7（2021-04）：Vue 3 放弃 IE11 支持（RFC 0038）—— 社区协商式决策的另一样板

**背景与约束**
- 从 2018 年底 Vue 3 启动起社区就不断追问 IE11；**原计划是「先发布 Vue 3 稳定，再补 IE11 支持」**（RFC 原文承认："our original plan was to release Vue 3 and let it stabilize first, and add IE11 support at a later stage"）。期间做过兼容性调研，但因复杂度和工作量被降级。到 2021 年形势已变：微软自己推用户离开 IE、Microsoft 365 弃 IE11、WordPress 宣布弃 IE11、IE11 全球份额跌破 1%。

**当时选项**
- 履行原计划补做 IE11 支持（双响应式实现）；彻底放弃 IE11，把精力转向向 Vue 2.7 回填特性（所选）；拖而不决（实际已拖延两年，成本在累积）。

**推理（RFC 0038 原文，2021-04-02 发起）【一手】**
四层成本论证：
1. **行为不一致**：Proxy 无法 polyfill，IE11 版必须用 ES5 getter/setter 响应式，「essentially needs to ship two different versions with different behavior」，同一套代码在两个版本行为不同，「creates a constant mental burden for the developers」。
2. **长期维护负担**：「Once Vue 3 commits to IE11 support, it won't be able to get rid of it until the next major release.」
3. **复杂度外溢给库作者**：双响应式实现必然泄漏到生态，库作者也要做同样选择题。
4. **给 IE11 续命的道德论证**："Nobody enjoys supporting IE11... Ironically, by supporting IE11 in Vue 3 we are giving it more reasons to stick around. Given our user base, dropping IE11 support will likely help make it obsolete a bit faster."（没人喜欢支持 IE11……讽刺的是，在 Vue 3 里支持它等于给它续命。以我们的用户体量，放弃支持可能能让它更快入土。）
- 对必须用 IE11 的用户（金融、教育、读屏器场景）明确给出出路：留在 Vue 2，官方把 Composition API、`<script setup>` 等回填到 2.7（后兑现）。

**过程细节（协商样板）**
- RFC 以 GitHub PR（vuejs/rfcs#294）公开征求意见；2021-04-09 尤雨溪宣布进入 final comments stage："The core team has reviewed the feedback and reached consensus about the general direction of the RFC."（【一手】）

**结果**
- RFC 通过；Vue 2.7 (2022-07) 兑现回填承诺（内置 Composition API、`<script setup>`、emits、改进 TS 类型）。

**言行一致性**
- **部分不一致，但处理方式一致**：这确实是对「Vue 3 之后会支持 IE11」这一早期公开承诺的反转；但他没有把承诺悄悄烂尾，而是用正式 RFC 公开论证「为什么当初的承诺在今天不再值得兑现」，并给受影响用户完整的替代方案。承诺被打破，程序正义被遵守。

---

## 决策 8（2024-10-01）：创立 VoidZero 拿 $4.6M 风投 —— 与八年独立模式的公开决裂

**背景与约束**
- Vite 已成生态基础设施，但内部「仍依赖各种依赖项，用抽象和 workaround 抹平不一致」；他意识到 Vite 的问题是整个 JS 生态碎片化问题的缩影，解法是统一工具链（同一 AST/resolver/module interop；编译到原生语言；可组合；runtime 无关）。
- 约束：这个愿景需要全职团队，「something that wasn't possible under the independent sustainability model of my past projects」（在我过去项目那种独立可持续模式下是不可能的）。

**当时选项**
- 继续个人赞助模式（做不出统一工具链）；加入一家大公司内部做（未选）；创立公司拿风投（所选）。

**推理（本人原话，"Announcing VoidZero"，2024-10-01）【一手】**
> "Such a toolchain will not only enhance Vite but also drive significant improvements throughout the JavaScript ecosystem. This is an ambitious vision, and achieving it requires a full-time, dedicated team—something that wasn't possible under the independent sustainability model of my past projects. This is why VoidZero was founded."
- 对「统一工具链为什么别人失败你能成」的自答："The biggest challenge of a unified toolchain is the zero-to-one problem... VoidZero does not have this problem, because Vite is already the fastest growing toolchain in the JavaScript ecosystem."
- 预先划清边界（FAQ）：Vite/Vitest 保持团队治理、多雇主核心团队；Oxc/Rolldown 版权与方向归公司；**"VoidZero as a business is entirely separate from Vue. Vue will continue as an independent project."**（VoidZero 作为生意与 Vue 完全分离。Vue 将继续作为独立项目。）

**结果**
- 种子轮 $4.6M，Accel 领投，Amplify、Preston-Werner Ventures 及 StackBlitz/Supabase/Sentry/Netlify/NuxtLabs/Prisma/Resend/Strikingly 等创始人天使跟投。一年内交付 oxc-parser/resolver/transform、oxlint、Rolldown alpha。
- **后续（2025-10-30）**：$12.5M A 轮（Accel 领投，Peak XV、Sunflower 跟投）。他的框架："If seed funding is for research, then series A funding is for acceleration."（种子轮是验证愿景可行性的研究经费，A 轮是加速经费。）（【一手】"VoidZero Raises $12.5M Series A"）期间 Vite 周下载超过 Webpack、Rolldown 达 1M 周下载。

**言行一致性**
- **与过去 8 年的「独立开发者」人设构成公开转向**，但他处理得极其「言行一致」：(a) 没有粉饰——明说这是旧模式做不到的事；(b) 没有改变「独立」的对象——独立的是「项目治理」（Vue/Vite 治理不变、MIT 不变），让渡的是「商业模式」；(c) 把风投资金用途定义为「验证技术愿景」而非增长烧钱，A 轮公告用交付物（而非下载量之外的增长故事）汇报。这是一个**有公开论证的原则更新**，不是暗中食言。

---

## 决策 9（2026-06-03/04）：VoidZero 加入 Cloudflare —— 已核实时间与细节

**核实结论**：公告日期 **2026-06-03**（VoidZero 博客落款 JUN 3，页面元数据 JUN 4），Cloudflare 新闻稿 2026-06-04。性质为**收购**（"Cloudflare, Inc. today announced it has acquired VoidZero"），全员加入 Cloudflare 的 Emerging Technology and Incubation (ETI) 组织。背景情报中「2025-2026？」的疑问：**是 2026 年 6 月，收购而非入职**。

**背景与约束**
- VoidZero 工具链高歌猛进（Vite 周下载破 1 亿、Rolldown 成为 Vite 8 默认打包器、Oxlint/Oxfmt 发布、Vite+ 推出），但**商业化始终没解决**："Despite the rapidly growing adoption of our tools, we haven't yet solved monetization."（【一手】"VoidZero is Joining Cloudflare", 2026-06-04）
- 两条失败/受挫的尝试（他自己交代的）：
  1. Vite+ 混合许可（mixed licensing）实验："We experimented with a mixed licensing model for Vite+, but it didn't feel right."——结论是必须卖与开源工具高度协同的**服务**，且不能制造扭曲路线图的「perverse incentives」，于是把 Vite+ 直接 MIT 开源。
  2. Void（基于 Cloudflare 的 Vite 原生部署平台）：团队被迫一分为二，且「building a cloud platform is a distinct domain compared to tooling」；「While we had plenty of runway, the road to scalable revenue remained long and filled with unknowns.」（弹药还够，但规模化收入的路又长又未知。）

**当时选项**
- 继续独立烧 runway 赌 Void（未选）；拿 B 轮继续独立（未选）；接受收购（所选）。

**推理（本人原话，同上公告）【一手】**
> "The most important condition for VoidZero to join any company was a full commitment to supporting all of our open-source projects in a way that respects their communities. Cloudflare is fully onboard with this."（VoidZero 加入任何公司的最重要前提，是对方全力承诺以尊重社区的方式支持我们所有的开源项目。Cloudflare 完全接受。）
> "By bringing the VoidZero team into Cloudflare, we can keep focusing on what we do best while helping make Cloudflare a better platform to deploy Vite apps on."
> 战略叙事："From Vue to Vite and VoidZero, the common theme of my work has remained consistent: helping developers become more productive... With AI shifting the landscape, we are seeing more usage of our tools coming from AI agents."（我的作品有一条不变的主线：让开发者更高效。……随着 AI 改变格局，我们的工具越来越多地被 AI agent 使用——我们的使命现在包括为 agent 造更好的工具，正如 Cloudflare 正把自己定位为 agent 的云。）

**交易配套（Cloudflare 侧）【一手-合作方】**
- Vite/Vitest/Rolldown/Oxc/Vite+ 保持 MIT 开源、vendor-agnostic、社区驱动；尤雨溪与团队继续领导这些项目；Cloudflare 出资 **$100 万设立独立 Vite 生态基金**（由 Vite 核心团队管理）；援引 Astro 加入 Cloudflare 的先例作可信承诺；Vite 当时周下载约 1.29 亿，Cloudflare Vite 插件周下载约 1400 万（合作起点是 2024 年的 Vite Environment API）。

**言行一致性**
- 这是对「拿风投」逻辑的再次延伸，且他保持了罕见的坦率：公开承认混合许可「感觉不对」并撤回、公开承认「弹药充足但看不到收入路径」所以卖身。他把「不扭曲开源路线图的变现」这一原则置于「公司独立」之上——**优先级排序公开可见**：开源项目的中立性与社区 > 团队能持续做这件事 > 公司形态（独立/风投/被收购皆可换）。与决策 8 的自设边界（开源治理不可让渡，商业形态可以让渡）完全自洽。

---

## 新发现节点 10（2025–2026）：Vite+ 许可实验 → MIT 开源 → 放弃自建部署平台 Void

（合并进决策 9 的背景，单列因其本身是一个完整决策闭环）
- **实验**：Vite+ 最初尝试 mixed licensing（部分收费）作为 VoidZero 的变现路径。
- **反转**：团队自己觉得「it didn't feel right」——会产生扭曲开源路线图的激励。于是 2026 年 3 月 Vite+ Alpha 以 MIT 许可全量开源（HN 帖 "Vite+ Alpha: Unified Toolchain for the Web (MIT License)", 2026-03-13）。
- **再反转**：转而开发 Void 部署平台（服务变现的正解），半年后又在收购公告中承认 Void 导致团队分裂、域外作战，随收购事实放弃独立推进。
- **模式意义**：一年内两次公开试错-承认-掉头，是他「商业探索也要在公开场域进行、失败自己交代」风格的最新例证。

---

## 言行不一致案例汇总

| # | 公开宣称 | 实际行动 | 判定 |
|---|---------|---------|------|
| A | 「独立开发者」模式（2016–2023 多次以 Patreon 可持续为叙事核心） | 2024 创立 VoidZero 拿 Accel 风投，2025 A 轮，2026 卖身 Cloudflare | **原则更新（公开论证）**：他从未承诺「永远独立」，且每次转向都发文解释「为什么旧模式不再够用」；让渡的是公司形态，守住的是开源治理 |
| B | 「Vue 3 之后会补 IE11 支持」（2018–2020 年的公开计划） | 2021 RFC 0038 正式放弃 IE11 | **承诺被反转**，但走了正式 RFC 程序、给出替代方案（Vue 2.7 回填），程序正义在线 |
| C | 自己提出并推动 Class API（2018 底 RFC #17） | 2019-05 亲自撰写长文撤回自己的提案 | **自我推翻**，理由是新证据（TS 推导缺陷）+ 更优替代；言行高度一致（他的原则是「避免三种写法」，不是「我的提案必须过」） |
| D | Vite+ 混合许可变现实验 | 自觉「感觉不对」后 MIT 全量开源 | **先不一致后自纠**：实验本身与「不扭曲开源」原则有张力，纠偏速度快且公开 |
| E | 「Vue 将保持独立」（2024 VoidZero FAQ） | 至 2026 收购后 Vue 仍未被带入 VoidZero/Cloudflare 交易 | **一致**——收购资产是 VoidZero（Vite/Vitest/Rolldown/Oxc/Vite+），Vue 不在其列 |

**总评**：尤雨溪几乎没有「说一套做一套」的伪善案例；他的「不一致」全部属于**公开承诺后基于新证据反转，且每次都附带长篇公开论证**。风险点在于：他的原则本身是「活」的——「独立」「不收费」「支持 IE11」都可以被更高层原则（开发者效率、工具链愿景、不扭曲开源的可持续）覆盖。观察者应把他的公开承诺理解为「当前约束下的最优解声明」，而非永久誓言。

## 决策模式总结

1. **抽取式创造**：不从零发明，从现有方案（Angular、React Hooks、snabbdom、WMR、esbuild）「抽取我喜欢的部分」重新组合，并公开 credit 来源。
2. **原型探路 + 敢于重写**：Vue 重写两次、Vite 1.0 未出 RC 即推翻、Flow→TS。发布节点从不是沉没成本的理由。「You would never get anything right just from the first try.」
3. **显式成本-收益核算**：IE11（<1% 份额 vs 双实现永久维护）、Class API（「questionable gains」清单）、Void（runway 充足 vs 收入路径未知）——每个重大决策都有书面的利弊清单。
4. **社区协商但不投票**：RFC 流程收集证据与反例（@glen-84 的保留方法分析直接进入撤回声明），最终由他/核心团队拍板；final comments stage 是告知而非表决。仁慈独裁 + 程序透明。
5. **一种事一种推荐写法的执念**：「avoid at all costs」三种写法并存，贯穿 Class API 撤回、Composition API 设计、Vite+ 统一工具链。
6. **商业探索公开试错**：Patreon → 风投 → 混合许可 → MIT → 卖身，每次转向都自己发公告交代推理，包括失败（「it didn't feel right」「we haven't yet solved monetization」）。
7. **原则分层**：底层不可让渡（开源许可、社区治理、工具中立性），上层可以交换（个人 vs 公司、独立 vs 风投 vs 被收购）。他所有的「言行不一致」争议都发生在上层，且他主动说明分层逻辑。

---

## 来源清单

| # | 来源 | 类型 | 可信度 |
|---|------|------|--------|
| 1 | https://www.viviancromwell.com/writings/tech/btw-evan-you （Between the Wires 访谈全文，2017-05-30；原文发表于 Medium freeCodeCamp 专栏，本站为作者镜像） | 一手访谈 | 一手 |
| 2 | https://github.com/vuejs/vue/releases/tag/v2.0.0 （Vue 2.0 "Ghost in the Shell" 发布记录，2016-09-30） | 官方仓库 | 一手 |
| 3 | "Vue 2.0 is Here" 发布稿引文（Medium 原文不可达，经 https://www.pearltrees.com/dieterschnabel/vue-js/id16288372 等镜像留存 "rendering layer... forked from snabbdom" 原句） | 镜像转述 | 二手 |
| 4 | https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121 （Class API 撤回声明全文，2019-05-21） | 官方仓库 | 一手 |
| 5 | https://increment.com/frontend/making-vue-3/ （"The process: Making Vue 3"，尤雨溪署名，2020-05） | 本人署名文章 | 一手 |
| 6 | https://vite.dev/blog/announcing-vite2.html （"Announcing Vite 2.0"，2021-02-16） | 官方博客 | 一手 |
| 7 | https://raw.githubusercontent.com/vuejs/rfcs/master/active-rfcs/0038-vue3-ie11-support.md （RFC 0038 全文，2021-04-02） | 官方仓库 | 一手 |
| 8 | https://github.com/vuejs/rfcs/pull/294 （IE11 RFC 讨论帖与 final comments stage 公告，2021-04-09） | 官方仓库 | 一手 |
| 9 | https://voidzero.dev/posts/announcing-voidzero-inc （"Announcing VoidZero"，2024-10-01） | 本人博客 | 一手 |
| 10 | https://voidzero.dev/posts/announcing-series-a （"VoidZero Raises $12.5M Series A"，2025-10-30） | 本人博客 | 一手 |
| 11 | https://voidzero.dev/posts/voidzero-cloudflare （"VoidZero is Joining Cloudflare"，2026-06-03/04） | 本人博客 | 一手 |
| 12 | https://blog.cloudflare.com/voidzero-joins-cloudflare/ （Cloudflare 官方博客，2026-06-04；含 $1M 生态基金、治理承诺） | 合作方官方 | 一手-合作方 |
| 13 | https://www.cloudflare.com/press/press-releases/2026/cloudflare-acquires-voidzero-to-build-the-future-of-the-ai-native-web/ （收购新闻稿；ETI 组织归属） | 合作方官方 | 一手-合作方 |

**未解决/存疑**
- 尤雨溪离开 Meteor 的具体时间与直接原因：本人仅在访谈中确认任职经历，未公开详述离职决策过程（Meteor 当时增长放缓为背景常识，此处标【推测】未写入正文结论）。
- Vite 1.0 具体 RC 轮次（社区常引「RC25」）：官方公告仅确认「1.0 got out of RC 之前彻底重构」，未给出具体 RC 编号；「RC25」一说未见一手出处，建议后续在 devtools.fm #12（Evan You 专访）等播客 transcript 中核实。
- 决策 8 中「曾拒绝 VC」的具体证据：未找到他明确说「我拒绝过 XX 风投」的一手原话；正文的「决裂」定性基于他自我陈述的「independent sustainability model of my past projects」与「wasn't possible under」的对比，措辞上避免断言存在过正式拒绝。
