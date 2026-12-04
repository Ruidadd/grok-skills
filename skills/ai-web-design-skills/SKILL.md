---
name: ai-web-design-skills
description: >-
  当用户觉得用 AI 做的网页或界面很丑、很模板、AI 味重，并想按 X 帖「10 个设计 Skills」清单选用对应的外部专业设计技能库与工作流（反 AI
  味、UI/UX 知识库、艺术指导、3D 滚动世界、细节打磨、HTML 幻灯、编辑级图表、交互式架构图、整站克隆、Stitch
  设计系统），而不是反复改提示词时使用。
---
# AI 网页设计技能库路由清单（10 个设计 Skills）

> 【原帖】你用 AI 做的网页总是很丑？……现在 AI 写代码的能力已经足够强了，但设计审美依然是很多 AI 产品的短板。与其反复修改提示词，不如直接给 AI 装上专业设计师的知识库和工作流。下次用 Claude Code 做设计前，记得把这份清单翻出来。

本 skill 是一份**目录 / 路由模板**，用来判断该用 10 个外部设计技能库中的哪一个、按什么流程走、交付前查什么。它不是 10 个上游 skill 的合并版，也不代表这些仓库已经装在本机 skills 目录里。真正执行某个库时，以该仓库自己的 SKILL.md / README 原文为准。

标注约定（全文通用）：

- 【原帖】X 帖原文或其直接转述。
- 【来源仓库摘要】对 10 个 GitHub 仓库 README / SKILL.md 的概括，只用于选库和自查，不替代原文。
- 【本机执行细节】为在本机安全落地而补充的规则，不出自原帖，也不出自仓库。

---

## 1. 适用场景

【原帖】「你用 AI 做的网页总是很丑？」——从视觉审美、网页排版到交互动效，把这些设计 Skills「直接丢给你的 AI 提升审美」。

【本机执行细节】满足任一条就用本 skill：

- 用户要「按这份清单」挑专业设计技能库，或问「做设计前该用哪个 skill」。
- 用户点名 10 个库中的任意一个：Hallmark、UI/UX Pro Max、Taste Skill、Scroll World、Jakub's Skills、Frontend Slides、Diagram Design、Archify、AI Website Cloner、Google Stitch Skills。
- 用户明确对标其中某一类：反 AI 味技能包、3D 滚动世界、HTML 幻灯、编辑级 / 架构图、整站克隆、Stitch 设计系统。

以下情况不用本 skill（详见第 5 节）：

- 只是「做一个不像模板的新页面 / 改版」，且没点名这 10 个库 → frontend-design。
- 要在 Superdesign 画布里出稿 → superdesign。
- 要做信息图、科普长图 → codex（信息图）。
- 纯后端、API、数据库、运维等不改变外观与交互的工作。

---

## 2. 输入

【本机执行细节】开工前先从项目里读，读不到的一次问完：

1. **产出物**：新页面 / 网站、已有界面改版或审查、细节打磨、3D 滚动落地页、HTML 幻灯、专业图表、交互式架构图、整站克隆、Stitch 设计或设计系统提取。
2. **对象**：新建（一句需求）还是已有代码（路径、分支、PR）。克隆要给源 URL，并确认用户有权复现；PPT 转换要给 .pptx 文件。
3. **是否点名某个库**：这决定能否对已有设计使用 Hallmark。
4. **真实素材与事实**：截图、照片、产品界面、真实数字、品牌套件（色彩、字体、logo）。用户没给的事实留空或放标明的占位，不推断。
5. **技术栈与现有设计约束**：框架；是否已有 DESIGN.md、设计系统或 tokens。
6. **外部前置条件**：见步骤 3。
7. **若产出图表或视频**：按 visual-quality-pipeline 的要求准备结论、带来源的数据和规格。

【来源仓库摘要】有几个库自带「先问」环节，执行时照上游原文走：

- Hallmark：一次性问素材、受众、用途、语气。没答的项先推断，并在回复开头声明；数字、引言、logo 等事实一律不推断。
- Scroll World：采访主题（开放式提问，不给编造的行业选项）、故事节拍 / 区块、品牌套件，以及美术方向与镜头风格。
- Frontend Slides：问清是阅读型还是演讲型 deck，据此定内容密度。
- Diagram Design：在项目里第一次出图、风格 token 还是默认值时，先问是否定制。

---

## 3. 步骤

### 步骤 0：先翻清单，再动手

【原帖】与其反复修改提示词，不如直接给 AI 装上专业设计师的知识库和工作流；做设计前先翻这份清单。

