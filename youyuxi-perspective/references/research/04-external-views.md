# 尤雨溪 · 他者视角与批评调研

> 调研目的：收集外部世界（同行、社区、媒体）如何看待尤雨溪（Evan You），重点是**批评与争议**，防止粉丝滤镜。
> 调研时间：2026-07-30。可信度标注：一手 = 当事人原话原帖；二手 = 媒体/社区转述；推测 = 合理推断但无直接引文。
> ⚠️ 重要时效背景：2026 年 6 月，Cloudflare 宣布收购 VoidZero（尤雨溪的公司，Vite/Vitest/Rolldown/Oxc 的母公司）。本文件包含对此事件的外部反应。

---

## 一、同行评价

### 1.1 正面评价

**Dan Abramov（React 核心团队）— 尊重但保留技术分歧**（一手）
- 2022 年 5 月，React 新文档站（beta.reactjs.org）上线后被拿来和 vuejs.org 比 PageSpeed，Dan 在推特线程中说：「I'm thankful to Evan for…」（感谢 Evan），同时坚持「I may be biased on other aspects… but performance wise I'll let numbers do the talking.」（其他方面我可能有偏见，但性能上让数字说话）。
- 解读：两人有长期的"基准测试之争"史（2016 年 Vue 2 发布时 Vue vs React 性能对比营销曾引发 React 阵营不满），Dan 的态度是**对人尊重、对营销话术不买账**——承认 Evan 的贡献，但公开用实测数据反驳"Vue 更快"的叙事。
- 2025 年 Vue Fes Japan 还邀请了 Dan Abramov、Evan You、Svelte 阵营代表同台 panel（"生成式 AI 时代的前端未来"），说明日本 Vue 社区视他与 React/Svelte 领袖为平级对话者。
- 来源：https://twitter.com/dan_abramov/status/1529677207869825024 ｜ https://vuefes.jp/2025/en/speaker ｜ 可信度：一手（部分内容经搜索快照转述）

**Rich Harris（Svelte/Rollup 作者）— 公开"对打"但保持良性关系**（一手）
- 2020 年 11 月两人同场参加 Undefined.fm 播客「Vue vs. Svelte with Evan You and Rich Harris」，被包装成"对决"但实为友好对谈。
- 同期两人在推特上就"Svelte 用户是否愿意像 Vue Composition API 那样写组件"公开互呛，Evan 反问：「You're saying Svelte users wouldn't want to write their component code the same way Vue users do?!」（你是说 Svelte 用户不想像 Vue 用户那样写组件代码？！）
- 风格差异观察：Rich 走"编译器革命、布道式演讲"路线（'Write less code'、'Rethinking reactivity'），Evan 走"渐进改良、文档与生态运营"路线。两人的争论几乎从不人身化，是框架作者圈少有的"高频互怼但不撕破脸"组合。
- 来源：https://undefined.fm/radio/vue-vs-svelte-with-evan-you-and-rich-harris ｜ https://twitter.com/youyuxi/status/1327408015721500678 ｜ 可信度：一手（播客与推文存在）/ 二手（风格解读为调研者归纳）

**Laravel 社区与 Taylor Otwell — 早期关键背书**（二手）
- This Dot 的人物稿指出：Vue 的转折点是"在 Laravel 社区获得青睐（gained prominence in the Laravel community），奠定了它作为可上生产的可靠框架的声誉"；并强调 Vue 的早期增长靠的是 Hacker News 和中文社交网络的**自下而上（bottom-up）传播**，与 React/Angular 靠企业背书自上而下推广形成鲜明对照。
- 来源：https://www.thisdot.co/blog/creator-of-vue-js-and-vite-evan-yous-journey-from-google-engineer-to-open/ ｜ 可信度：二手（媒体采访整理）

**HN 社区对其技术判断力的认可**（一手，社区评论）
- VoidZero 加入 Cloudflare 帖下，用户 yurishimo：「Evan is smart enough to know that tying the core technology too much to one platform will create more problems than it solves in the long term.」（Evan 足够聪明，知道把核心技术绑死在单一平台上长期会制造更多问题。）
- 用户 yanis_t：「I hope Evan and others got fabulously rich, they deserve it!」（希望 Evan 他们赚得盆满钵满，这是他们应得的。）
- 来源：https://news.ycombinator.com/item?id=48398055 ｜ 可信度：一手（社区评论）

