# 尤雨溪 · 长对话与即兴思考调研

> 调研时间：2026-07-30
> 标注规则：【一手】= 尤雨溪本人言论（播客 transcript / 本人文章 / 本人 GitHub 评论）；【二手】= 媒体/他人转述；【推断】= 调研员归纳。
> 英文原文保留并附中文翻译。发现矛盾时保留矛盾（见「六、矛盾与张力」）。

---

## 一、重要访谈清单（时间 / 节目 / 主题 / URL）

| 时间 | 节目 | 主题 | URL | 可信度 |
|---|---|---|---|---|
| 2017 年初 | Request for Commits #12（Changelog 旗下，Nadia Eghbal & Mikeal Rogers 主持） | 全职开源、Patreon 模式、社区 vs 公司背书的开源 | https://github.com/thechangelog/transcripts/blob/master/rfc/request-for-commits-12.md （节目页 https://changelog.com/rfc/12） | 一手全文 transcript |
| 2017 | Modern Web Podcast（Evan You + Sarah Drasner） | Vue 起源完整口述史：Google Creative Lab、Laravel 社区引爆 | https://shan.io/sighting/modern-web-podcast-transcript-vue-js-evan-yu-sarah-drasner/ | 一手全文 transcript |
| 2020-02 | 《Vue.js: The Documentary》（Honeypot/CultRepo 纪录片） | Vue 诞生史、离开 Meteor、全职开源的心路 | https://www.youtube.com/watch?v=OrxmtDw4pVI （B 站搬运：https://www.bilibili.com/video/BV1iE411H71U/） | 一手影像 |
| 2020-05 | Increment 杂志撰文《The process: Making Vue 3》（本人署名文章） | Vue 3 重构决策全复盘：为什么重写、Flow→TS、RFC 流程、Class API 放弃、Composition API 风波 | https://increment.com/frontend/making-vue-3/ | 一手（本人文章，非即兴但极系统） |
| 2021-12 | JS Party #212（Amal Hussein & Nick Nisi） | Vite 起源、ESM、esbuild、从 Vue CLI 学到的教训 | https://github.com/thechangelog/transcripts/blob/master/jsparty/js-party-212.md （节目页 https://changelog.com/jsparty/212） | 一手全文 transcript |
| 2023-12 | 中文播客「Web Worker」No.41（小宇宙） | Vue3 复盘、Vapor Mode、Rust 化、大模型、昵称「祖师爷」、发际线等轻松话题 | https://www.xiaoyuzhoufm.com/episode/656de7e18502c0b989efdcd0 | 一手（有 shownotes 时间轴；音频未逐字核对） |
| 2024-10 | The Changelog #661（Jerod Santo，ViteConf 现场） | Vite 从 2019 原型到推翻重写、VoidZero 愿景、「Cargo-like」工具链 | https://github.com/thechangelog/transcripts/blob/master/podcast/the-changelog-661.md （节目页 https://changelog.com/podcast/661） | 一手全文 transcript |
| 2024-10 | DejaVue #31《All about VoidZero》（Alexander Lichter） | VoidZero 商业模式、Rome 失败教训、vs Deno/Bun、授权承诺 | https://share.transistor.fm/s/bd4e7344 | 一手全文 transcript |
| 2024-11 | PodRocket《void(0) with Evan You》 | VoidZero 动机、JS 工具链低效、统一工具栈 | https://podrocket.logrocket.com/void0-evan-you | 一手（页面含 shownotes，全文 transcript 未取得） |
| 2024-11 | devtools.fm《Evan You - Vue, Vite, VoidZero and the future》 | VoidZero、Rust 工具链未来 | https://podcasts.apple.com/ma/podcast/id1566647758?i=1000676418761 | 一手（音频） |
| 2024-01 | Vue.js Nation 2024 Live Q&A | 观众现场提问：Vue 2 EOL、框架未来 | https://www.youtube.com/watch?v=sCaOMYO1hWE | 一手（Q&A 视频） |
| 2025-09-22 | Syntax.fm #939《Creator of Vite: Evan You》 | Rolldown、为什么选 Rust 不选 Go、为什么还需要 bundler、RSC 批评、AI 时代的框架 | https://syntax.fm/show/939/creator-of-vite-evan-you/transcript | 一手全文 transcript（机器转写，有少量错字，如 VoidZero 被转写成 "Voice Deno"） |
| 2019-06 | GitHub vuejs/rfcs PR#17 本人评论《Update: the Class API proposal is being dropped》 | 公开撤回 Class API RFC | https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121 | 一手（本人文字） |

