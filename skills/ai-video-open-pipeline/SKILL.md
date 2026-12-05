---
name: ai-video-open-pipeline
description: >-
  End-to-end AI video pipeline on this box (talking-head / 口播精剪, product demo,
  explainer, or storyboard-to-final-cut) using local media, gflow, Remotion,
  HyperFrames and Colab under subscription-only budget rules. Use when asked
  to make a complete AI video, 一条龙出成片, 口播管线, 网感精剪, or to apply the
  Antigravity / Gemini open video toolkit. Do not use for a single still, a
  standalone chart, or a Remotion-only short with no voice or AI footage.
---

# ai-video-open-pipeline

把 [阿阳的开源工具汇总帖](https://x.com/2363yzzy/status/2128993502004703563) 里「从零散动效到一条龙出成片」的方法，接到这台机器已有的命令上。不要另装帖子里的 16 个仓库；工具表见 `/home/box/tools/video-clis/MEDIA.md`，预算细则见 `CLAUDE_GUIDE.md` 与 `WORKFLOW.md`。提示词模板见 [references/prompts.md](references/prompts.md)。

本 skill 给 Antigravity（`agy`）和 Claude Code 直接执行。先读 `media-clis` / MEDIA.md，再按下面的步骤做。

## 硬性规则

1. **只用订阅额度**：Claude、Gemini/agy（订阅登录）、Colab Pro 计算单元、Flow 月度点数。禁止按量付费 API、带计费的 API key、Vertex/GCP 计费、`colab pay`、ElevenLabs、Lyria、Gemini API TTS。会额外扣钱的步骤删掉，改走免费路线。
2. **先确认页，再花钱**。动用 Flow 点数或 Colab CU 之前，必须写出确认页：成片规格、分镜表（每镜用什么工具）、Flow 积分估算、Colab CU 估算。用户批准后才能花；不设每个视频的上限，但不得超过当时余额（`media status` 或 `gflow credits list --json` + `colab usage`）。未批准前不得自己写 `approved_by_user: true`。花 Flow 的命令必须经 `/home/box/tools/video-clis/flow-guard`。
3. **失败与中止**：同一步骤失败可自动续跑 1 次；连续失败 2 次就停下问用户。额度用完，或遇到 WAF / unusual activity / 认证错误 / recaptcha，立刻停、不重试，汇报。
4. **默认朴素风格**：少装饰；动效只用来表达要点、变化或顺序。不默认配乐。禁止堆弹簧特效、假界面、假字幕墙。用户明确要求「网感 / 杂志拼贴 / 宣传片」时再加强视觉，但仍走本机命令和审批。
5. **做完必报用量**：每个工具估算用了多少额度，以及剩余余额。用 `/home/box/tools/video-clis/usage-receipt.sh`。Colab 用完必须 `colab stop`（优先 `colab run`，它会自动释放）。
6. **禁止**：`gflow video chain|movie`、`--tool/-t`（需付费 LLM key）、4K/2K 放大、`--count >1`（除非确认页写明）、Grok GenerateVideo、直接调用计费的 `GEMINI_API_KEY` 视频/音乐接口。默认视频模型只许 `omni-1.2-flash`（`omni-flash` / `veo-fast` / `veo-quality` 已于 2026-12-05 下线）。

## 步骤

工作目录：`D=video/<topic>-$(date +%F)`，建 `$D/{src,out,review,flow,stills,audio,sheets,research}`。

### 0. 开工快照

```bash
mkdir -p "$D"/{src,out,review,flow,stills,audio,sheets,research}
/home/box/tools/video-clis/usage-receipt.sh snapshot "$D/usage_start.json"
media status
```

记下 Flow 点数和 Colab CU 余额，后面估算不得超过这个数。

### 1. 文案与分镜

写 `$D/brief.md`（选题、受众、长度、画幅 16:9 或 9:16、是否有口播素材）。再写 `$D/storyboard.md`：逐镜列出时长、画面、口播句、工具（见下方路由表）。口播稿按句切开，方便对齐字幕。

长于 60 秒的片子，先用开头 20–30 秒跑通一条样片，方向对了再做全片。

口播画面调度（来自 SeeCut 的可用原则，不装 SeeCut 本身）：
- 这句是「对你说」（观点、信任）→ 说话人可出镜。
- 这句是「给你看」（证据、操作、数据）→ 人像缩到角落或隐去，把画面让给真实证据。
- 口播提到的产品、网页、数据，优先用真实截图或用户素材，禁止画假 UI、假代码窗去填画面。

### 2. 确认页（唯一放行点）

把确认页写到 `$D/confirm.md`，必须包含：

- 成片规格（时长、画幅、分辨率，默认 ≥1080p 交付）
- 分镜表：每镜时长、工具（Remotion / HyperFrames / Blender / Flow / 本地 ffmpeg / Colab）
- Flow 估算 = 镜头数 × 单价（默认 `omni-1.2-flash`；文档观察 360p/4s 约 4 点/条，本账号未测组合写「待测」并给估算）。`media image` 走每日图片额度、占 1 个镜头名额，确认页也要写上。
- Colab CU 估算（MusicGen-small 约 0.043 CU / 30s 冷启动，同会话追加约 0.016 CU / 30s；超分另估）。能在本机 CPU/ffmpeg 解决的不要上 Colab。GPU 默认 T4，不要因为帖子写了 L4/A100 就升级。
- 免费替代方案（例如把 Flow 镜头改成 Remotion/真实截图）

把确认页交给用户。**未批准不得进入第 3 步以后会花钱的命令。** 批准后由调用方写入 `$D/approval.json`（模板见 prompts.md），`max_credits_total` / `max_shots` 按批准的估算填。

### 3. 口播与时间轴

有用户提供的口播录像：放进 `$D/src/`，跳过配音。没有录像、需要旁白：

```bash
# 默认：Kokoro 离线，0 成本，不联网
media narrate --file "$D/script.txt" --out "$D/audio/narration.wav"
# 备选音色（文本会发给微软，仍免费）
# media narrate --file "$D/script.txt" --engine edge --voice zh-CN-YunxiNeural --out "$D/audio/narration.mp3"
```

词级时间轴（口播卡点、字幕对齐），本机 CPU，0 额度：

```bash
fw-transcribe "$D/audio/narration.wav" --lang zh --out "$D/audio/transcript"
# 或对用户口播录像：fw-transcribe "$D/src/talking-head.mp4" --lang zh --out "$D/audio/transcript"
```

不要用 HeyGen 内置配音，也不要走豆包 / ElevenLabs / Gemini API TTS。

### 4. 按镜出画面

| 镜头类型 | 本机命令 |
|---|---|
| 图表、文字、数据、流程、字幕卡 | Remotion 模板库 `/workspace/video/remotion-template-library`（写 `video.json`，`npx remotion render src/index.ts FromJson $D/out/segment.mp4 --props=...`）。禁止在该仓库里直接调 gflow/colab。 |
| 产品发布/宣传片镜头编排 | 已安装的 HyperFrames（`hyperframes`，设 `DO_NOT_TRACK=1 HYPERFRAMES_NO_TELEMETRY=1`，不要 share/publish）。可参考 HeyGen 开源的 HyperFrames Launches 镜头结构，但在本机渲染。 |
| 3D 结构、物体、场景 | Blender：`blender --background --python x.py`（CPU，免费） |
| AI 实景/气氛/人物空镜 | `flow-guard` + `gflow video t2v`，模型 `omni-1.2-flash` |
| 图生视频、参考图 | `gflow video i2v 图.png "..."` 或 `r2v --ref a.png`（同样走 flow-guard；omni 参考图 ≤7） |
| AI 静帧 | `media image "<prompt>" --approval $D/approval.json --out-dir $D/stills [--aspect 16:9 --model nano2]` |
| 用户明确要纸拼贴 B-roll | 走 prompts.md 里的三闸门：先只交视觉隐喻，用户确认后再 `media image`，静帧再确认后才 `gflow video i2v`。不要用原 skill 的 `GEMINI_API_KEY`。 |
| 去静音、切镜头、拼接、烧字幕、混音 | `auto-editor`、`scenedetect`、`ffmpeg`、`gflow video assemble` / `captions`（均本地，0 点数） |

Flow 出片示例：

```bash
/home/box/tools/video-clis/flow-guard "$D/approval.json" -- \
  gflow video t2v "<英文镜头提示>" --model omni-1.2-flash --aspect 16:9 --duration 4 \
  --out-file "$D/flow/shot03.mp4"
```

同一 Flow 镜头最多重生成 1 次，且须在批准预算内。先预览 1 条，满意再继续。单条探价用 `--max-credits 0`（不扣点）。

### 5. 合成

优先用 Remotion 把 Flow 片段、动画、口播、字幕合成到 `$D/out/final.mp4`（≥1080p）。备选：`gflow video assemble` + ffmpeg。字幕用词级时间轴烧上，或 Remotion caption。默认无 BGM。

用户要配乐时，先打印估价，确认后再花 CU：

```bash
media music --engine colab-musicgen --out "$D/audio/music.wav" --duration 12
# 用户同意后再加 --approve；用完确认 colab 已 stop。硬上限 1 CU（防会话卡住，不是单片预算）。
```

需要放大时：Flow 1080p 下载仍走 flow-guard；更高清用 Colab Real-ESRGAN（确认页已批 CU，默认 T4，`colab usage` → `colab run --gpu T4 job.py` → `colab stop` → `colab usage`）。不要 4K/2K。

### 6. 质检（最多 3 版）

抽帧做联系表：`$D/sheets/sheet.png`（开头/中段/结尾，口播片还要并排核对口型）。

- 先过硬伤：黑帧、字幕溢出、音画时长差 ≥0.1s、假 UI、装饰性动效喧宾夺主。
- 再和上一版做两两对比（不要打绝对分）：交换左右各看一次，两次都更好才采纳新版。每版必须有肉眼可见的改动。比不过上一版、或只剩小修，就停下来交付。
- `agy` 可以直接看短视频或抽帧；不要只靠文字描述。

失败规则见上文：自动续跑 1 次，连败 2 次问用户；额度用完或 WAF/认证/recaptcha 立刻停。

### 7. 交付与用量回执

对话里只回：`final.mp4` 路径、2 张样帧、`ffprobe` 信息、妥协清单、素材来源。然后：

```bash
/home/box/tools/video-clis/usage-receipt.sh report "$D/usage_start.json" | tee "$D/usage_receipt.txt"
colab sessions   # 若还有会话，colab stop -s NAME
media status
```

回执须写清：Flow 点数起止与剩余、Colab CU 起止与剩余、哪些镜头用了 `media image` / `gflow` / `media music`、估算用量。把回执附在交付消息里。

## 不采用

帖子里有、但本机不做或违反硬规则的部分：

| 帖子项 | 原因 | 本机替代 |
|---|---|---|
| SeeCut 全套安装，以及 HeyGen 数字人、豆包配音 | SeeCut 只在 macOS 实测；数字人/豆包是按量付费 API，违反「只用订阅额度」。不在出片过程中新装这个 skill。 | 用户提供真人口播，或跳过出镜、用 `media narrate`（Kokoro/Edge）+ Remotion/HyperFrames。其「真证据、对人说/给看、两两质检、先样片」原则已写进上面的步骤。 |
| pyJianYingDraft、Editroom、剪映/CapCut 草稿 | 未安装，也不是本机交付路径。 | Remotion / ffmpeg / HyperFrames 出成片；需要分层时在工程目录留可改的源文件，而不是导剪映。 |
| gbro-collage-broll 原版脚本 | 依赖 Codex `image_gen` 和按量计费的 `GEMINI_API_KEY` + `gemini-omni-flash-preview`（该模型已下线/属计费路径）。 | 用户要拼贴风时，用同一套三闸门，改走 `media image` + `gflow video i2v`（`omni-1.2-flash`，经 flow-guard，先审批）。模板在 prompts.md。 |
| Theatre.js、Magic UI、GSAP、Motion Canvas、Manim、Vibe Motion Skills 作为新引擎 | 未安装；与已有 Remotion / HyperFrames / Blender 重复。禁止为单次任务临时再装一套引擎。 | 图表/数据/文字走 Remotion 模板库；产品演示走 HyperFrames；3D 走 Blender。单点动效（数字、时间轴、地图）优先用模板库已有模板。 |
| 用 Colab「会员白送的 L4/A100」跑重活、或 `colab pay` | 不得按量加买；未批准不得开 GPU；不要默认升级到更贵的 GPU。 | 先本机；必须上云时在确认页写 CU 估算，默认 T4，用完 `colab stop`。 |
| Flow「免费超分」到 2K/4K | 4K/2K 禁止（花点数且可能需 Ultra）。 | 1080p 下载仍走 flow-guard；再高用已批准的 Colab Real-ESRGAN。 |
| 默认「网感」堆特效、弹字、音效墙 | 与朴素风格默认冲突。 | 动效只服务要点/变化/顺序；配乐和花哨 B-roll 仅在用户明确要求时做。 |

## 本机已有、对得上帖子的工具

- `media`：`status` / `image` / `narrate` / `music`
- `gflow`（经 `flow-guard`）：`video t2v|i2v|r2v|assemble|captions|transcribe`
- `colab`：仅审批后的 MusicGen 或超分
- Remotion 模板库、官方 remotion-* skills（`~/.claude/skills/remotion-*`）
- HyperFrames、`fw-transcribe`（Faster-Whisper）、`auto-editor`、`scenedetect`、ffmpeg、Blender