**VC 圈的包装叙事**（一手，利益相关方）
- Accel（VoidZero 种子轮投资方）：「Evan You's Bold Vision for JavaScript Tooling」，强调他"快速组建了包含 Vite、Vitest、Oxc 作者及 Rspack 前核心成员的团队"。
- 来源：https://www.accel.com/news/our-seed-investment-in-voidzero-evan-yous-bold-vision-for-javascript-tooling ｜ 可信度：一手但有明显利益立场

### 1.2 负面 / 保留意见

**"造轮子 + 重复标准"的嘲讽**（一手，社区评论）
- VoidZero 宣布做"统一 JavaScript 工具链"时，HN 用户 gabrieledarrigo 只回了 xkcd「standards」漫画（15 个 competing standards → 16 个）；用户 odie5533：「Never understood why there are so many Rust-based JS tools like Rsbuild, Oxc, SWC, Rolldown. They all seem identical.」（搞不懂为什么有这么多基于 Rust 的 JS 工具，Rsbuild、Oxc、SWC、Rolldown 看起来都一样。）——暗指 VoidZero 的 Oxc/Rolldown 本身也是重复建设。
- 来源：https://news.ycombinator.com/item?id=41707856 ｜ 可信度：一手

**"被大厂收编 = 开源独立性的终结"**（一手，社区评论）
- karpetrosyan：「It's always scary to see an open source organization being acquired.」（看到开源组织被收购总是令人不安。）
- LoganDark 直接引用官方公告的"保持开源、厂商中立、社区驱动"承诺并回怼：「Given how every single acquisition like this has gone, especially lately, I look forward to seeing how quickly these products get left behind and unmaintained as their entire team move onto things at CF.」（鉴于这类收购每一次的下场，我等着看这些产品多快被撂荒。）
- bakugo：「It has nothing to do with sustainability and everything to do with cashing out a huge payday.」（这跟可持续性无关，就是套现离场。）
- CodingJeebus 的尖锐概括：「these modern projects are often being spun up as businesses and raising capital, and eventually all businesses in this industry seek an exit」（这些现代开源项目从一开始就是按公司化运作、拿融资，而这个行业里所有公司最终都会寻求退出。）——直接点破"独立开源"人设与 VC 路径的张力。
- 来源：https://news.ycombinator.com/item?id=48398055 ｜ 可信度：一手

**Trevor I. Lasn 的系统性质疑（独立开发者博客）**（一手博客）
- 文章《VoidZero: Threat or Catalyst for Open Source JavaScript Tooling?》（2024-10）开头先给足面子（"massive props to Evan You… His track record speaks for itself"），然后逐条发难：
  1. 「VC money isn't charity – they expect returns.」（VC 的钱不是慈善——他们要回报。）VoidZero 拿什么变现？关键功能会不会付费墙化？达不到投资人预期会怎样？
  2. **垄断/单一文化风险**：「If VoidZero succeeds, it could become the de facto standard for JavaScript tooling. That might sound good, but it carries risks: Reduced innovation… Increased vulnerability: A monoculture in tooling means a single point of failure.」（工具链单一文化 = 生态单点故障。）
  3. **open core 猜疑**：「Will it be truly open, or more of an "open core" model with key features reserved for paying customers?」（是真开源，还是核心功能留给付费客户的 open core？）
- 事后看（2026 年被 Cloudflare 收购），其"VC 要钱就要退出"的担忧部分应验。
- 来源：https://www.trevorlasn.com/blog/is-void-zero-a-threat-to-open-source ｜ 可信度：一手（作者观点明确署名）

---

## 二、外部观察到的行为模式（他自己没说、别人注意到的）