【本机执行细节】用户说「太丑 / 太模板」时，不要在原提示词上反复加形容词兜圈；先走下面的分类与路由。

### 步骤 1：判断任务类型

【本机执行细节】先按第 5 节排除不归本 skill 的情况，再归入一类：

| 类型 | 典型信号 |
|---|---|
| A 新建页面 / 网站，要反 AI 味 | 「做个落地页 / 官网，别像 AI 做的」 |
| B 设计系统与跨技术栈 UI/UX 决策 | 选风格、配色、字体、UX 准则；Web / 移动 / 桌面多栈 |
| C 已有界面改版或审查 | 「这页太泛，重做一下 / 审一下」 |
| D 细节打磨 | 字体、间距、圆角、阴影、图标状态、微交互、无障碍 |
| E 3D 滚动世界落地页 | 飞行运镜、滚动穿越、微缩场景世界 |
| F HTML 演示文稿 | 路演、演讲、PPT 转网页 |
| G 编辑级专业图表 | 指定图表类型，要出版级 HTML / SVG |
| H 交互式架构 / 流程图 | 把想法、业务逻辑、代码库画出来；「做成一页」 |
| I 整站克隆 | 给 URL 要复现 |
| J Stitch 设计 | 在用或要用 Google Stitch；提取设计系统到 Stitch |

### 步骤 2：路由到 10 项中的一项

【本机执行细节】按下表选一个主库。一次只跑一个上游 skill 的流程，免得几套规则互相打架。细节见 3.1 的路由卡。

| 类型 | 选 | 区分要点 |
|---|---|---|
| A | Hallmark 或 Taste Skill | 两者都针对新建页面、反模板。Hallmark 面向任何新站 / 新页，带硬底线、一次性素材询问和 sloplint 检查。Taste Skill 面向公司、产品、店铺、SaaS、AI、开发者工具、游戏等商业站点，按业务类型规划页面，带浏览器门禁。用户没偏好时说明差别，让用户选；需要先从风格 / 配色 / 字体数据里定设计系统时，改选 UI/UX Pro Max |
| B | UI/UX Pro Max | — |
| C | Taste Skill（覆盖 redesign / restyle / polish / review） | 用户点名 Hallmark 时可用其 `redesign` / `audit`，否则 Hallmark 不碰已有设计；只要一份排序审查报告 → Jakub's Skills（better-interface）；要查 UX、无障碍、响应式问题 → UI/UX Pro Max |
| D | Jakub's Skills | 交互本身有问题时先修交互，抛光往后放 |
| E | Scroll World | 先过外部渲染服务的前置检查 |
| F | Frontend Slides | 要可在 PowerPoint 里编辑的 .pptx 不走这里（见第 5 节） |
| G | Diagram Design | 信息图 / 科普长图 → codex；产出一律走 visual-quality-pipeline |
| H | Archify | 仪表盘不走 Archify；产出一律走 visual-quality-pipeline |
| I | AI Website Cloner | 只限用户有权复现的页面 |
| J | Google Stitch Skills | 需要已配置的 Stitch MCP |

### 步骤 3：检查前置条件

【本机执行细节】

1. **上游 skill 是否可用**：在当前可用 skill 列表或项目文件里找对应 skill。找不到时，告诉用户「该库在本机未就绪」，给出仓库链接，由用户人工决定怎么处理。未就绪时不得声称跑过它的流程或检查脚本。可以先按路由卡的流程要点做计划；或经用户同意后改走 frontend-design 落版，并说明这不是该库的产出。
2. **运行依赖**（要求来自各仓库文档）：
   - Taste Skill：Node 22+，加 Chrome / Edge / Chromium。
   - Hallmark：sloplint 在有 Node 时运行。
   - UI/UX Pro Max：检索脚本需要 Python 3。
   - Archify：用 Node 跑自带 CLI。
   - Scroll World：需要 ffmpeg / ffprobe。
3. **外部服务与付费**：
   - Scroll World：仓库默认渲染链依赖外部付费生成服务（Higgsfield、Monid，按片计费或扣额度）。先查 CLI、登录状态和余额。本机没有就如实说明无法生成镜头，不能假装已经生成；任何付费调用都先报预计花费，等用户确认。
   - Stitch：需要已配置的 Stitch MCP，密钥放在用户本地配置，不要写进聊天或仓库。当前会话里没有 Stitch 工具时，停下说明前置条件，不编造 Stitch 结果。
   - 其他库中调用外部生成或付费服务的子路径，同样先查、再报价、再等确认。