---

## 二、即兴回答模式：被追问/被挑战时怎么答

### 模式 1：先给约束条件，再给答案（「It depends」的工程师版本）【推断，有一手证据支撑】
他几乎从不直接给「选 A 还是选 B」的答案，而是先把问题的**约束维度**摊开，再给出在各约束下的结论。

- **例：Syntax #939 被问「为什么用 Rust 不用 Go？」（TypeScript 团队刚用 Go 移植过编译器，这是带挑战性的对比问题）**
  > "Different projects have different constraints. It's not a purely a technical decision. For us, it's mostly because we had a group of people who are already proficient with Rust... Second, the Rust ecosystem is already pretty mature for tooling for JS... And a final important consideration is, we actually do still want our tools to be able to run in the browser, and the WebAssembly story of Rust is much better than Go's."
  > （不同项目有不同约束，这不是一个纯技术决策。第一，我们团队的人本来就熟 Rust；第二，Rust 的 JS 工具链生态（SWC、Oxc）更成熟；第三，我们的工具要在浏览器里跑，Rust 的 WebAssembly 支持比 Go 好得多。）
  > ——三个理由排序：人 → 生态 → 技术约束。先声明「不是纯技术决策」，挡住对方预设的「语言优劣」框架。【一手】

- **例：Syntax #939 被问「我们是不是根本不需要 bundler 了？」**
  他不直接回答，先把用户分层：电商/营销站（加载速度至上）vs 内部 SPA（用户容忍 3 秒加载、标签页开一天）；几周换项目的外包开发者 vs 几年守着一个大应用的工程师。然后才给结论：
  > "If you're building quick, small apps... by all means, go with native ESM. But anything that loads more than a thousand modules over native ESM, it's gonna be slow."
  > （小应用尽管用原生 ESM；超过一千个模块就必然慢，网络开销是绕不过去的。）【一手】

### 模式 2：把「站队题」翻译成「指标题」【一手】
被问「为什么不选 Facebook/Google 背书的 React/Angular？」这种敌意站队问题时（RFC #12），他的应对是把抽象的「背书」拆成可验证的工程指标：
> "If you are worried about how well maintained a project is, you can look at the track record... commit history, issues, how fast they're handled, how many pull requests, how fast they get merged... I think it's usually more reliable if you look at these numbers directly, rather than making assumptions just because some project is backed by a big company."
> （担心项目维护得好不好，就直接看 GitHub 上的 commit 记录、issue 处理速度、PR 合并速度，这些数字比「有大公司背书」的假设可靠。）
但同时他诚实补一句："I guess being backed by a huge company is still a pretty big positive factor in terms of adoption" —— 不假装这个劣势不存在。【一手】

### 模式 3：坦诚「我没有好答案」，然后给过程而非结论【一手】
RFC #12 里多次出现：
> "I didn't really have a good answer at that time. In fact I still don't, because the Patreon campaign was more like just an experiment or an explorative move on my part."
> （我当时没有好答案，现在其实也没有——Patreon 对我来说更像一次实验、一次探索性的尝试。）
被问「为什么大家不选大公司背书的框架……你自己怎么应对」时："I've been asked that question so many times, and honestly, I still don't have a good answer for it."【一手】

### 模式 4：自我打断、主动限定自己的结论（"I'm not arriving at any conclusions here"）【一手】
RFC #12 谈到大公司砍开源项目时，他说到一半自己刹车：
> "I don't know... I'm not arriving at any conclusions here, I'm just trying to..."
这是他长对话里的标志性口头禅：推理展开后主动撤回定论，只保留观察。

### 模式 5：承认动机里的「不体面」成分【一手】
Changelog #661 被问为什么在 Vue 3 冲刺期跑去做 Vite：
> "I basically took this huge detour. People were waiting for Vue 3, but I ended up building Vite, as kind of a -- maybe as a way of procrastination... I think it turned out to be a net positive. You wait a bit longer for Vue 3, but you end up also having Vite."
> （我绕了一大圈。大家在等 Vue 3，我却去做了 Vite——某种程度上可能算是一种拖延吧……但结果是净赚的：你多等了一会儿 Vue 3，但多得到了一个 Vite。）

