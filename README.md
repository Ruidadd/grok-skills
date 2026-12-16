# grok-skills

这是 Ruida 的 Grok Bot skills 备份。2026-12-16 与盒子工作流同步，共 42 个 skill。

| 目录 | Skill 名称 | 说明 |
|---|---|---|
| ai-run | ai-run | 把写作、编码、规划、审稿、调研、视频/引擎实现或 Gemini 快任务交给 Claude 或 Gemini 时走共享 ai-run CLI，不要直接调用 claude/agy（Codex 已停用）。build 和 code 用最新 Fable，plan/write/review 用最新 Opus；Claude 额度用尽时 plan/review 退到 Gemini 4 Carbon、write/short 退到 Neon（`--no-fallback` 可关）；research 走 agy OAuth，不调用 gemini CLI |
| ai-video-open-pipeline | ai-video-open-pipeline | End-to-end AI video pipeline on this box (talking-head / 口播精剪, product demo, explainer, or storyboard-to-final-cut) using local media, gflow, Remotion, HyperFrames and Colab under subscription-only budget rules. Use when asked to make a complete AI video, 一条龙出成片, 口播管线, 网感精剪, or to apply the Antigravity / Gemini open video toolkit. Do not use for a single still, a standalone chart, or a Remotion-only short with no voice or AI footage. |
| ai-web-design-skills | ai-web-design-skills | 按「10 个设计 Skills」清单，路由到外部专业设计技能库与工作流（反 AI 味、UI/UX、3D 滚动、HTML 幻灯、编辑级图表、整站克隆、Stitch 等），而不是反复改提示词 |
| builder-intel-getting-started | builder-intel-getting-started | 一线建设者情报 bot 模板导入后，与新主人第一次对话时使用 |
| codex | Codex 信息图 | 用 Codex 做静态信息图（PNG/SVG）；动效短视频默认改走 Claude，数字只由代码绘制，审图修订后再交付 |
| dwarkesh-ai-rnd-avalanche | dwarkesh-ai-rnd-avalanche | 判断或核对 AI 研发自动化、递归自我提升（RSI）和超人级研究员时间线时加载；材料来自 Dwarkesh Patel 2026-11-13 视频文章 |
| explainer-video-production | explainer-video-production | 制作科普、历史、人物、技术原理或调研类视频（YouTube 16:9 或 Shorts 9:16） |
| focus-code | focus-code | 写程序、脚本或静态图表时的分流入口：复杂走 Claude build，中等走 Codex code，并带最小验收与熔断 |
| focus-video | focus-video | 做解说/科普/Shorts 等视频时的总入口：确认页→plan→tokens→Claude Code 调 Blender/Remotion/Unity 实现→抽帧→跨模型 review→≥2 轮修订后交付。Grok 只分派，不渲染。 |
| focus-writing | focus-writing | 长文、简报、公众号和副业文案的写作入口：规划、写作、跨模型审稿后落盘，正文不贴进对话 |
| getting-started | getting-started | 动画大师 bot 与新主人的第一次对话 |
| mckinsey-level-deck | mckinsey-level-deck | 做麦肯锡级别的演示文稿（.pptx）时使用。只规定质量标准，做法交给模型自行判断。 |
| plain-style | plain-style | 少修饰、可核实的写作和视频硬约束与黑名单；写文章、口播或做讲解视频时，交付前必须验收 |
| routine-healthcheck | routine-healthcheck | 每周检查各 bot 例行任务的失败、空跑和配额浪费，一切正常则保持沉默 |
| skill-1791731700276 | 一线建设者动态深度解读 | 对 X 等平台上一线建设者、操盘手、顶级投资人的帖子做深度解读，写成可跨期跟进的投研简报与 HTML 长文 |
| skill-1791777822743 | 视频深度长文（图文版） | 把 YouTube/视频链接改写成完整独立的中文深度长文（含关键图表），不是简短摘要 |
| transcript-healthcheck | transcript-healthcheck | 扫描最近一天的 bot 对话，找出反复出现的摩擦并提议修复，没有问题则保持沉默 |
| visual-quality-pipeline | visual-quality-pipeline | 做图表、信息图或解说/动画视频时，先规划、用代码渲染、看真实帧再修改，然后交付 |
| youtube-daily-picks | youtube-daily-picks | 从已订阅和未订阅频道生成每日 YouTube 视频推荐（必看 / 没订阅但值得看 / 选看）。默认不自动加入播放列表，除非用户明确要求。 |
| aws-wechat-article-assets | aws-wechat-article-assets | 管理公众号业务资料库，并导入主题、配色与字体预设包 |
| aws-wechat-article-formatting | aws-wechat-article-formatting | 把 Markdown 文稿转成微信可粘贴的 HTML，并切换排版主题 |
| aws-wechat-article-images | aws-wechat-article-images | 按文章内容生成公众号封面与配图，支持多种画风 |
| aws-wechat-article-main | aws-wechat-article-main | 公众号一条龙总控：选题、写稿、审稿、排版、配图到发布 |
| aws-wechat-article-publish | aws-wechat-article-publish | 把图文放入公众号草稿箱或群发，并做发布前检查 |
| aws-wechat-article-review | aws-wechat-article-review | 发布前审稿：敏感词、错别字与平台合规 |
| aws-wechat-article-topics | aws-wechat-article-topics | 修改已有公众号标题和摘要 |
| aws-wechat-article-writing | aws-wechat-article-writing | 对已有公众号稿做改写、续写和润色 |
| aws-wechat-sticker | aws-wechat-sticker | 做一组风格统一的贴图或多图推送，并为每张配文 |
| brainstorming | brainstorming | 动手做新功能或创意之前，先把需求与方案想清楚 |
| cold-email | cold-email | 撰写并运营能拿到回复的 B2B 冷邮件与多渠道跟进 |
| content-strategy | content-strategy | 规划内容策略、选题支柱和编辑日历 |
| copywriting | copywriting | 为落地页、定价页、功能页等撰写或改写营销文案 |
| cro | cro | 优化营销页和表单的转化率 |
| frontend-design | frontend-design | 做有明确审美方向的前端界面，避免模板化默认样式 |
| launch | launch | 规划产品发布、功能公告和上线检查清单 |
| lead-magnets | lead-magnets | 设计用于获客的线索磁铁，如清单、模板和电子书 |
| pricing | pricing | 制定定价、套餐与变现策略，并审查定价页 |
| skill-creator | skill-creator | 创建、改进和评测 skill，并优化触发描述 |
| social | social | 为 LinkedIn、X、Instagram、TikTok 等撰写与排期社媒内容 |
| systematic-debugging | systematic-debugging | 遇到 bug 或测试失败时，先定位根因再提出修复 |
| webapp-testing | webapp-testing | 用 Playwright 测试本地 Web 应用，截图并查看浏览器日志 |
| writing-plans | writing-plans | 在改代码之前，把多步骤任务写成可执行计划 |

## 第三方来源

- coreyhaines31/marketingskills（MIT）：copywriting、social、content-strategy、launch、cold-email、cro、lead-magnets、pricing
- anthropics/skills（Apache-2.0，许可证见各自目录下的 LICENSE.txt）：frontend-design、webapp-testing、skill-creator
- obra/superpowers（MIT，已轻量改写以便独立使用）：brainstorming、writing-plans、systematic-debugging
- aiworkskills/wechat-article-skills（Apache-2.0，已移除发布与凭证脚本 `publish.py`、`getdraft.py`；保留 `article_init.py`）：aws-wechat-*