4. **会产出图表或视频**：先加载 visual-quality-pipeline。

### 步骤 4：按所选技能的摘要流程执行

【本机执行细节】打开上游 SKILL.md 原文执行。3.1 路由卡里的「流程要点」只用来选库和自查，不能替代原文。上游没规定的落版细节，可以参照 frontend-design 的去模板原则，但不要复制它的正文。

### 步骤 5：图表与视频转 visual-quality-pipeline

【本机执行细节】以下路径只要产出图表或视频，就转 visual-quality-pipeline：Diagram Design；Archify（含 story / 视频导出）；Frontend Slides 里的数据图；Stitch 的 Remotion 路径；Scroll World 的镜头片段。规则：

- 数字只能由代码绘制。不用文生图写数字、坐标轴、标签或正文；生成模型只做无字的背景或插画。
- 按 plan → 实现 → 渲染 → 看帧 → 修订执行；与上游 skill 冲突时，以 visual-quality-pipeline 为准。
- 没看过渲染帧不交付。

### 步骤 6：验收与交付

【本机执行细节】按第 6 节清单自查。交付说明要写明：用了哪个库、为什么选它、跑过哪些检查及结果、哪些没验证、还缺哪些素材。

---

## 3.1 路由表

### 总览

| # | 名称 | 【原帖】一句话（星标） | 仓库 | 何时选它 |
|---|---|---|---|---|
| 1 | Hallmark | 专治 AI 味十足的网页，摆脱千篇一律的布局和视觉风格。（64.6K） | https://github.com/Nutlope/hallmark | 从零做新网站 / 新页面，要反 AI 味；或用户点名 Hallmark，要 redesign / audit 已有页面 |
| 2 | UI/UX Pro Max | 专业级 UI/UX 设计技能库，覆盖多种技术栈、配色方案、字体搭配和交互设计。（157.1K） | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 要用可检索的风格 / 配色 / 字体 / UX 准则数据定设计系统，或按具体技术栈实现、审查、修复界面 |
| 3 | Taste Skill | 让 AI 学会艺术指导、视觉构图和设计细节处理，提升网页整体质感。（124.3K） | https://github.com/Leonxlnx/taste-skill | 新建或改版公司 / 产品 / 店铺 / SaaS 等站点，用户嫌「很泛、很模板、像 AI 做的」 |
| 4 | Scroll World | 将普通落地页变成具有飞行式运镜、沉浸式滚动体验的 3D 网页。（11.2K） | https://github.com/oso95/scroll-world | 要把品牌做成可滚动的 3D 世界、飞行运镜 hero（需外部渲染服务） |
| 5 | Jakub's Skills | 专门打磨界面细节，从字体、间距、阴影到微交互，让 UI 更加精致。（13.2K） | https://github.com/jakubkrehel/skills | 页面已成形，要打磨字体、间距、圆角、阴影、图标状态、动效，或要一份排序审查报告 |
| 6 | Frontend Slides | 让 AI 制作具有专业排版、独特视觉风格和丝滑动效的 HTML 演示文稿。（33.4K） | https://github.com/zarazhangrui/frontend-slides | 做 HTML 演示文稿，或把 PPT / PPTX 转成网页幻灯 |
| 7 | Diagram Design | 内置 54 种专业图表设计类型，支持生成具有出版级视觉风格的 HTML 和 SVG 图表。（77.2K） | https://github.com/cathrynlavery/diagram-design | 用户明确要出版级 HTML / SVG 专业图表类型（信息图不走这里） |
| 8 | Archify | 把抽象的想法、复杂的业务逻辑和代码架构变成直观的交互式图表。（102.2K） | https://github.com/tt-a1i/archify | 把想法、业务流程或代码库变成可交互的独立 HTML 图；分析仓库架构；做一页 explainer（不做仪表盘） |
| 9 | AI Website Cloner | 输入网站 URL，让 AI 自动分析并复现网页布局、视觉样式和交互效果。（40.2K） | https://github.com/JCodesMore/ai-website-cloner-template | 给 URL，把用户有权复现的页面重建为本地可运行代码 |
| 10 | Google Stitch Skills | Google 官方设计技能库，配合 Stitch MCP 实现界面设计、网页生成和设计系统提取。（15.4K） | https://github.com/google-labs-code/stitch-skills | 已配置 Stitch MCP，要在 Stitch 里生成 / 编辑界面、提取设计系统，或把设计转成组件 |

### 1. Hallmark