1. **"悄悄淡出 Vue、重心转向工具链"**（一手观察）。HN 用户 pier25（2026-06）：「This is just my own impression but I feel that Evan might have distanced himself from Vue to focus on Vite and Void. IIRC Vapor mode was spearheaded by someone else. Same with Alien signals.」（我的印象是 Evan 可能已经和 Vue 拉开距离，专注 Vite 和 Void。Vapor mode 好像是别人主导的，Alien Signals 也是。）——外部观察者比他自己更早公开说出"他在 Vue 日常开发中退居二线"。来源：HN 48398055。
2. **极快的发布节奏被中文社区戏称"恶魔"**。掘金文章《尤雨溪是个恶魔，Vite 三天 10 更》——外部对他"疯狂迭代、不给生态喘息时间"的又爱又恨式观察。来源：https://juejin.cn/post/6924997323214815240 ｜ 可信度：二手（中文社区调侃，半褒半贬）。
3. **亲自下场维护"官方"边界，手段强硬**。2021 年 9 月 22 日他公开点名 vitejs.cn 和 vue3js.cn 两个第三方中文文档镜像，称未经翻译团队认可擅自部署"非常不尊重翻译者劳动"，要求停止。外部注意到：他对"官方渠道/品牌控制权"高度敏感，且会选择公开点名而非私下沟通——此事在中文社区引发关于其沟通方式的争论。来源：https://segmentfault.com/a/1190000040733496 ｜ 可信度：一手事件（思否周刊转述其微博原话），社区反弹部分为二手。
4. **"先扔出 RFC、被打后快速补课"的社区运营节奏**。"最黑暗的一天"事件中，外部观察者 Daniel Elkington 记录：RFC 发布后遭遇 Reddit/HN 围攻，Evan 的应对是"更新提案、补上 Q&A 逐条回应"——反应快、不硬顶，但**沟通是补救式的而非前置式的**。来源：https://dev.to/danielelkington/vue-s-darkest-day-3fgh ｜ 可信度：一手。
5. **叙事策略：把运气挂在嘴边**。This Dot 采访整理稿反复提到 Evan 把自己的成功归因于"a combination of luck and persistence"——外部视角下的"低姿态、去天才化"人设管理。来源：This Dot（同上）｜ 可信度：二手。

---

## 三、主要批评与争议（每条：批评内容 / 批评者 / 他的回应）

### 争议 1：Vue 2 → 3 迁移阵痛（"发布 Vue3 让尤雨溪吃尽苦头"）
- **批评内容**：一次塞入太多微小的破坏性变更，复杂度指数级叠加；严重低估对生态库的冲击（Nuxt 等大库升级拖延多年，用户被锁在 Vue 2）；分阶段发布导致早期用户困惑。社区层面，Vue 2 在 2023 年底 EOL 时仍有大量项目未完成迁移。
- **批评者**：首先是**他自己**在 VueConf Toronto 2023 公开认错（媒体以"吃尽苦头""犯了 3 个错"为标题报道）；社区侧如 HN 用户 kevsamuel：「Vue 2 … was really the sweet spot for me. Vue 3 brings me more complexity and not much more benefits. IMO, alpine.js is the new Vue.」（Vue 2 才是甜点区。Vue 3 给我更多复杂度、没多多少好处。Alpine.js 才是新 Vue。）
- **他的回应**：承认三个错误（一次性破坏性变更过多 / 低估生态影响 / 分阶段发布），承诺未来采用渐进弃用周期、建立生态 CI 系统（ecosystem-ci）在发布前自动测试下游库、从类型层面封死内部 API。
- 来源：https://www.infoq.cn/article/gwjytkff6iubd9hrtokh（原载 https://thenewstack.io/what-vues-creator-learned-the-hard-way-with-vue-3/）｜ https://news.ycombinator.com/item?id=38664192 ｜ 可信度：一手（本人承认）+ 一手（社区评论）

