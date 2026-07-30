# 尤雨溪 · 著作与系统性长文调研

> 调研日期：2026-07-30。标注规范：【一手】= 他本人撰写/口述；【二手】= 他人转述或团队署名但经他审定；【推测】= 调研者推断。
> 环境限制说明：本次调研机器位于中国大陆，`blog.evanyou.me` 被运营商级"国家反诈中心"劫持页拦截、Medium / web.archive.org / raw.githubusercontent.com 均超时不可达。凡涉及其个人博客旧文的内容均以可访问的镜像、官方文档或采访转录替代，并明确标注。

---

## 一、核心论点（出现 ≥3 次的"真信念"）

### 1. 「渐进式框架」(The Progressive Framework) / 渐进式采用 (incremental adoption)
**出现次数：≥4 处【一手】**

- "Over time, it evolved into what we call a 'Progressive Framework': a framework that can be learned and adopted incrementally, while providing continued support as the user tackles more and more demanding scenarios."
  （它逐渐演变成我们所说的"渐进式框架"：一个可以被渐进式学习和采用的框架，同时在用户应对越来越苛刻的场景时提供持续支持。）
  —— Vue 3.0 "One Piece" 发布文，2020-09-18，https://blog.vuejs.org/posts/vue-3-one-piece 【一手】
- "Vue's slogan, 'the progressive framework,' encapsulates the layered API design that results from this process."
  （Vue 的口号"渐进式框架"浓缩了由此过程产生的分层 API 设计。）
  —— Increment 杂志《The process: Making Vue 3》，2020-05，https://increment.com/frontend/making-vue-3/ 【一手】
- 同一思想在 Vue 诞生之初的形态："what if I could just extract the part that I really liked about Angular and build something really lightweight without all the extra concepts involved?"（如果我只提取 Angular 里我真正喜欢的部分，做一个没有多余概念的轻量东西会怎样？）
  —— Between the Wires 采访（原 freeCodeCamp），镜像 https://www.bomberbot.com/open-source/between-the-wires-an-interview-with-vue-js-creator-evan-you/ 【一手（采访口述）】
- 落地形态：2014 年 Vue 的竞争对手"不是 React 或 Angular，而是原生 JS 和 jQuery"——服务"在服务端渲染页面上撒一点交互"的用户。CoRecursive 播客转录，2023-12，https://corecursive.com/vue-with-evan-you/ 【一手（口述）】

### 2. 新 API 必须是"增量的、附加的"（additive），绝不制造"做同一件事的三种方式"
**出现次数：≥4 处【一手】**

- "Shipping both composition functions and Class API essentially results in 3 ways of doing the same thing - **this is something we want to avoid at all costs**."
  （同时发布组合函数和 Class API 实质上是给用户三种做同一件事的方式——这是我们不惜一切代价要避免的。）
  —— 放弃 Class API 的长篇论述，vuejs/rfcs#17 评论，2019-06，https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121 【一手】
- "The Composition API is purely additive and does not affect / deprecate any existing 2.x APIs."
  —— Composition API RFC "Adoption strategy"，https://github.com/vuejs/rfcs/blob/main/active-rfcs/0013-composition-api.md 【一手】
- 初版 Function-based API RFC 暗示未来可能替换 Options API，"resulted in massive pushback from community members, which taught us a valuable lesson about communicating longer-term plans and intentions clearly... we completely reworked the proposal, making it clear that the Composition API would be additive and complementary to the Options API."
  —— Increment《Making Vue 3》【一手】
- 结果形态即 Vue 3 双 API 并存："So finding a middle ground, Vue 3 shipped with two APIs."（CoRecursive 转录章节标题 "Two APIs, One Community"）【一手（口述）+ 二手（主持人叙述）】

### 3. 框架设计的本质是权衡（trade-offs），追求"平衡"而非完美
**出现次数：≥4 处【一手】**

- Increment 文章专门设节 **"Seeking balance"**："Vue's design has been continuously shaped and informed by these needs as we seek to strike a balance between various trade-offs."（Vue 的设计一直在这些需求的塑造下，在各种权衡之间寻求平衡。）【一手】
- Composition API RFC 回应"灵活性导致屎山"的质疑："while the Composition API raises the upper bound of code quality, it also lowers the lower bound... The gain in the upper bound far outweighs the loss in the lower bound."（组合式 API 抬高了代码质量的上限，但也拉低了下限……上限的收益远大于下限的损失。）【一手】
- CoRecursive 口述："the best you can do is to make the most amount of people happy. But inevitably you're gonna make someone unhappy."（你能做的最好就是让最多的人满意，但不可避免地总会让一些人不满意。）【一手（口述）】
- Why Vite 文档："Unbundled ESM was the right tradeoff when Vite was created"（非打包 ESM 在 Vite 诞生时是**正确的权衡**）——注意措辞是"当时正确"，而非"永远正确"。https://vite.dev/guide/why.html 【二手（团队署名文档，体现其思想）】
- 性能即权衡的一部分："This gives bundle size disproportionate weight when we consider the trade-offs of a new feature addition."（Increment《Making Vue 3》）【一手】