- 【原帖】Hallmark（64.6K Star🌟）专治 AI 味十足的网页，摆脱千篇一律的布局和视觉风格。
- 何时选：新建网站或页面。不选：用户没点名 Hallmark 时，不用它改任何已有设计。
- 【来源仓库摘要】
  - 定位：让编码助手生成的 UI 看起来「被设计过，而不是被生成」。手段是一条不可豁免的底线，加上随机发放的设计方向，避免连续几次产出彼此趋同；一屏一个想法。
  - 流程：
    1. Pre-flight：先读项目。根目录有 DESIGN.md 就以它为准；真实品牌不凭记忆配主题。
    2. 一次性询问素材、受众、用途、语气。
    3. 先设计页面，再命名。
    4. 发放或自定方向。
    5. 加载布局、图像、工艺、题材、主题等参考。
    6. 输出一次 Picks 块。
    7. 先做 hero，再做全页。
    8. Sweep：有 Node 时用仓库自带的 sloplint 检查，直到没有 FAIL；再做评审与收尾。
  - 底线举例：
    - 颜色和字体全部走 `:root` token。
    - 不用 `transition: all`，不对 width / height / top / left 做动画。
    - 不编造指标、证言、logo 墙或案例数。
    - 不用紫蓝渐变、卡片套卡片、emoji 当图标。
    - 1280×800 首屏能看到标题、一句话和主操作。
    - 每个交互元素有 `:focus-visible`，每个动画有 reduced-motion 回退。
  - 用于已有设计的两个动词（仅在用户点名时）：`redesign`（保留内容与接线的整体重设计）、`audit`（出报告）。

### 2. UI/UX Pro Max

- 【原帖】UI/UX Pro Max（157.1K Star🌟）专业级 UI/UX 设计技能库，覆盖多种技术栈、配色方案、字体搭配和交互设计。
- 何时选：覆盖 Web、移动、桌面三类平台，适合以下需求：
  - 要一套有数据支撑的设计系统（风格、配色、字体、效果、反模式）；
  - 要按检测到的技术栈给实现指导；
  - 要审查 / 修复 UX、无障碍、响应式问题。
- 不选：纯后端、API / 数据库、非视觉性能、运维。
- 【来源仓库摘要】
  - 本地可检索数据（仓库自述）：约 80 种风格、194 套产品配色与推理档案、74 组字体搭配、141 条 UX 准则、105 个图标、20 个 GSAP 预设、25 种图表类型、23 个技术栈。
  - 流程：
    1. 分析需求：产品类型、受众与使用场景、风格关键词；从项目文件检测技术栈。
    2. 新页面 / 新项目必须先生成设计系统（`--design-system`），可持久化为一份 MASTER 加页面级覆盖。
    3. 按需做单领域补充检索（`--domain`）。
    4. 查技术栈指南（`--stack`）。
    5. 交付前检查。
  - 检索原则：选能满足需求的最小检索模式，一次查询只放一个主意图；核对结果是否适合当前产品与平台；检索结果只是建议，不覆盖用户与仓库规则。
  - 子技能：ui-ux-pro-max、design、design-system、ui-styling、brand、banner-design、slides。

### 3. Taste Skill

- 【原帖】Taste Skill（124.3K Star🌟）让 AI 学会艺术指导、视觉构图和设计细节处理，提升网页整体质感。
- 何时选：
  - 新建、改版、换风格、打磨或审查以下站点：落地页，以及公司、产品、店铺、咖啡馆、酒店、工作室、SaaS、AI、开发者工具、游戏站点；
  - 形式可以是静态 HTML/CSS，也可以在现有 React、Next.js、Vue、Svelte、Astro、Tailwind 项目里；
  - 或者用户说页面「很泛、很模板、像 AI 做的」。
- 【来源仓库摘要】（skill 名 `design-taste-frontend`）
  - 目标：做一家好公司会上线的网站——直白说明卖什么，每屏展示真实的东西，看起来为这个客户定制，既不像模板也不像艺术品。
  - 先定业务类型，类型决定页面规划。
  - 原则：
    - 文案直白，有自己的语气。
    - 全站一套系统；一屏一个区块；左右内容边缘相等。
    - 用真实照片和真实产品界面；客户没有时，用有授权的替代照片。
    - 每页一个 hero 入场，加一到两个高光时刻；悬停微交互要克制。
    - 着色器和 3D 场景只用于科技、AI、开发者工具、游戏、金融科技、硬件类；本地小店用照片。
  - 门禁：在真实浏览器多个宽度下检查。仓库带 checker 和完成门禁，SKILL.md 自带 Stop hook 调用门禁脚本。
  - 隐私：地址只写到街道 / 区，不写门牌号、邮编或真实格式的电话。