---

## 三、惯用类比与解释模式

1. **「Cargo 类比」——把统一工具链比作 Rust 的 Cargo**（2024 后高频）【一手，Changelog #661 / DejaVue #31】
   > "You can have a Cargo-like experience. If you've worked with Rust... the toolchain you use is Cargo, and it covers most of the things you need out of the box. For JavaScript, we never had that kind of experience."
   > （做 JavaScript 的人第一次要决定用哪个框架、哪个构建工具、哪个 linter、哪个测试框架……我们想让 JS 也有 Rust Cargo 那种开箱即用的体验。）

2. **「抽取精华」类比——解释 Vue 的起源**【一手，Modern Web 2017】
   把 Vue 说成「从 Angular 里抽出有价值的部分、装进更小的包」：
   > "Why not extract these valuable parts, but expose it in a package that's more minimal... It was basically a small, a crappy version of Angular."
   > （为什么不把 Angular 里有价值的部分抽出来、做成一个更轻、能随手丢进任何页面用的包？它一开始就是一个又小又糙的 Angular。）

3. **「心流/反馈循环」——解释 Vite 为什么必须快**【一手，JS Party #212】
   他不讲性能数字，讲注意力：
   > "I have to wait five seconds, and... during that five seconds, maybe I see a Twitter message or something, and then I just get distracted. The longer the feedback loop is, the more chances that you get distracted or you just lose your flow state."
   > （等 5 秒，你可能就去看一条 Twitter 消息，然后分心了。反馈循环越长，丢失心流的概率越大。）

4. **「光谱/平衡」——解释框架设计哲学**【一手，Increment《Making Vue 3》"Seeking balance" 一节】
   把用户画像的多样性映射为设计上的分层：
   > "The diversity of developer profiles corresponds to the diversity of use cases... Vue's design has been continuously shaped and informed by these needs as we seek to strike a balance between various trade-offs."
   > （用户画像的多样性对应着用例的多样性；Vue 的设计就是在各种 trade-off 之间不断寻找平衡。）
   同一思想在 Modern Web 2017 里的口语版：
   > "It's a very, very delicate balance in determining the scope of the framework. I'm constantly fighting a battle of keeping it simple versus pulling more things into the framework."
   > （划定框架边界是一场非常微妙的平衡战：保持简单 vs 把更多东西收进框架，我在这场仗里打个不停。）

5. **「Lodash 600 个请求」——用具体数字讲故事**【一手，JS Party #212】
   解释为什么要依赖预打包时不用抽象术语，用「import 一次 lodash-es，浏览器同时发 600 个请求，直接疯掉」这种具体画面。

6. **「护城河」分析框架——评价别的项目时**【一手，DejaVue #31 评 Rome/Biome】
   > "A formatter is something with the lowest moat... I can switch from Prettier to Biome today... If there is a better formatter coming up one day, I would have no problem switching."
   > （formatter 是护城河最低的工具，我今天就能从 Prettier 换到 Biome。所以 formatter 不是留住用户的东西。）

---

## 四、立场转变记录（公开承认「我之前想错了」的时刻）

1. **撤回 Class API RFC（2019-06）**【一手】
   在 vuejs/rfcs PR#17 亲自发布《Update: the Class API proposal is being dropped》：
   > "Shipping both composition functions and Class API essentially results in 3 ways of doing the same thing - this is something we want to avoid at all costs."
   > （同时发 Class API 和组合式函数等于给一个东西三种写法——这是我们不惜一切代价要避免的。）
   理由是给得极其工程化的：decorators 还是 stage-2 提案、TS 实现与 TC39 提案不同步、props 需要冗余的双重声明。即：他不是被喷回去的，是自己用约束清单证伪了自己。
   来源：https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121

2. **Composition API 初稿沟通失误（2019-2020）**【一手，Increment《Making Vue 3》】
   > "In the first draft of the proposal, we got a bit ahead of ourselves and hinted that we might replace the existing Options API... This resulted in massive pushback from community members, which taught us a valuable lesson about communicating longer-term plans and intentions clearly."
   > （初稿里我们有点操之过急，暗示未来可能用 Composition API 取代 Options API，招致社区大规模反弹，给了我们一堂宝贵的沟通课。）
   ——罕见的、白纸黑字的「我们错了」。