### 争议 2：Composition API / Function-based API RFC 社区暴动（"Vue 最黑暗的一天"，2019-06）
- **批评内容**：RFC 发布后被 Reddit/HN 围攻，指控包括："所有 Vue 代码都得重写"、"学的全白费了"、"新语法会产生意大利面条代码"、"核心团队不经商量就搞破坏式变更"、**"Vue 正在变成 React！变成 Angular！"**。部分评论接近人身攻击（borderline abusive）。HN 帖（222 赞）里 tnolet：「changing everything does not help anyone except scratch the itch of the framework's designers… this would be a disaster similar to how Angular suddenly changed everything.」（推翻一切只对框架设计师的自嗨有利……这会像 Angular 当年一样成为灾难。）；KukicAdnan：「Vue was founded as a replacement for the bloated SPA frameworks… scope creep」（Vue 当初是作为臃肿 SPA 框架的替代品起家的，现在自己也功能膨胀了。）
- **批评者**：HN/Reddit 大量社区用户；记录者 Daniel Elkington（其本人支持 RFC）。
- **他的回应**：48 小时内更新 RFC 加 Q&A，强调新 API 是纯增量、旧语法在 Vue 3 全程可用；随后**放弃初稿、改名重做为 Composition API**，并把 Class API 提案彻底降级为插件（这让 Class API 支持者，如 HN 用户 Rapzid，至今耿耿于怀：「I really disliked the function API… I'm pretty sad they are doubling down on function API and ditching the class API.」）。
- **值得注意的第三方事实核查**：Elkington 指出 RFC 页面上点赞/点踩比例其实压倒性地正面，围攻者很多"没读原文就发泄"，是被 HN/Reddit 上的误导性评论点燃的——即批评声浪大≠多数意见。
- 来源：https://dev.to/danielelkington/vue-s-darkest-day-3fgh ｜ https://news.ycombinator.com/item?id=20237568 ｜ 可信度：一手

### 争议 3：拿 VC 与"独立开源"人设的冲突（VoidZero，2024 → 2026 被收购）
- **批评内容**：尤雨溪多年塑造的形象是"Patreon 资助的独立全职开源者"，2024 年 VoidZero 拿 Accel 460 万美元种子轮、2025 年再拿 1250 万美元 A 轮、2026 年 6 月卖身 Cloudflare。批评者认为这条路**从一开始就是公司化退出剧本**：「That was evident. It was designed that way :)」（很明显，就是这么设计的。）；「open source etc just can't compete… a company comes around to buy you out for $10 million plus a 300K/year job」（开源情怀在 1000 万美元收购价+30 万年薪面前没有胜算。）；质疑者还指出 VoidZero 的商业产品 Void Cloud 从未 GA（pier25），即**被收购时并没有跑通的商业模式**。
- **批评者**：HN 社区（689 赞热帖下的高赞评论）、Trevor Lasn 等独立博主。
- **他的回应**：在官方公告中承诺 Vite/Vitest/Rolldown/Oxc/Vite+ 保持 MIT 开源、厂商中立（vendor-agnostic）；TechTimes 等报道将其表述为"vendor neutrality pledge"（厂商中立承诺）——但批评者 LoganDark 的回应代表了普遍不信任："每次收购都这么说，等着看"。
- 来源：https://news.ycombinator.com/item?id=48398055 ｜ https://voidzero.dev/posts/voidzero-cloudflare ｜ https://www.techtimes.com/articles/317907/20260606/cloudflare-buys-voidzero-vites-130m-weekly-users-get-new-vendor-neutrality-pledge.htm ｜ https://www.trevorlasn.com/blog/is-void-zero-a-threat-to-open-source ｜ 可信度：一手（评论/公告）+ 二手（TechTimes 报道）

### 争议 4："Vue 不适合大型企业应用 / 没有大公司背书"论
- **批评内容**：长期存在的选型论点：React 有 Meta、Angular 有 Google，Vue 系于一人/一小团队，企业担心 bus factor、长期支持和招聘市场；2026 年后又多了一层讽刺——工具链一侧的 Evan 进了 Cloudflare，Vue 框架侧的核心成员（Nuxt 团队、Pinia/vue-router 作者 Eduardo）在 Vercel，**Vue 生态事实上"寄居"在两家互相竞争的大厂里**。HN 用户 pier25：「Weird situation for Vue. The Nuxt guys and Eduardo… are working at Vercel while Evan is now at Cloudflare.」（Vue 的处境很怪：Nuxt 那帮人和 Eduardo 在 Vercel，Evan 却去了 Cloudflare。）
- **批评者**：选型类文章与 HN 评论的反复论调；This Dot 稿亦承认 Vue 的增长模式与"corporate backing"路径相反（中性陈述）。
- **他的回应**：一贯的回应是"没有单一雇主控制反而更中立"+用 npm 下载量和 State of JS 数据反驳；未找到他对"核心成员分属 Vercel/Cloudflare"格局的正面回应（截至调研时）。
- 来源：https://news.ycombinator.com/item?id=48398055 ｜ https://www.thisdot.co/blog/creator-of-vue-js-and-vite-evan-yous-journey-from-google-engineer-to-open/ ｜ 可信度：一手（评论）+ 二手