### 4. Scroll World

- 【原帖】Scroll World（11.2K Star🌟）将普通落地页变成具有飞行式运镜、沉浸式滚动体验的 3D 网页。
- 何时选：用户要「3D 世界」/ 穿越式 hero、滚动电影感、微缩场景落地页，想把业务做成可滚动的世界。
- 【来源仓库摘要】
  - 原理：滚动驱动预渲染视频的时间轴。镜头从场景外飞入内部，再连续飞向下一个场景，全程无剪辑。
  - 流程：
    1. Bootstrap：检查外部 CLI、鉴权、额度和 ffmpeg / ffprobe。
    2. 采访用户：主题、故事节拍 / 区块、品牌套件、美术方向、镜头风格。
    3. 生成场景静帧；可选：抠图让场景漂浮。
    4. 选镜头架构：连续前推，或俯冲加航拍连接。
    5. 生成连接片段，并为平滑拖动重新编码。
    6. 组装页面：用框架无关的原生 JS scrub 引擎。
    7. 检查接缝。
  - 关键规则：相邻片段的接缝必须逐帧一致，否则场景之间会「跳」。
  - 外部依赖：静帧和视频链依赖 Higgsfield、Monid 等外部付费服务。
- 【本机执行细节】
  - 先完成步骤 3 的前置检查。没有服务时，只交付能做的部分（例如采访结果和场景 / 镜头规划），并说明镜头未生成。
  - 生成的静帧和片段里不出现文字或数字；页面上的标题、数字、标签都用 HTML 写。
  - 接缝按 visual-quality-pipeline「看帧再交付」的要求检查。

### 5. Jakub's Skills

- 【原帖】Jakub's Skills（13.2K Star🌟）专门打磨界面细节，从字体、间距、阴影到微交互，让 UI 更加精致。
- 何时选：页面结构已经有了，要打磨细节，或要一份按严重度排序的界面审查报告；也可审查分支 / PR 引入的界面回归。
- 【来源仓库摘要】
  - 合集主要条目：
    - better-interface：从无障碍、布局、文案、字体、色彩、UI 抛光、动效几方面做整屏审查，输出一份排序报告。
    - better-ui：圆角、光学对齐、阴影、图标状态的精确值。
    - better-motion：先决定该不该动，再给时长、缓动、缩放、位移和进出场配方。
    - better-typography、better-layout、better-colors、better-accessibility（对照 WCAG 2.2）、better-writing。
    - 另有 interface-review、build-design、explain-interface、break、state-machine、variant、afk、upskill，多数由用户手动调用。
  - 原则（以 better-ui 为例）：
    - 给的是精确值，不是近似范围。
    - 保留项目已有的组件库、token 和密度。项目里刻意一致的约定不算问题；同一细节出现两种做法才算。
    - 交互没修好之前，抛光问题往后放。
    - 嵌套表面的外层圆角 = 内层圆角 + 内边距。
    - 阴影表达层级，边框表达结构。
    - 悬停样式只给支持悬停的指针设备。
    - 没法在浏览器里验证的项，标为未验证。

### 6. Frontend Slides

- 【原帖】Frontend Slides（33.4K Star🌟）让 AI 制作具有专业排版、独特视觉风格和丝滑动效的 HTML 演示文稿。
- 何时选：从零做演讲 / 路演用的 HTML 演示文稿，或把 PPT / PPTX 转成网页。
- 【来源仓库摘要】
  - 原则：
    - 零依赖单 HTML 文件（内联 CSS / JS）。
    - 先生成视觉预览让人挑，不让人做抽象选择。
    - 拒绝千篇一律的「AI slop」。
    - 渐进加载风格索引。
    - 固定 1920×1080 的 16:9 舞台整体缩放，不为手机重排内容。
    - 支持 prefers-reduced-motion。
  - 流程：
    1. 判断模式：新建，还是 PPT 转换。
    2. 内容发现：问清阅读型还是演讲型，定内容密度；内容超量就拆页，不缩字。
    3. 风格发现：直接生成 3 个风格预览让用户挑。
    4. 生成演示并交付；可选部署或导出 PDF。

### 7. Diagram Design

- 【原帖】Diagram Design（77.2K Star🌟）内置 54 种专业图表设计类型，支持生成具有出版级视觉风格的 HTML 和 SVG 图表。
- 何时选：
  - 用户明确要出版级 / 编辑级 HTML / SVG 专业图表类型，如架构、流程、时序、状态机、ER、时间线、泳道、雷达、桑基、用户旅程、Wardley 图等；
  - 或要把 draw.io、Mermaid、Excalidraw、PlantUML 的图重绘成统一风格。