3. **Flow → TypeScript（2018-2019）**【一手，Increment《Making Vue 3》】
   Vue 2 源码用 Flow；Vue 3 全面换 TypeScript：
   > "Flow helped to a certain extent, but we didn't benefit from it as much as we'd hoped; in particular, the constant breaking changes made upgrading a pain."
   > （Flow 有点用，但收益不如预期，尤其是它没完没了的 breaking changes 让升级很痛苦。）
   并承认趋势判断："We also noticed that users were increasingly using Vue and TypeScript together." —— 顺从社区事实而非坚持个人偏好。

4. **Vite 1.0 RC25 推翻重来（2020）**【一手，Changelog #661】
   已经发到 1.0 RC25，意识到自定义文件格式的处理模型不对：
   > "I was like 'We've got to just completely rethink this.' So I started a whole rewrite. That eventually became v2."
   > （我想「这必须彻底重新想过」，于是推倒重写，那就是后来的 Vite 2。）
   ——在发布候选第 25 版时仍然敢放弃，且公开讲出来。

5. **对 Vue 增长速度的预测错误（2016→2017 自嘲）**【一手，Modern Web 2017】
   > "There was one guy that I know, he wrote a post saying, I predict that Vue will be on the same level with Angular and React by the end of 2016. And I replied, no, I don't think so. I don't think that's possible. Yeah, I was—"
   > （2016 年有人发帖预言 Vue 年底会和 Angular/React 平起平坐，我回帖说「不可能」。结果……）
   ——自嘲式承认低估了 Vue，自己打断自己笑场。

---

## 五、回避模式（他绕着走或拒绝展开的问题类型）

1. **不点名批评大厂开源项目被砍**。RFC #12 里主持人诱导他谈「公司开源项目说砍就砍」，他答：
   > "Yeah, I usually try to avoid mentioning that, but it's true..."
   > （是的，我通常尽量不提这个，但这确实是事实……）
   【一手】——注意：这条与 2025 年 Syntax 上直接锐评 RSC/Next.js 形成张力，见「六」。

2. **不对未发布的竞品方向下判断**。Syntax #939 被问「Remix 3 抛弃 React 自建模板语言，你怎么看？」，他只回：
   > "We'll see."
   （等着看吧。）【一手】

3. **不回答「谁会赢」的框架预测题**。Modern Web 2017 里他自己复述：面对「2016 年哪个框架会赢」的帖子，他的回复是拒绝预测本身（"no, I don't think so"）。被问框架胜负时，他会把话题引向「不同约束下不同最优解」。【一手】

4. **「David vs Goliath」叙事的软拒绝**。RFC #12 主持人想包装「个人开发者对抗 Facebook/Google」的故事，他不接这个剧本，而是把它转成维护度指标的讨论（见模式 2）。【推断，基于一手对话走向】

5. **钱的分配问题坦率承认「未解决」而非给漂亮话**。Patreon 收入要不要分给核心贡献者？他说这会造成「非常微妙的社交难题」——贡献者自己不愿收钱，因为无法量化每个人的贡献，"This is actually a question we are still thinking about how to best solve."（我们到现在还在想怎么解决。）【一手，RFC #12】

---

## 六、矛盾与张力（保留矛盾，不做调和）

1. **「避免批评大厂项目」vs「公开锐评 RSC/Next.js」**
   - 2016（RFC #12）："I usually try to avoid mentioning that" —— 避免点名批评公司主导的开源。
   - 2025（Syntax #939）：直接说 RSC 的 `use server`/`use client` 指令和混合 RSC 图 "just adds a ton of mental complexity to any user trying to reason about your application"（给任何想搞清自己应用的用户增加了巨量心智复杂度），并指出 RSC 与 Next.js 耦合过深。
   - 【推断】十年间他从「回避评价友商」转向「有底气地公开技术批评」——与 Vue/Vite 生态地位的变化同步；也可能是因为批评对象从「开源项目」收窄为「设计决策」。

2. **「开源不该碰钱」vs 自己创立融资 460 万美元的公司**
   - 2016（RFC #12）：他说 Patreon 更直接绑定「创作者个人」而非项目，"Patreon is more directly connected to the creator, the person, rather than the project"，并以个人身份收钱来规避「项目被单一资助方绑架」的问题。
   - 2024（DejaVue #31）：他创立 VoidZero 并拿风投，但必须公开承诺灭火：
     > "One promise we can make is we'll never try to make money by switching licenses and force you to pay for something you're using for free today. That's just not going to happen."
     > （我们可以承诺一件事：永远不会靠换开源协议来逼你为今天免费用的东西付费。）
   - 张力：他深知「拿公司的钱」会引发信任危机，所以用明确的「不做什么」承诺来对冲——这正是他 2016 年分析过的大厂开源信任问题的镜像。