### 4. 务实的工程观：不押注不稳定的规范，不为兼容性背技术债
**出现次数：3 处【一手】**

- 放弃 Class API 的核心理由之一：装饰器是 "a very unstable stage 2 proposal with a lot of uncertainty... This makes it a rather risky foundation to build upon."（依赖 TC39 stage-2 提案是危险的根基。）—— Composition API RFC + 放弃 Class API 长评，两处【一手】
- 放弃 Vue 3 IE11 支持：Proxy 无法 polyfill，支持 IE11 意味着"两套响应式实现"带来行为不一致、长期维护负担、库作者复杂度外溢；且"Ironically, by supporting IE11 in Vue 3 we are giving it more reasons to stick around. Given our user base, dropping IE11 support will likely help make it obsolete a bit faster."
  —— RFC 0038，2021-04，https://github.com/vuejs/rfcs/blob/main/active-rfcs/0038-vue3-ie11-support.md 【一手】
- "we are unlikely to introduce internal workarounds (with extra maintenance burden) just to accommodate a specific style of DI usage."（不会为了迁就某种 DI 风格而引入内部变通和额外维护负担。）—— rfcs#17 评论 https://github.com/vuejs/rfcs/pull/17#issuecomment-468686213 【一手】

### 5. 社区/生态是设计流程的一部分，而非事后考虑
**出现次数：≥4 处**

- "The RFC process has proven immensely helpful, serving as a thought framework that forces us to fully consider all aspects of a potential change."（RFC 流程是一个思维框架，强迫我们全面考虑变更的每个方面。）—— Increment【一手】
- "Ecosystem health is not an afterthought. It is part of the release process."（生态健康不是事后诸葛亮，它是发布流程的一部分。）—— Why Vite（vite-ecosystem-ci 对每次变更跑主流生态项目）【二手（团队文档）】
- Vue 3 发布文致谢："Vue is an independent project created for the community and sustained by the community."【一手】
- VoidZero 宣言中统一工具链的护城河论证："The biggest challenge of a unified toolchain is the zero-to-one problem... VoidZero does not have this problem, because Vite is already the fastest growing toolchain in the JavaScript ecosystem."—— https://voidzero.dev/posts/announcing-voidzero-inc 【一手】

### 6. 「分层/可组合」的架构观：内核解耦，用户按需取用
**出现次数：3 处**

- Vue 3 内部重写为解耦模块："allows end users to shave off up to half of the runtime size via tree-shaking"，并提出 "baseline size"（基线体积）概念。—— One Piece 发布文 + Increment（"only pay for what you use"）【一手】
- VoidZero 工具链四原则：**Unified / High Performance / Composable / Runtime Agnostic**，其中 Composable = "each component of the toolchain is independently consumable, offering building blocks for advanced customization."【一手】
- Vite 2.0 重构为 "Framework Agnostic Core"，框架支持全部下沉到插件。—— https://vite.dev/blog/announcing-vite2 【二手（Vite Team 署名，方向由他定）】

---

## 二、自创术语与概念

| 术语 | 出处 | 说明 |
|---|---|---|
| **The Progressive Framework（渐进式框架）** | One Piece 发布文、Increment | Vue 的官方自我定位，浓缩"分层 API + 渐进采用"哲学 |
| **Composition API（组合式 API）** | RFC 0013（2019） | 原名 Function-based Component API，遭反弹后改名并重构定位；"composition"一词刻意强调"按逻辑关注点组合" |
| **composition functions（组合函数）** | 放弃 Class API 长评（2019） | Composition API 的早期内部名，今演变为社区惯称 "composables" |
| **ref（响应式引用）** | RFC 0013 | "an object that we call a 'ref', as it serves as a reactive reference to the internal value"——为 JS 原始值传引用/响应性而造的概念 |
| **compiler-informed Virtual DOM（编译器知情的虚拟 DOM）** | One Piece 发布文 | Vue 3 渲染策略：编译器输出带优化提示的代码，运行时走快速路径，"用户兼得两者：模板的编译期优化 + 手写 render 函数的直接控制" |
| **baseline size（基线体积）** | Increment《Making Vue 3》 | 框架中不可被 tree-shake 的必备部分；Vue 3 约 10KB gz，不足 Vue 2 一半 |
| **organize code by logical concerns vs. by option types（按逻辑关注点 vs 按选项类型组织代码）** | RFC 0013 | Composition API 的核心理由，已成 Vue 社区标准话术 |
| **Vite** | 2020 | 法语"快"，/vit/ |
| **Rolldown / Oxc / VoidZero** | VoidZero 宣言（2024） | "unified toolchain"（统一工具链）为其提出的生态级愿景词 |
| **unbundled development（非打包开发）** | Why Vite | 明确归功 Snowpack 首创，非他原创，但他将其主流化 |

