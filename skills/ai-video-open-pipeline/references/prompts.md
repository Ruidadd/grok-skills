# 提示词与模板（ai-video-open-pipeline）

配合 `SKILL.md` 使用。花额度的命令仍须先有用户批准的确认页和 `approval.json`。

## 1. 确认页提纲

```markdown
# 确认页：<片名>

- 时长 / 画幅 / 交付分辨率：
- 有无口播素材：有（路径） / 无，用 media narrate（Kokoro）
- 风格：默认朴素（动效只表达要点、变化或顺序） / 用户要求的其他风格

## 分镜

| 镜号 | 时长 | 画面 | 口播句 | 工具 | 估算额度 |
|---|---|---|---|---|---|
| 01 | 4s | … | … | Remotion / HyperFrames / Blender / media image / gflow t2v / i2v / ffmpeg | 0 或 Flow N 点 / 图片 1 名额 / Colab x CU |

## 预算（不得超过当前余额）

- 当前余额：Flow __ 点，Colab __ CU（查自 `media status`，时间 __ 东京时间）
- Flow 估算：__ 条 × __ 点（模型 omni-1.2-flash，未测组合标「待测」）= __ 点
- media image：__ 张（每日图片额度，占镜头名额，确认页仍列出）
- Colab 估算：__ CU（用途：MusicGen / Real-ESRGAN / 无）
- 免费替代：若取消 Flow，改用 ________

未批准前不花 Flow / Colab。不设单片上限，以本次批准的估算为准，且不超过当时余额。
```

## 2. approval.json

用户批准后由调用方写入，禁止未批准就写 `approved_by_user: true`。数额按确认页批准的估算填。

```json
{
  "approved_by_user": true,
  "approved_at": "2026-12-05T12:00:00+09:00",
  "page": "video/<topic>/confirm.md",
  "max_shots": 6,
  "max_credits_total": 60,
  "max_credits_per_clip": 10,
  "used_shots": 0,
  "used_credits_cap": 0
}
```

## 3. 口播稿

每行一句，一句一个画面动作。不要在稿里写镜头指令。

```text
先把结论说清楚：<一句话>.
接着给出证据：<具体数字或来源>.
最后告诉观众下一步是什么.
```

Kokoro 默认即可。长稿用 `--file`，不要把整篇糊进命令行。

## 4. Flow 镜头（t2v / i2v）

只写可见的内容、运动和约束。英文提示。不要点名已下线的模型，不要要求文字、水印、logo。

文生视频：

```text
A single continuous shot, <subject and setting>, <camera distance>,
<one clear motion>, natural lighting, photoreal, no text, no logo, no watermark,
no subtitles. Duration should feel like one beat, not a montage.
```

图生视频（静帧已确认后）：

```text
Keep the same composition and style as the reference image.
Motion: <one action, e.g. paper cutouts slide in one by one and snap into place>.
No camera zoom, no cut, no new objects, no typography, no logo, no watermark.
```

命令形态：

```bash
# 探价（不扣点）
gflow video t2v "<prompt>" --model omni-1.2-flash --aspect 16:9 --duration 4 --max-credits 0

# 批准后
/home/box/tools/video-clis/flow-guard "$D/approval.json" -- \
  gflow video t2v "<prompt>" --model omni-1.2-flash --aspect 16:9 --duration 4 \
  --out-file "$D/flow/shotNN.mp4"
```

竖屏把 `--aspect` 改成 `9:16`。横屏必须显式写 `16:9`（gflow 默认是 9:16）。

## 5. media image 静帧

朴素、可核实的画面（默认）：

```text
A clean, documentary-style still of <subject>, flat even lighting,
plain background, no decorative typography, no logo, no watermark,
no fake UI, no poster layout. Aspect as requested.
```

命令：

```bash
media image "<prompt>" --approval "$D/approval.json" --out-dir "$D/stills" --aspect 16:9 --model nano2
```

## 6. 纸拼贴 B-roll（仅当用户明确要求）

改编自 gbro-collage-broll 的三闸门，但改走本机订阅路径，**禁止** `GEMINI_API_KEY` / `gemini-omni-flash-preview` / Codex `image_gen`。

### Gate 1 — 只交隐喻，不生图不生视频

对每一句口播输出：

```text
1. 核心意思：
   情绪：
   一句话视觉命题：
   关键物件（3–6 个）：
   底色与点色：
   组装顺序（先结构，再主体，最后结果）：
```

停下，等用户说「可以 / 通过」或给出修改。

色彩只作参考，不要为了炫而炫：焦橙=时间/劳动；芥末黄=工具/警示；墨绿=认知；深紫=规范；青绿=协作。默认仍应克制。

### Gate 2 — 静帧

隐喻通过后，用下面的提示走 `media image`（画幅按成片，常见 9:16）。把静帧做成 contact sheet 再交给用户，仍不生成视频。

```text
Finished editorial paper-collage still. Flat <color> paper field <hex>
with subtle uncoated paper fiber. Black-and-white halftone photographic
cut-outs mixed with a few <accent> cardstock pieces. Crisp cut edges,
thin cream keylines, soft paper shadows. Express this idea: <一句话视觉命题>.
Elements: <3–6 objects, named>. No typography, no readable letters or
numerals, no logo, no watermark, no UI, no subtitles, no glossy 3D,
no photoreal environment. Square-on, complete composition.
```

### Gate 3 — 视频

静帧通过后：

```bash
/home/box/tools/video-clis/flow-guard "$D/approval.json" -- \
  gflow video i2v "$D/stills/collage-NN.png" \
  "Assemble from an almost empty flat color field. Cut-out paper pieces slide in one by one in this order: <order>, then snap into place and hold the completed collage. Stop-motion paper feel. No zoom, no cuts, no typography, no logo." \
  --model omni-1.2-flash --aspect 9:16 --duration 5 \
  --out-file "$D/flow/collage-NN.mp4"
```

质检：首帧接近空场（边缘略露出纸片可接受）；中段是逐件进入而不是整体淡入；尾帧与确认静帧一致；无假字。不过则同一镜只重跑 1 次。

## 7. 质检提问（给 agy 看视频或抽帧）

硬伤（是/否 + 时间点）：

```text
Is there a black frame, clipped caption, fake UI, decorative motion that hides the point,
or more than 0.1s drift between audio and video? If yes, give the timestamp.
```

两两对比（同一问题左右交换再问一次，两次同胜才采纳新版）：

```text
Here are two cuts of the same video, A and B. Which one is clearer and more useful
to a viewer, and why? Judge only visible change, pacing, and whether motion serves
the point. Do not give a numeric score.
```