- 不选：信息图 / 科普长图（走 codex）；能用表格、列表或一句话说清的内容。
- 【来源仓库摘要】
  - 风格指南门：在项目里第一次出图时，若 token 仍是默认值，先问用户怎么定制。选项有：网站 URL、已有 skill、本地设计系统、粘贴 token、保持默认、载入已存档案。不把默认皮肤悄悄塞进有品牌的项目。
  - 哲学：
    - 最高质量的动作通常是删除。
    - 每个节点代表一个独立概念，每条连线都携带信息。
    - 强调色只给 1–2 个焦点节点。
    - 目标密度约 4/10；超过 9 个节点，多半该拆成两张图。
  - 选择：先选语义模式，再选视觉类型。动手前用一句话说明所选类型、尺寸预设，以及因复杂度预算要删掉的内容。
  - 风格：仓库自称不用阴影、不要粗糙的 Mermaid 式出图。默认静态，只在用户要求或动画能说明有序变化时才加动画。输出前过一遍 Taste Gate 检查清单。
- 【本机执行细节】必须走 visual-quality-pipeline，数字只能由代码绘制。

### 8. Archify

- 【原帖】Archify（102.2K Star🌟）把抽象的想法、复杂的业务逻辑和代码架构变成直观的交互式图表。
- 何时选：
  - 把系统、API 调用、流水线、数据模型、历史或代码库画成可探索的独立 HTML 交互图（架构、工作流、时序、数据流、生命周期 / 状态、ERD、类图、树、时间线、瀑布）；
  - 分析本地仓库的模块耦合、循环依赖、层违规和复杂度热点；
  - 用户要「做成一页 / 用页面讲」的 explainer。
- 不选：仪表盘。
- 【来源仓库摘要】
  - 流程：
    1. 按问题选图类型。
    2. 读作者默认值和对应示例。
    3. 画真实代码库时，先追踪源码证据。
    4. 写完整的候选数据。
    5. 跑 finalize，其中包含校验、交付、严格检查和真实浏览器检查。
    6. 非零退出就是失败，按失败的那道门修复。
  - Mermaid 输入只取拓扑与含义，重新编写，不照搬样式。
  - 日常主题缺少的个人事实（日期、金额、规则）要问，不编。
  - Explainer 默认只提议，不主动生成；用户要页面时才生成，结论先行。只有用户要求切换 explainer 模式时，才改写全局规则文件。
  - 可导出图片、SVG、WebM，以及带讲解的 story / 视频。
- 【本机执行细节】图表与 story / 视频导出必须走 visual-quality-pipeline，数字只能由代码绘制。

### 9. AI Website Cloner

- 【原帖】AI Website Cloner（40.2K Star🌟）输入网站 URL，让 AI 自动分析并复现网页布局、视觉样式和交互效果。
- 何时选：用户给出 URL，要把已有网页重建为本地可运行、可编辑的代码（含 Framer 站和动画页）。
- 【来源仓库摘要】（skill 名 `clone-website`）
  - 原则：先还原源站，再谈新设计方向。交付可运行、可编辑的代码；截图、iframe、下载的生产包只作参考，不当实现。
  - 流程：
    1. 规划：读项目约定，打开源 URL，记录源站到本地的路由映射和文件归属。
    2. 先观察再动手：
       - 在桌面和移动宽度下全页滚动，操作菜单、标签、手风琴、轮播和悬停；
       - 分清滚动、点击、悬停、时间各自驱动什么；
       - 读计算样式，不凭一张截图猜；
       - 按视口和状态保存截图。
    3. 完整首版：先定字体、页宽、颜色、资源、路由和共享组件，再做各区块。
    4. 对比修复：在同视口、同滚动位置、同状态下对比。先修大差异（几何、缺失层、字体换行、裁切），再修间距和动效，反复直到收敛。
  - 完成标准：构建成功，并且做过渲染对比；没检查过的结果不宣称像素级一致。交付时附运行说明、路由映射、桌面 / 移动对比、实际跑过的检查和剩余差异。
- 【本机执行细节】只在用户有权复现的页面上使用。

### 10. Google Stitch Skills