---

## 三、设计哲学主题归纳

1. **分层光谱设计（layered spectrum）**：用户从"CDN script 标签 + HTML 模板"到"CLI + 渲染函数 + Composition API"沿同一光谱滑动，框架在每个层级都提供支持。这是他"渐进式"一词的具体工程含义（Increment "Seeking balance" 节）。
2. **显式优于隐式（有节制地）**：坚持 `setup()` 显式 return，"an explicit return statement is beneficial for maintainability... serves as the starting point when tracing where a template property is defined"（RFC 0013）。但注意此立场后来被 `<script setup>` 反转（见"矛盾"节）。
3. **诚实的 Drawbacks 章节**：他的 RFC 模板强制包含动机、设计细节、**trade-offs**、采用策略（Increment）。Composition API RFC 的 Drawbacks 章节逐条承认 ref 心智负担、`.value` 啰嗦、下限风险。
4. **"时机正确的权衡"而非永恒真理**：IE11 从"One Piece 承诺 Q4 2020 支持"到 2021 年 RFC 宣布放弃；Vite 从 unbundled 到探索 full bundle mode。决策随生态坐标变化而重估。
5. **生态借力与署名文化**：Why Vite 明确列出 Snowpack（pre-bundling 灵感）、WMR（通用插件 API）、@web/dev-server（Vite 1 服务器架构）；Composition API 明确"inspired by React Hooks, but rooted in Vue's own reactivity system"。不掩饰借鉴，但强调根植于自身系统。
6. **独立与可持续**：Vue 走 Patreon + 赞助的独立路线（"created for the community and sustained by the community"）；VoidZero 则明确承认统一工具链"wasn't possible under the independent sustainability model of my past projects"而接受 VC 融资——两条路径他都公开论证过理由。

---

## 四、智识谱系线索

**他说过的 / 有来源的：**
- **Angular（Google）**：直接灵感来源，但采取"提取喜欢部分"的减法策略（Between the Wires 采访）。【一手口述】
- **React / React Hooks（Meta）**：Composition API 公开承认受其启发（RFC 0013 附录有 "Comparison with React Hooks" 专节）。【一手】
- **Snowpack、WMR（Preact 团队）、@web/dev-server**：Vite 的直接先驱，Why Vite 中逐一署名致谢。【二手（团队文档）】
- **Meteor**：曾任职，评价其"really cool project... 但设计决策让它把自己锁进盒子里（只能用 MongoDB、自带 Node 发行版、自有包管理）"——从中学到**不要 lock-in** 的反面教训（CoRecursive 转录）。【一手口述】
- **Laravel / Taylor Otwell 与 Jeffrey Way（Laracasts）**：Vue 早期增长的关键外部催化剂，"Laravel Loves Vue"（CoRecursive）。【一手口述】
- **设计教育背景**：Parsons MFA（Design & Technology），自学 JS 的动机来自早期 Chrome Experiments 创意编程；入行为 Google Creative Lab 做快速原型。其"框架即设计品、权衡即设计决策"的语言体系与此谱系一致。【一手口述 + 推测（最后一层）】
- **Svelte**：RFC 0013 附录有 "Comparison with Svelte" 专节，承认编译期语法糖可行但"不作为 Vue 默认"（后被 script setup 部分吸收）。【一手】

**书单/读物：未能找到可靠的一手书单。** 未检索到他本人公开推荐的书籍清单（个人博客被拦截、Medium 不可达，播客与采访中未提及具体书目）。此条目留待后续补充，不做推测性填充。

---

## 五、矛盾与张力（保留，不调和）