3. **「我不想让 Vue 变大变重」vs Vue 不断扩张的功能面**
   - 2017（Modern Web）："I'm constantly fighting a battle of keeping it simple versus pulling more things into the framework."
   - 现实：Vue 从「可以直接 drop into 页面的小库」长成带 SFC 编译器、SSR、Vapor Mode 的完整生态。他本人把这条张力公开讲成持续性的挣扎，而不是已经解决的问题。【一手 + 推断】

4. **「纯技术决策不存在」vs 他的决策表述高度技术化**
   - 他反复强调「这不是纯技术决策」（Rust vs Go 先讲团队的人），但他给出的论证又全部落在可验证的技术事实上（WebAssembly 支持、生态成熟度）。【推断】他的真实模式是：先承认决策里有非技术成分以示诚实，再用技术约束把结论锁死。

5. **「全职独立开发者」的自我叙事 vs 「公司创始人」的新身份**
   - Syntax #939 自我介绍："I had been an independent open source developer for over a decade... Two years ago, I founded a company."——他刻意把「独立开发者十年」放在「创始人」之前讲，顺序本身是身份声明。【一手 + 推断】

---

## 七、来源清单（按可信度分级）

### 一手：本人言论全文/原文
1. Request for Commits #12 transcript（2017）— https://github.com/thechangelog/transcripts/blob/master/rfc/request-for-commits-12.md
2. JS Party #212 transcript（2021-12）— https://github.com/thechangelog/transcripts/blob/master/jsparty/js-party-212.md
3. The Changelog #661 transcript（2024-10）— https://github.com/thechangelog/transcripts/blob/master/podcast/the-changelog-661.md
4. Syntax.fm #939 transcript（2025-09）— https://syntax.fm/show/939/creator-of-vite-evan-you/transcript
5. DejaVue #31 transcript（2024-10）— https://share.transistor.fm/s/bd4e7344
6. Modern Web Podcast transcript（2017，Evan You + Sarah Drasner）— https://shan.io/sighting/modern-web-podcast-transcript-vue-js-evan-yu-sarah-drasner/
7. Evan You 本人撰文《The process: Making Vue 3》，Increment（2020-05）— https://increment.com/frontend/making-vue-3/
8. vuejs/rfcs PR#17 本人评论：Class API 撤回声明（2019-06）— https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121
9. 《Vue.js: The Documentary》纪录片（2020-02）— https://www.youtube.com/watch?v=OrxmtDw4pVI
10. 小宇宙「Web Worker」No.41 中文访谈 shownotes（2023-12）— https://www.xiaoyuzhoufm.com/episode/656de7e18502c0b989efdcd0
11. PodRocket《void(0) with Evan You》（2024-11）— https://podrocket.logrocket.com/void0-evan-you
12. Vue.js Nation 2024 Live Q&A 视频 — https://www.youtube.com/watch?v=sCaOMYO1hWE
13. devtools.fm 访谈（2024-11）— https://podcasts.apple.com/ma/podcast/id1566647758?i=1000676418761
14. 尤雨溪 B 站访谈切片《尤雨溪访谈202507：Vue.js 最新动态》（2025-07，二手搬运的英文访谈）— https://www.bilibili.com/video/BV1yh8PzkEu7/

### 二手：他人转述/讨论（仅作背景）
15. JS Party #342（2024-10，Changelog 主播们讨论 VoidZero 官宣）— https://github.com/thechangelog/transcripts/blob/master/jsparty/js-party-342.md
16. JS Party #135（2020，社区讨论 Vue 3 RFC 与 Vite 初现）— https://github.com/thechangelog/transcripts/blob/master/jsparty/js-party-135.md
17. Evrone 文字访谈（2020-09）— https://evrone.com/blog/evan-you-interview

### 未采用
- 知乎、微信公众号、百度百科来源按规则排除；CSDN 转载的「尤雨溪瞒着爸爸辞职」类细节无法找到一手出处，仅列为待核实轶闻。
