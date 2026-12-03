---
name: ai-run
description: >-
  Use whenever a bot hands writing, coding, planning, review, research,
  video/engine builds, or fast Gemini tasks to Claude/Gemini via the
  shared ai-run CLI (never call claude/agy directly; Codex is retired). Build
  and code use latest Fable; plan/write/review use latest Opus.
---
# ai-run — 各取所长的模型路由

Never call `claude -p` / `agy` directly（Codex 已停用，不要调用 `codex exec`）. Use `ai-run <type> --bot <你的名字> [--out FILE] [-i img ...] [--effort low|medium|high|xhigh] [--model NAME] [--no-fallback] < prompt.md`. Prompt always via stdin/file (empty → exit 65). Every call is logged to `/home/box/tools/ai-run/log.jsonl`.

**分工（2026-11-25，无 ChatGPT/OpenAI 订阅，不再用 Codex）：** Claude 承担长规划、复杂程序、视频/引擎实现；**plan/write/short/审查用最新 Opus（别名 `opus`）；build 和 code 用最新 Fable（别名 `fable`，当前家族为 Fable 5.1）**。可用 `--model` 或环境变量 `CLAUDE_MODEL` 覆盖。`code`（中等代码与静态图表/信息图）改由 Claude Fable 做；`-i` 贴图对 code/build/review 生效（把图片绝对路径写进 prompt，Claude 用 Read 工具看图）；Gemini 做 `fast` 与 `research`，都走 `agy` 的 Google 订阅 OAuth（不调用 `gemini` 二进制，也不使用 `GEMINI_API_KEY` 等计费密钥；research 失败再退到 Claude write）；需要配乐时用 Gemini API 的 Lyria（默认 plain-style 不加 BGM）。`youtube` 仍只走 box 浏览器 Gemini web。DeepSeek（`dsh`）为可选省额度编程备胎，默认不经 ai-run。

| type | 用途 | 实际调用 |
|---|---|---|
| plan | 分镜、设计、架构、难推理、长规划 | `claude -p --model opus --effort xhigh`，15 分钟超时，超时或空输出自动降到 high 重跑。若 Claude 因额度/限流失败，同一次调用内再走一次 `agy --model gemini-4-carbon-high`（Carbon 无 xhigh，high 是其最高档） |
| write | 草稿、文章、简报、文案 | `claude -p --model opus --effort high`。Claude 额度用尽时一次 fallback 到 `agy --model gemini-4-neon-high` |
| short | 短文案、标题、字幕 | `claude -p --model opus --effort medium`。Claude 额度用尽时一次 fallback 到 `agy --model gemini-4-neon-medium` |
| build | **复杂程序、视频/引擎实现（Remotion / Blender，及已安装的 Unity/Unreal）** | `claude -p --model fable --effort high`（可用 `--effort medium\|high\|xhigh` 或 `--model`），`--permission-mode bypassPermissions`，默认超时 **90 分钟**（`AI_RUN_BUILD_TIMEOUT`，秒）。超时且 stdout≥200 字节时 **soft-ok（exit 0）**，提示从 CWD 产物续跑/审片，避免熔断整单。**额度用尽也不 fallback 到 Gemini**（见下） |
| code | 中等脚本、数据、**静态图表/信息图代码**；可 `-i` 贴图 | `claude -p --model fable --effort high`（`--effort medium\|high\|xhigh`、`--model` 可覆盖），`--permission-mode bypassPermissions`，默认超时 30 分钟（`AI_RUN_CODE_TIMEOUT`，秒）。**额度用尽也不 fallback 到 Gemini** |
| review | 审代码/文档/渲染帧（跨模型） | 两步：① 全新 Claude 会话 `claude -p --model opus --effort high --allowedTools Read Grep Glob`，分 **Blocking**（会出事故）/ **Suggestions**；② Gemini `agy --model gemini-4-hydrogen-high` 只补漏，输出标注 **UNVERIFIED**，采纳前由 Claude/调用方核实。Gemini 失败 → 仍 exit 0，只返回 Claude 审查并注明；Claude 非额度失败 → exit≠0（熔断）。Claude 额度/限流失败 → 同一次调用内用 `agy --model gemini-4-carbon-high` 单独出一份审查（标注 UNVERIFIED，不再做交叉审查）。`-i` 图片由 Claude 读。`--reviewer` 已无实际作用（传 codex 会提示已停用） |
| fast | 翻译、格式整理、批量小任务、短文摘要 | `agy -p=... --model gemini-4-hydrogen-{low\|medium\|high}`（默认 high）。**不做**规划、写代码、审图 |
| youtube | YouTube 视频理解 | 不调 CLI，exit 2 → 用 box 浏览器 Gemini web (wuruidav2@gmail.com) |
| research | 深度调研/长文档 | **默认 `agy --model gemini-4-carbon-high`**（可用 `--model` 覆盖），走 Google 订阅 OAuth，不调用 `gemini` CLI。失败或空输出自动 fallback 到 Claude write（`--model opus`）。若这步 Claude 也因额度失败，再走一次 `agy --model gemini-4-carbon-high`。`--cli` 仍可用（同路径）。不再对「未加 --cli」瞬间 exit 2 |

