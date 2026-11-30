---
name: focus-video
description: >-
  做解说/科普/Shorts 等视频时的总入口：确认页→plan→tokens→Claude Code 调 Blender/Remotion/Unity
  实现→抽帧→跨模型 review→≥2 轮修订后交付。Grok 只分派，不渲染。
---
# 视频工作流（薄入口）
详细规范见 `explainer-video-production` 与 `visual-quality-pipeline`，本文只定路由与门禁。

## 配额（硬约束）
Grok 只分派：收需求、交出确认页、调用 `ai-run`、回传路径与摘要。禁止用 Grok 的 GenerateVideo，禁止在 Grok 对话里写分镜正文、写实现代码或渲染。制作（含 Blender / Remotion / Unity / 配音对齐）一律 `ai-run build`，由 Claude Code 在本机调用已安装工具完成。

## 触发
新视频、改版成片、动画（Remotion / Blender / Unity）、口播视频。静态信息图不走这里（走 focus-code → `code`）。

## 目录
`video/<topic>-YYYY-MM-DD/{brief,plan,tokens.json,script,src,out,review,sources.txt}`

## 步骤与 ai-run type
| 步骤 | type | 后端 |
|---|---|---|
| 确认页 / 分镜 | `plan` | Claude |
| 口播稿 / 字幕 | `write` / `short` | Claude |
| 实现（Claude Code 调 Blender / Remotion / Unity 等） | `build` | Claude |
| 审帧 | `review` | Claude 建 → Codex 审 |
| 素材调研 | `research` / `youtube` | Gemini（按需） |

## 本机工具
- Blender：`blender --background --python <script.py>`（命令 `/home/box/.local/bin/blender`，安装目录 `/home/box/.local/blender`，当前 5.2.4 LTS）。不在 PATH 时不要改走 Grok 渲染。
- Unity：仅当本机已安装且有许可证时，由 Claude Code 调用；未安装则不要安装、不要调用，改用 Blender 或 Remotion。
- Remotion / HTML + Playwright 仍可用于二维讲解。

## Flow / Colab（2026-11-29）
只用订阅额度（Claude / agy / Colab Pro CU / Flow 点数），禁一切按量付费与 `colab pay`。电影感 AI 镜头走 Flow（`gflow`，仅经 `/home/box/tools/video-clis/flow-guard`，且确认页含"镜头数×单价"并获用户批准）；GPU 处理走 `colab`（前后查 `colab usage`，必 `colab stop`）。图表/文字用 Remotion，3D 用 Blender。收尾必须跑 `usage-receipt.sh` 出用量回执。全流程：`/home/box/tools/video-clis/WORKFLOW.md`，工具细则：`/home/box/tools/video-clis/CLAUDE_GUIDE.md`。

## 门禁
1. 新片必须先过确认页，用户确认后再开工。
2. 数字/图表只由代码绘制；先 `tokens.json`。
3. 渲染后抽帧，跨模型 review，≥2 轮可见修订（≤3 为目标）。
4. 交付：成片 ≥1080p、2 张样帧、ffprobe 信息、妥协清单；对话只回路径+摘要。

## 熔断
同任务 ai-run 第一次 exit≠0 立刻停并汇报，不换 type 重试。单 bot 单任务执行，总入口 bot 验收。

## 风格
默认 profile=`plain`。交付前加载并执行 [plain-style](sand-workflow:plain-style) 验收，附 `motion_ledger` 与素材来源表。不通过不交。