1. **"不惜一切代价避免三种方式"（2019）vs Vue 3 最终同时发布 Options + Composition 两套 API（2020）**。他自己在 CoRecursive 中承认这是"Two APIs, One Community"的折中，且"inevitably you're gonna make someone unhappy"。原则在"避免社区分裂"这一更高优先级面前让位。
2. **显式 return 立场反转**：RFC 0013（2019）明确反对自动暴露 `setup()` 变量，称"go against the intuition of standard JavaScript"；`<script setup>` RFC 0040（2021）却恰恰以"顶层绑定自动暴露给模板"为核心卖点，理由是"we can offer customized linter rules... aim for the most succinct syntax possible"。
3. **反对编译期语法糖（2019，评 Svelte）vs 全面拥抱编译器魔法**：`<script setup>`、`defineProps` 宏、SFC `<style vars>`、"compiler-informed Virtual DOM"——Vue 3 的竞争力越来越依赖编译期。早期的"plain JavaScript 直觉"论述与后期的编译器重度依赖存在路线张力。
4. **IE11 承诺反转**：One Piece 发布文（2020-09）把 IE11 build 列为 Q4 2020 目标；RFC 0038（2021-04）宣布彻底放弃，理由是"支持它反而延长它的寿命"。
5. **独立开发信仰 vs VC 融资**：多年以 Patreon 独立模式为旗帜（"Obviously, a lot lower than what I would make at a big company, but the utility of being able to work on something I want... is huge"——CoRecursive），2024 年成立接受 Accel 460 万美元种子轮的 VoidZero。他自己给出的解释（统一工具链需要全职团队、独立模式不可行）保留了这一转向的逻辑，但模式本身已经改变。
6. **"unbundled 是正确的权衡"（2020-21）vs "Full bundle mode" 探索（Why Vite 现行版）**：Rolldown 成熟后，dev 阶段重新打包被重新摆上桌。文本用"was the right tradeoff **when Vite was created**"为这一转向预留了空间。

---

## 六、来源清单

| # | 来源 | URL | 可信度 |
|---|---|---|---|
| 1 | Announcing Vue 3.0 "One Piece"（Vue 官方博客，署名 Evan You，2020-09-18） | https://blog.vuejs.org/posts/vue-3-one-piece | 一手 |
| 2 | The process: Making Vue 3（Increment Issue 13，署名 Evan You，2020-05） | https://increment.com/frontend/making-vue-3/ | 一手 |
| 3 | RFC 0013: Composition API（vuejs/rfcs，2019-07 起） | https://github.com/vuejs/rfcs/blob/main/active-rfcs/0013-composition-api.md | 一手 |
| 4 | 放弃 Class API 长篇论述（rfcs#17 评论，2019-06-24，6600+ 字符） | https://github.com/vuejs/rfcs/pull/17#issuecomment-494242121 | 一手 |
| 5 | rfcs#17 评论区他 20+ 条设计答辩（含 DI、装饰器、私有字段等） | https://github.com/vuejs/rfcs/pull/17 | 一手 |
| 6 | RFC 0040: `<script setup>` | https://github.com/vuejs/rfcs/blob/main/active-rfcs/0040-script-setup.md | 一手 |
| 7 | RFC 0038: Vue 3 IE11 Support（放弃 IE11 的完整成本论证，2021-04） | https://github.com/vuejs/rfcs/blob/main/active-rfcs/0038-vue3-ie11-support.md | 一手 |
| 8 | Announcing Vite 2.0（Vite 官方博客，2021-02-16，Vite Team 署名） | https://vite.dev/blog/announcing-vite2 | 二手（方向由他主导） |
| 9 | Why Vite（Vite 官方文档 Philosophy 章节，持续更新版） | https://vite.dev/guide/why.html | 二手（团队文档） |
| 10 | Announcing VoidZero（VoidZero 官方博客，署名 Evan You，2024-10-01） | https://voidzero.dev/posts/announcing-voidzero-inc | 一手 |
| 11 | CoRecursive #095 "Don't Touch My Framework" 完整转录（2023-12-04） | https://corecursive.com/vue-with-evan-you/ | 一手（口述） |
| 12 | Between the Wires 采访（原 freeCodeCamp，bomberbot 镜像） | https://www.bomberbot.com/open-source/between-the-wires-an-interview-with-vue-js-creator-evan-you/ | 一手（口述，镜像为二手载体） |

**未能访问但确认存在的一手来源（待补）**：blog.evanyou.me 全部旧文（《Vue.js: a (re)introduction》2015、《First Week of Launching Vue.js》2014、《Oversimplifying things is not an advantage》2013 等，站点被运营商反诈页劫持）；Medium @youyuxi 专栏文章（如 Vue 2.0 "Ghost in the Shell" 发布文，medium.com 不可达）。