Notes:
- Rule: build/code 都由 Fable 写，review 由全新 Opus 会话 + Gemini 交叉看。同一家族容易有同样盲区：每次被纠正的问题都写成测试/硬检查补上。
- **不要**把静态图表流水线改成 `build`；**不要**把复杂应用/视频/引擎实现继续丢给 `code`。
- 这台制作机没有独显，不要在上面安装 Unity / Unreal 做硬渲。二维用 Remotion，三维用已安装的 Blender；Unity/Unreal 只在已有 GPU 的机器上、并且已安装且有许可证时由 Claude Code（Fable）调用。
- Circuit breaker unchanged: 同一任务第一次 `ai-run` exit≠0 立刻停，不换 type 连环重试。`research` 的 agy→write、`build` 的 timeout soft-ok，以及下面的 **Claude 额度 → Gemini 4 Neon/Carbon**，都是 **同一次 ai-run 调用、同一 type 内** 的恢复，不算连环重试。
- **Claude 额度用尽时的 Gemini 4 fallback（2026-12-03，模型按档位更新于当日 08:20）：** 仅在 Claude 调用因额度/用量/限流失败时触发（匹配 Claude CLI 的真实报错，例如 `You've hit your weekly limit`、`You've hit your 5-hour limit`，以及 CLI 自己用来识别用量错误的前缀；认证失败、AUP、断线、超时不会触发）。文本型 mode 只 fallback **一次**，同一份 prompt，结果写到原来的 stdout/`--out`。映射依据 Google「Choosing a model」与本机 `agy models`：Carbon（最强推理，无 xhigh）> Neon（中档，比 Hydrogen 深、比 Carbon 快）> Hydrogen（快/便宜）。具体为 plan / review / research 的 Claude 步 → `gemini-4-carbon-high`；write → `gemini-4-neon-high`；short → `gemini-4-neon-medium`。`ai-run fast` 仍用 `gemini-4-hydrogen-*`（它本来就是便宜的快速档）。stderr 打一行提示，写明实际模型；`log.jsonl` 记 `fallback=agy`、`fallback_from=claude`、`reason=quota`，`model` 为实际 id。fallback 也失败则 exit≠0。`--no-fallback` 或 `AI_RUN_NO_FALLBACK=1` 可关闭。测试可用 `AI_RUN_SIMULATE_CLAUDE_QUOTA=1` 注入周额度报错、跳过真实 Claude 调用。code / build **不** fallback：agy 的文本路径（`--output-format text`）不能代替 Claude Code 的仓库编辑和命令执行。
- **Gemini 只走订阅登录（2026-12-03 08:49）：** 所有 `agy` 子进程都会清掉 `GEMINI_API_KEY`、`GOOGLE_API_KEY`、`GOOGLE_GENAI_API_KEY`、`GOOGLE_GENAI_USE_VERTEXAI`、`GOOGLE_APPLICATION_CREDENTIALS` 等计费相关环境变量，只用 Antigravity 的 Google 订阅 OAuth。`research` 不再调用本机的 `gemini` 二进制（它会读 `GEMINI_API_KEY` 和 `~/.gemini/settings.json` 的 `selectedType: gemini-api-key`，2026-12-03 08:03 因此返回预付费 402）。ai-run 不会写入或传递任何 API key，也不会改 GCP 计费。
- 这不是 write→short→code→fast 那种换 type 重试。调用方的熔断规则不变：这一次 `ai-run` 若最终 exit≠0，仍然立刻停。

Examples:
```
ai-run plan --bot 动画大师 --out storyboard.md < brief.md
ai-run build --bot 动画大师 --effort xhigh < remotion_impl.md
ai-run research --bot 调研助手 --out report.md < brief.md
ai-run code --bot 动画大师 -i ref.png < chart_infographic.md
ai-run review --bot 动画大师 -i frames/sheet.png < checklist.md
echo "把 hello 翻成日语，只输出译文" | ai-run fast --bot 调研助手
ai-run write --bot 代码参谋 --no-fallback < draft.md
```
Exit codes: 0 ok（含 build 超时但有可用部分输出的 soft-ok；也含文本 mode 在 Claude 额度失败后 Gemini 4 fallback 成功）, 2 = use Gemini web（仅 youtube）, 64 bad args, 65 empty prompt, other = tool error (stderr shown). 66 = `-i` image file not found. log.jsonl 里 review 记为 `tool: claude+agy`（或 `claude+agy-failed`）、`model: opus+gemini-4-hydrogen-high`；额度 fallback 成功时为 `tool: agy`、`model` 为 `gemini-4-carbon-high` 或 `gemini-4-neon-high` / `gemini-4-neon-medium`，并带 `fallback=agy`、`fallback_from` / `reason`。
- 视频任务（build）用到 Flow(`gflow`) / Colab(`colab`) 时，prompt 里附 `/home/box/tools/video-clis/CLAUDE_GUIDE.md`；花点数命令只经 `flow-guard`，只用订阅额度。