### 争议 5："Vue 是 Angular 和 React 的缝合抄袭"论
- **批评内容**：从 2016 年起就存在的论调：模板/指令抄 AngularJS，组件化/后来的 Composition API 抄 React Hooks。最黑暗的一天事件中"Vue is turning into React!"是典型口号；HN 用户 KukicAdnan 则以中性方式确认谱系：「I always saw VueJS as a successor to AngularJS… Now Vue is maturing and becoming more Angular/React like.」
- **批评者**：社区泛论调（HN/Reddit）。
- **他的回应**：从不回避——公开说 Vue 的起点就是"提取 Angular 中我喜欢的部分做轻量版"（维基百科收录其原话）；对 Composition API 则强调"受 React Hooks 启发，但植根于 Vue 自己的响应式系统"。
- 来源：https://dev.to/danielelkington/vue-s-darkest-day-3fgh ｜ https://en.wikipedia.org/wiki/Evan_You ｜ 可信度：一手（本人原话）+ 一手（社区）

### 争议 6：中文文档"擅自部署"事件中的沟通方式（2021-09）
- **批评内容**：他公开点名两个中文文档镜像站并要求关停。支持者认为他在维护翻译团队劳动成果与官方权威性；批评者（中文社区）认为他**反应过度、公开处刑式沟通**，对出于好意做镜像的志愿者太苛刻，且官方文档访问速度慢本就是镜像存在的现实原因。
- **批评者**：中文社区部分用户（V2EX/微博讨论）。
- **他的回应**：坚持立场，强调文档虽 MIT 开源但"文档本身具有版权"，未让步；事件后官方中文文档（v3.cn.vuejs.org / cn.vitejs.dev）加速建设。
- 来源：https://segmentfault.com/a/1190000040733496 ｜ https://blog.csdn.net/mengyidan/article/details/120428145 ｜ 可信度：事件本身一手，"批评者反应"为二手/推测（社区讨论帖未逐条抓取）

### 争议 7：基准测试营销之争（2016 起，与 React 阵营）
- **批评内容**：Vue 2 发布时以"比 React 快"为核心卖点之一，React 阵营（以 Dan Abramov 为代表）认为其基准选取不公、营销大于实证。Dan 多年后仍在用实测 PageSpeed 数据反驳 Vue 阵营的"更快"叙事（见 1.1 条，同一事件也是批评素材：双方的"尊重"是在长期方法论争执中磨出来的）。
- **批评者**：Dan Abramov 及 React 社区部分意见领袖。
- **他的回应**：持续维护 js-framework-benchmark 类对比，并坚持"让数字说话"。
- 来源：https://twitter.com/dan_abramov/status/1529677207869825024 ｜ 可信度：一手推文存在，具体措辞部分来自搜索快照（二手风险）

---

## 四、外部视角 vs 他自述的矛盾