- 【原帖】Google Stitch Skills（15.4K Star🌟）Google 官方设计技能库，配合 Stitch MCP 实现界面设计、网页生成和设计系统提取。
- 何时选：用户在用或要用 Google Stitch，具体包括：
  - 从文字或图片生成界面；
  - 编辑界面并生成变体；
  - 从代码或网站提取 DESIGN.md 设计系统；
  - 把现有前端上传为 Stitch 设计；
  - 把 Stitch 设计转成 React / React Native 组件。
- 前置：需要已配置的 Stitch MCP，密钥放在用户本地配置，不要写进聊天或仓库。
- 【来源仓库摘要】
  - 三组技能：
    - stitch-design：generate-design、extract-design-md、extract-static-html、code-to-design、manage-design-system、upload-to-stitch。
    - stitch-build：react-components、react-native、shadcn-ui、react-vite-dashboard、remotion 等。
    - stitch-utilities：design-md、site-md、enhance-prompt、taste-design、stitch-loop。
  - generate-design 流程：调用生成前先增强提示词。
    1. 找到或新建项目。
    2. 查有没有设计系统，没有就先交给 manage-design-system。
    3. 把含糊说法换成专业 UI 术语。
    4. 最终提示词只写布局、内容和结构；颜色、字体、主题交给项目级设计系统。
    5. 按模式走文生、图生、编辑或变体流程。
- 【本机执行细节】会话里没有 Stitch 工具时，停下说明前置条件，不编造 Stitch 结果。remotion 路径会产出视频，必须走 visual-quality-pipeline。

---

## 4. 硬约束和禁止事项

### 来自原帖

- 用户嫌丑时，不要在原提示词上反复修修补补；先按这份清单选库，用专业知识库和工作流来做。

### 来自来源仓库（执行对应库时必须遵守）

- Hallmark：用户没点名，不用它改已有设计。
- 不编造数字、证言、客户 logo、案例数量和个人事实（Hallmark 的底线；Archify 要求缺事实就问）。
- AI Website Cloner：截图、iframe、下载的生产包只作参考，不当实现交付；没做渲染对比，不宣称像素级一致。
- Archify：不用于仪表盘；只有用户要求切换 explainer 模式时，才改写全局规则文件。
- Diagram Design：有品牌的项目里，不悄悄用默认皮肤出图。
- Stitch generate-design：生成提示词只写布局、内容、结构，不写颜色、字体、主题。

### 本机执行细节

- 本 skill 是目录 / 路由模板：不合并、不大段复制 10 个上游 skill 的正文；执行以上游原文为准。
- 不假装这 10 个仓库已经装在本机 skills 目录里。不声称运行过没运行的脚本或门禁（sloplint、门禁脚本、finalize 等）；没跑的写「未验证」。
- 不虚构「神级提示词」，也不写原帖和仓库里都没有的方法、原则或清单。
- 涉及图表或视频：数字只能由代码绘制，按 visual-quality-pipeline 执行（plan → 实现 → 渲染 → 看帧 → 修订）；不用文生图写数字、坐标轴、标签或正文。
- 不写入任何账号、密钥、个人信息或 API key 示例。Stitch：需要已配置的 Stitch MCP，密钥放在用户本地配置，不要写进聊天或仓库。
- Scroll World / Stitch / 付费渲染链：先检查前置条件；本机没有对应服务就如实说明，不能假装已经生成；付费调用前先取得用户确认。
- 克隆网站：只在用户有权复现的页面上使用。
- 星标数字以原帖为准，不改成 API 数字。

---

## 5. 与本机已有 skill 的分工

| 本机 skill | 它负责什么 | 什么时候走它，而不是本 skill | 与本 skill 怎么衔接 |
|---|---|---|---|
| frontend-design | 本机默认的「做出有识别度、非模板 UI」通用设计原则（题材、字体、hero、动效克制等） | 只是「做一个不像模板的新页面 / 改版」，且用户没点名这 10 个库 | 先用本 skill 选库，具体落版仍可遵守 frontend-design 的去模板原则。本 skill 不另写一套通用视觉原则来替代它，也不复制它的正文 |
| superdesign | 在 Superdesign 画布上设计 / 改设计、对比模型、提炼设计系统、做幻灯和平面 | 用户要在画布里做稿 | 本 skill 不讲画布 CLI。用户要用这 10 个编码 agent 技能库在代码里出页面、图表或做克隆时，走本 skill |
| visual-quality-pipeline | 图表、信息图、数据图、解说 / 动画视频的强制质量流水线 | 不是二选一，而是叠加 | Diagram Design、Archify、Stitch 的 Remotion / 视频路径，以及其他产出图表或视频的路径，一律转去这条流水线；冲突时以它为准 |
| codex（信息图） | 静态信息图 PNG / SVG 课题（可选再做动效短视频） | 用户要信息图、科普长图 | 不用本 skill 的 Diagram Design 抢这个入口。只有用户明确要「出版级 HTML/SVG 专业图表类型」或「把系统 / 代码变成交互式架构图」时，才路由到 Diagram Design 或 Archify，并且仍要遵守 visual-quality-pipeline |