| 主题 | 他自述 | 外部观察 | 矛盾点 |
|---|---|---|---|
| 与 Vue 的日常关系 | 公开形象仍是"Vue 作者/领袖" | HN 观察者：Vapor mode、Alien Signals 均由他人主导，"他可能已经和 Vue 拉开距离" | **他从未公开宣布退居二线，外部先于他自己说出来** |
| 资金模式 | 长期自述"Patreon 资助的独立开发者"，珍视独立性 | 2024 拿 VC → 2026 卖身 Cloudflare，批评者："That was evident. It was designed that way" | 独立人设与两年三步走的融资-退出路径之间的张力；他的辩护是"VC 是唯一能做重资产工具链的方式"，批评者不接受 |
| Vue 3 迁移 | 发布时叙事是"平滑、渐进、可选" | 三年后他本人在 VueConf 承认"犯了 3 个错、吃尽苦头" | **发布时对外话术与事后承认的事实之间的差距**——外部（生态库作者、被困在 Vue 2 的用户）早就指出，他 2023 年才正式承认 |
| Composition API 沟通 | 自述"RFC 就是征求意见的过程" | 第三方记录：RFC 评论区涌入接近辱骂的围攻，说明社区认为"被突袭"，沟通前置不足 | 他把流程本身当沟通；社区期待的是发布前的预警与预期管理 |
| 文档事件 | 自述立场是"尊重翻译者劳动" | 中文社区部分观察者认为其公开点名是"爹味/处刑式"沟通 | 动机自述（保护贡献者）与外部感受（强硬、不留情面）的落差 |
| 成功归因 | 自述"运气 + 坚持"（low-key 人设） | Accel/媒体叙事是"Bold Vision""open source pioneer"，HN 高赞评论视其为精明的生态布局者（"designed that way"） | **谦逊自述 vs 外部眼中高度策略化的路径规划**——两种叙事可能都真实，但值得在 Skill 中同时保留 |

---

## 五、与同行的风格对比（外部观察者视角）

| 维度 | 尤雨溪 (Vue/Vite) | Dan Abramov (React) | Rich Harris (Svelte) |
|---|---|---|---|
| 公共表达风格 | 低姿态、数据/下载量说话、少哲学布道；中英文双语运营，亲自维护中文社区 | 长文哲学化写作（overreacted.io）、方法论布道者，敢说"我不确定" | 演讲型布道者，金句制造机（"Write less code"、"the web is the platform"），攻击性营销 Svelte 的激进性 |
| 对批评的应对 | 快速补救（48 小时补 Q&A、推翻 RFC 重做），但**前置预警不足**（最黑暗的一天、Vue 3 发布均是先撞墙后补课） | 用实测数据和长文正面回应（如 PageSpeed 之争），不回避分歧 | 把分歧做成内容（演讲、博客直接对线 React 的虚拟 DOM 范式） |
| 商业化路径 | 独立 Patreon → VC 创业 → 被大厂收购（2026 Cloudflare） | 始终在大公司内（Facebook→Meta→独立后仍非商业化主导） | 先在 NYT 做编辑兼职开发，后加入 Vercel 全职做 Svelte |
| 社区运营 | 重文档、重本地化（亲自盯中文文档质量）、重生态会议；对"官方"边界控制欲强 | 重开源治理流程（RFC、working group），个人淡出 React 日常较早 | 重氛围与叙事，Svelte Society 社区自组织色彩浓 |
| 外部标签 | "务实的渐进改良者 + 隐形的生态操盘手" | "React 的良心/解释者" | "革命派演说家" |

注：Dan/Rich 列为调研者基于上述来源的归纳（推测级），非单一来源直接结论。Evan 列均有来源支撑（见各节）。

---

## 六、媒体报道中的他（第三方描述摘录）

1. **The New Stack / InfoQ**（2024-01）：以"犯了 3 个错、吃尽苦头"为框架报道他在 VueConf Toronto 的复盘——主流媒体愿意刊登他认错的内容，标题略带"敲打"意味。来源：https://www.infoq.cn/article/gwjytkff6iubd9hrtokh ｜ 二手。
2. **This Dot「Just Ship It」**（2023-09）：人物特写，关键词：luck and persistence、API-driven development（先设计 API 再实现）、bottom-up 增长、Laravel 社区转折点、中文社交网络与高质量中文文档是其护城河。来源：https://www.thisdot.co/blog/... ｜ 二手。
3. **Accel 投资公告**（2024）：VC 视角的"远见者"叙事，注意其利益立场。来源：accel.com ｜ 一手（利益相关）。
4. **TechTimes**（2026-06）：Cloudflare 收购报道，强调 Vite 周下载 1.3 亿、以及"vendor neutrality pledge"承诺——媒体叙事焦点已从"独立开源英雄"转为"基础设施归属权"。来源：techtimes.com ｜ 二手。
5. **SegmentFault 思否周刊**（2021-09）：中文技术媒体对其点名镜像站事件的记录，措辞中性但事实本身在中文圈有争议性。来源：segmentfault.com ｜ 二手。
6. **掘金社区**（2021）："尤雨溪是个恶魔，Vite 三天 10 更"——中文社区半开玩笑的"又爱又恨"叙事，反映其发布节奏给生态带来的压力。来源：juejin.cn ｜ 二手。