【本机执行细节】补充：用户要能在 PowerPoint 里直接改字的 .pptx 时，不走 Frontend Slides（它输出 HTML），改用本机的 PPT 类 skill（如 design-ppt）。

---

## 6. 验收清单

- [ ] 已判断任务类型，说明选了哪个库、为什么（对照 3.1 的「何时选」）。
- [ ] 已确认这个任务不该走 frontend-design、superdesign 或 codex。
- [ ] 已检查前置条件：上游 skill 是否可用；运行依赖（Node、浏览器、Python、ffmpeg）；外部服务（Stitch MCP、Scroll World 渲染链）。缺什么都已如实告诉用户。
- [ ] 执行的是上游原文流程，没有拿本 skill 的摘要冒充。跑过的检查（sloplint、门禁、finalize、渲染对比等）列出了结果，没跑的标「未验证」。
- [ ] 没有编造数字、证言、logo、案例或个人事实。
- [ ] Hallmark 只用于新建，或用户点名后的 redesign / audit。
- [ ] 图表 / 视频：数字由代码绘制；visual-quality-pipeline 全程走完；交付前看过渲染帧。
- [ ] 克隆：已确认用户有权复现；交付含路由映射、桌面 / 移动对比和剩余差异。
- [ ] 付费或外部生成调用都事先取得了用户确认；没生成的东西没有说成已生成。
- [ ] 代码、聊天、仓库里没有账号、密钥、个人信息或 API key 示例。
- [ ] 按所选库的要求，在真实浏览器或渲染结果里看过成品。

---

## 7. 示例提示词与用法

【原帖】原帖没有给出更长的用户提示词模板，只说把这些 Skills「直接丢给你的 AI」，以及「下次用 Claude Code 做设计前，记得把这份清单翻出来」。不要虚构「神级提示词」。

【来源仓库摘要】下面只收仓库里真实出现过的用法：

- **Hallmark**（argument-hint）：`<prompt> | redesign <path> | audit <path>`。新建时传需求；`redesign` / `audit` 只在用户点名 Hallmark 时用于已有设计（仓库描述里的写法是 `/hallmark redesign <path>`）。
- **Jakub's Skills**（仓库 README 的安装命令）：`npx skills add jakubkrehel/skills`。这里只记录出处，是否安装由用户人工决定，本 skill 不执行安装。
- **Scroll World**：先采访主题、故事节拍 / 区块和品牌套件，再做连续滚动运镜落地页。
- **AI Website Cloner**：输入网站 URL，重建为本地可运行代码（只限用户有权复现的页面）。
- **Google Stitch Skills**：需已配置 Stitch MCP，再做界面设计、网页生成或设计系统提取。
- **Archify**：用户说「做成一页」「用页面讲」时，直接生成一页式 explainer（这是仓库描述里的触发说法）。

---

## 8. 来源

- 原帖：https://x.com/GaoShanZkk/status/2128040860269076676（2026-12-02 发布）
- 原帖列出的 10 个仓库（星标为原帖数字）：
  1. Hallmark（64.6K）：https://github.com/Nutlope/hallmark
  2. UI/UX Pro Max（157.1K）：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
  3. Taste Skill（124.3K）：https://github.com/Leonxlnx/taste-skill
  4. Scroll World（11.2K）：https://github.com/oso95/scroll-world
  5. Jakub's Skills（13.2K）：https://github.com/jakubkrehel/skills
  6. Frontend Slides（33.4K）：https://github.com/zarazhangrui/frontend-slides
  7. Diagram Design（77.2K）：https://github.com/cathrynlavery/diagram-design
  8. Archify（102.2K）：https://github.com/tt-a1i/archify
  9. AI Website Cloner（40.2K）：https://github.com/JCodesMore/ai-website-cloner-template
  10. Google Stitch Skills（15.4K）：https://github.com/google-labs-code/stitch-skills
- 【本机执行细节】2026-12-04 用 GitHub API 核对过，各库星标与原帖接近，略有出入，这里保留原帖数字。原帖附带的短视频只是落地页视觉演示，没有提供额外方法。