---

## 七、来源清单

| # | 来源 | 类型 | 立场 | 可信度 |
|---|---|---|---|---|
| 1 | https://news.ycombinator.com/item?id=48398055 （HN：VoidZero 加入 Cloudflare，689 赞） | 社区 | 混合（大量批评+祝福） | 一手评论 |
| 2 | https://news.ycombinator.com/item?id=41707856 （HN：VoidZero 宣布） | 社区 | 质疑 VC/重复造轮子 | 一手评论 |
| 3 | https://www.trevorlasn.com/blog/is-void-zero-a-threat-to-open-source | 独立博客 | 批评（VC/open core/垄断） | 一手观点 |
| 4 | https://dev.to/danielelkington/vue-s-darkest-day-3fgh （最黑暗的一天） | 技术博客 | 记录批评（作者本人挺 RFC） | 一手 |
| 5 | https://news.ycombinator.com/item?id=20237568 （HN：Function-based API RFC，222 赞） | 社区 | 批评为主 | 一手评论 |
| 6 | https://news.ycombinator.com/item?id=38664192 （HN：Vue 2 EOL） | 社区 | 怀旧/批评 Vue 3 复杂化 | 一手评论 |
| 7 | https://www.infoq.cn/article/gwjytkff6iubd9hrtokh （InfoQ：发布 Vue3 让尤雨溪吃尽苦头） | 媒体 | 中性偏批评框架 | 二手（原载 thenewstack.io） |
| 8 | https://segmentfault.com/a/1190000040733496 （中文文档擅自部署事件） | 媒体 | 中性记录争议事件 | 二手转述一手言论 |
| 9 | https://www.thisdot.co/blog/creator-of-vue-js-and-vite-evan-yous-journey-from-google-engineer-to-open/ | 媒体特写 | 正面 | 二手 |
| 10 | https://www.accel.com/news/our-seed-investment-in-voidzero-evan-yous-bold-vision-for-javascript-tooling | VC 公告 | 正面（利益相关） | 一手（有立场） |
| 11 | https://twitter.com/dan_abramov/status/1529677207869825024 （Dan Abramov 谈 Evan/性能） | 推特 | 尊重+方法论分歧 | 一手（部分经搜索快照） |
| 12 | https://undefined.fm/radio/vue-vs-svelte-with-evan-you-and-rich-harris + https://twitter.com/youyuxi/status/1327408015721500678 （Rich Harris 对谈/互呛） | 播客/推特 | 良性竞争 | 一手 |
| 13 | https://www.techtimes.com/articles/317907/20260606/cloudflare-buys-voidzero-vites-130m-weekly-users-get-new-vendor-neutrality-pledge.htm | 媒体 | 中性 | 二手 |
| 14 | https://voidzero.dev/posts/voidzero-cloudflare （官方公告） | 官方 | 辩护方 | 一手（当事人） |
| 15 | https://juejin.cn/post/6924997323214815240 （"Vite 三天 10 更"） | 中文社区 | 调侃 | 二手 |
| 16 | https://vuefes.jp/2025/en/speaker （Dan/Evan/Svelte 同台 panel） | 会议 | 中性（地位佐证） | 一手 |

**负面/批评浓度自查**：16 个来源中，以批评/争议为主要内容的为 #1、#2、#3、#4、#5、#6、#7、#8、#15 共 9 个（约 56%），满足 ≥40% 要求。

**未能覆盖/待补**：知乎、微信公众号（按规则排除）；"Vue 在中国被大厂依赖"论未找到可直接引用的优质来源（仅存于泛社区论调）；Dan Abramov 2016 年基准测试之争的原始推文未直接抓取（X 不可达，经搜索快照转述）；State of JS 逐年满意度数据未直接抓到原始图表（仅第三方转述其"兴趣度下降"结论）。
