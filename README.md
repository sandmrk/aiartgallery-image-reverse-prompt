# aiartgallery-image-reverse-prompt

![AI Art Gallery — image-reverse-prompt](assets/banner.svg)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/sandmrk/aiartgallery-image-reverse-prompt)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/releases)
[![Skill](https://img.shields.io/badge/Format-Agent%20Skill-blue)](#quick-start)
[![Stars](https://img.shields.io/github/stars/sandmrk/aiartgallery-image-reverse-prompt?style=social)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/stargazers)

![Cat-ear moon portrait: original, full prompt, recreation](docs/showcase_cat_moon_triptych.png)

*The field case behind v3.1.0. Two recreations in one day, six rounds each, and the same classes of error kept recurring until they were codified into §1.34. The first case was read as photorealistic photography when it was dreamy fantasy CG — wet, sharp and mature where the original was milky and youthful — and the whole run had to be re-derived once the medium was named correctly. Then the bloom that belonged to the background was allowed over the faces, and sharpness had to be zoned: faces, eyes, lashes and ornaments razor sharp, softness kept to water and backdrop. This case added the color lesson. The original is neutral lilac-silver — channel means R154/G135/B153, red and blue nearly equal, saturation 46.9 — with warm porcelain skin. Correcting by feel pushed it red and rich in one round, then overcorrected blue and cold in the next; only after reading the channel composition and writing neutral color temperature with warm porcelain skin as separate facts did every gate pass at once: mean 150.2 against 142.9, median within 0.7, R/B 1.066 against 1.012, skin samples nearly identical. The right panel is that run, raw and unedited, from the full prompt in the middle panel. What it still misses: the frame runs half a stop bright, and the star brooch sits slightly lower than the original's.*

![Gold-mask portrait: original (cropped extraction) vs the final recreation](docs/showcase_gold_mask_duo.png)

*The field case behind v2.6.0. A wallpaper-aspect portrait buried in gold — a filigree half-mask, a miniature palace on the crown, a phoenix, kingfisher featherwork, a fingertip resting under the lip — whose global color is an area-weighted sum, and that is exactly how the first four runs failed it: every version matched the structure and missed the grade, because the prompt argued about red with adjectives while the generated frame quietly grew more red area (peonies and pink smoke spreading past their borders) and the model's own bias for dark opulent portraits pushed black and red further still. The case was codified into §1.26: audit the color-area shares, not just the palette; spend the prompt's words on area allocation — which zones the red may occupy, which zones stay dark, which stay luminous; and pre-compensate the model's measured bias in the opposite direction before the first run, not after the fourth. The first run under the new protocol (v5) landed the closest global grade of the case in one shot. The owner then caught what the gates had not: two runs had silently come back at 2:3 instead of the original's wallpaper aspect, and the skin — porcelain-cool in the original — was warm in every version, a miss the global numbers had diluted away under black silk and gold. The right panel is the corrective run, v6, raw and unedited: the aspect is the original's again, the global red-blue ratio sits on the original's value, and the skin is lit under its own neutral light, shielded from the amber grade. What it still misses is reported the same way: locally the skin remains warmer than the original's porcelain, the overall saturation runs low, and the mask's cheek filigree picked up a red backing the original does not have. Canvas dimensions and local skin sampling are acceptance items now — because this case proved a global pass can hide both.*

![Blue-butterfly scabbard portrait: original vs the chosen final recreation, v13](docs/showcase_blue_butterfly_duo.png)

*The field case behind v2.1.0, v2.2.0 and the mannequin protocol. A near-black night portrait whose design lives in its coverage boundaries — bare shoulders, a deep V under glitter gauze, a high slit — and in small silverwork that a full-frame read gets wrong: three necklace layers read as two, a scabbard covered in silver relief read as three plain bands, a waist pendant missed entirely, decorative under-eye lines read as tears. The early rounds landed the disciplines this skill now runs on: the grey mannequin must carry the clothing map (§1.23.7), ornaments are audited per item from 2× crops (§1.6.10), and the exposure target sits one stop above the measured original while the near-black share stays anchored to it (§1.5.6). Three rounds of local patching then traded errors back and forth until the owner ordered the whole case re-derived in one full pass; the re-derivation exposed the mannequin itself as the residual error — zones drawn from a silhouette impression, hand-guessed joints, a solid-oval headdress twice the real band's area — and the case was codified into a construction protocol (§1.24: measured skeleton first, every zone fitted along the bone lines, a pre-generation acceptance before the mannequin may be used). Its first run, v12, solved the geometry and was chosen as the final of that round. The right panel is the case re-run once more under v2.7.0, whose four audit tables this image helped provoke: a landmark coordinate table with relational constraints, a per-material optical behavior table, a per-case sacrifice ladder, and a post-production target register. Every relational lock landed — the raised hand clearly above the eyes, pommel level with the crown top, the lower hand flat on the sheath with the forearm near horizontal — and the night finally held: the near-black share came back inside its anchor for the first time in this case's history, where v12 had washed it out by twenty-two points. What it still misses is reported the same way: the backend snapped the canvas to 0.563 against the original's 0.479, so the frame is less elongated than the original; the chest cluster spreads into two silver sprays instead of the original's two flowers stacked on the center line, and the long waist pendant did not appear. The owner chose this run as the final anyway — content and grade over canvas — and the gate that caught the aspect is now the first step of acceptance (§2.5), so the miss is on the record rather than under it.*

![Original → reverse-engineered prompt → recreated from text alone](docs/showcase_triptych.png)

*One photo in, one prompt out — and the photo again, from text alone. The right panel is the raw, unedited output of the extracted prompt (excerpts shown, 4,994 chars in full, re-extracted with the current skill v1.5.2): no reference image fed to the model, no retouching, no color matching.*

![Dunhuang apsara: original vs the chosen final](docs/showcase_dunhuang_duo.png)

*The same skill, run as a self-scoring iteration loop on a Dunhuang apsara (65 → 90 points). The final beside the original is R16: after the loop, a gaze misread was caught and corrected — she looks back at the viewer through half-lowered lids — and the prompt was re-derived with the winning round's full method, keeping its light. The gates are alarms, not the verdict (§2.5).*

![Magenta fur portrait: original vs the final recreation](docs/showcase_magenta_duo.png)

*The field case behind v1.6.2–v1.6.3. The first run under the new skill passed every quantitative gate — and the owner still caught five misses the gates could not see: cool porcelain skin lost to color contamination, a shallow head turn, a sculpted nose, an over-washed makeup layer, oversized hair mass. Three acceptance gates were added on the spot (local skin sampling, hair-mass share, nose relative scale) and the prompt was re-run with ten declared changes; a free color match then pushed the frame red inside the gate and had to be re-aimed by direction, not by numbers. The owner still was not done: the earring had shrunk to a quarter of its area and lost its sparkle, so a third run rewrote it with a relative-size anchor — nearly as tall as the earlobe is long — and landed it at exactly the original's height share, star flare included. The final above is that third run, raw and unedited, chosen over the color-matched version. Hair mass remains slightly heavy; it is left visible here on purpose.*

**Turn any reference image into a production-ready generation prompt — measured, not guessed.**

Give your AI agent one reference image. It returns a complete, copy-paste-ready prompt that *restores* the original: composition geometry, pose anatomy, styling, light & color structure, material rendering logic, depth & atmosphere — extracted layer by layer, audited item by item, and written in the natural language image models actually respond to.

> Reverse engineering is **restoration**. The goal is not to "describe" a picture — it is to rebuild it.

[中文说明 ↓](#中文说明)

---

## Why this skill exists

Most "image to prompt" tools caption what they see. The result looks vaguely similar and fails on everything that made the original work: the exact light, the proportions, the one prop that must not multiply, the shadow shape that betrays the light source.

This skill was built the other way around — as a **forensic workflow** hardened over hundreds of real recreations:

- **Measure first.** Every key subject gets a bounding box and a relative-scale lock. Proportions come from neutral frames, never from bent, mid-motion poses.
- **Light before content.** A dedicated lighting protocol reads the highlight map of key lit areas before a single style word is written.
- **Count, don't adjective.** Props, background elements and shadows are written as exact counts and shapes — models multiply whatever you leave vague.
- **Style is an asset.** For series work, style is extracted once into a Style DNA record (palette, light, texture, forbidden colors, a ~40-character style seed) and reused, so a series doesn't drift image by image.
- **Verify or it didn't happen.** Generated results are compared layer by layer against the original; the five non-negotiable style features are checked first.

Every rule in this repository exists because something once went wrong without it.

## Features

| Module | What it does |
|---|---|
| **Six-layer extraction** | Geometry → pose anatomy → styling → light & color → material rendering → depth & air |
| **Five-dimension character audit** | Action / facial physiology / bearing / gaze (its own dimension) / emotion — with evidence rules (no visible tear, no "crying") |
| **Lighting protocol** | Highlight-map reading, whole-frame tonality first, shadow shape as the light source's signature |
| **Structure control** | Element count locks, hair-flow mapping, occlusion assignment, definition by negation, anti-default-face |
| **Style DNA protocol** | Series style archive, forbidden-color list, 40-char style seed, five non-negotiable features check |
| **mode-91 output format** | Compact bracket format, ≤3000 characters, natural wording — measurements stay inside the workflow, never leak into the prompt as coordinates |
| **Front-loaded constraints** | Composition lock → static lock (background / prop counts / shadow shape) → subject & texture. Constraints buried at the end are treated as footnotes |
| **Reference banks** | Numbered pose & composition bank, dynasty lighting bank (Tang / Song / Qin light character), portrait checklist, dynasty style guide |

## Quick start

**Claude Code / agent skills**

```bash
git clone https://github.com/sandmrk/aiartgallery-image-reverse-prompt.git ~/.claude/skills/aiartgallery-image-reverse-prompt
```

Then give the agent a reference image and ask for a recreation prompt.

**Any other agent or chat model**

Attach `SKILL.md` (plus the files under `references/` it points to) as context, then send your reference image.

`SKILL.md` is in Chinese (the language the method was debugged in). The complete method in English: [`docs/method-overview.md`](docs/method-overview.md).

**Output** — one code block, ready to paste into GPT Image / your generator of choice:

1. The full prompt (bracket format, English, natural wording)
2. A one-line Negative
3. A Signature line (optional watermark spec — replace with your own or delete)

See [`examples/`](examples/) for a complete worked example.

## Repository structure

```
SKILL.md                          The skill itself: full workflow & every rule
references/
  bracket-format-mode91.md        Output format spec (compact bracket体, mode-91)
  portrait-craft-checklist.md     Portrait writing & acceptance checklist
  china-dynasty-style-guide.md    Dynasty styling guide (date the era before you write)
  recreation-meta-prompt.md       Recreation meta-prompt
  mj-tone-preset.md               MJ tone presets
  pose-composition-bank.md        Pose & composition bank (numbered, CN/EN)
  dynasty-light-bank.md           Dynasty lighting & rendering bank
  absorbed-*.md                   Absorption records: what was learned from other
                                  methods, what was taken, what was rejected and why
examples/
  night-market-swordswoman.md     A complete worked example
docs/
  method-overview.md              The complete method in English
```

## Method at a glance

```
reference image
   │
   ├─ 0. Visual core sentence — what makes this image itself
   ├─ 1. Element audit (nothing enters the prompt unaudited)
   ├─ 2. Five-dimension character audit (if a person is present)
   ├─ 3. Six-layer extraction (geometry → depth & air)
   ├─ 4. Lighting protocol + Style DNA (series work)
   ├─ 5. Prompt writing — constraints front-loaded, natural wording
   └─ 6. Reverse verification — layer-by-layer comparison after generation
```

## 中文说明

**AI art gallery | @sandmrk** 的图片反推提示词技能，公开版。

给你的 AI 一张参考图，它返回一份能直接粘贴去生图的完整提示词——逐层量过、逐项审过、按图像模型真正吃的那套语言写成，把原图**还原**出来。

> 复刻就是**还原**。目标不是「描述」一张图，而是把它重建出来。

### 为什么做这个

大多数「图转提示词」工具只是给图配文字说明。结果乍看相似，却丢了让原图成立的一切：那道光、那个比例、那件绝不能变多的道具、那个能出卖光源的投影形状。

这个技能是反着来的——一套在几百次真实复刻里磨出来的**取证式工作流**：

- **先量后写。** 每个关键主体都有边界框和相对尺度锁；比例只取中性站立帧，绝不用弯腰、动作中的姿势帧量体型。
- **光在内容之前。** 专门的光影协议：写任何风格词之前，先把关键受光区的高光图读完。
- **数清楚，别用形容词。** 道具、背景元素、投影一律写确数与确形——留给模型自由发挥的，它一定给你翻倍。
- **风格是资产。** 系列图把风格单独抽成风格 DNA 存档（色板、光、质感、禁用色、约 40 字风格种子）跨图复用，一组图不会越做越飘。
- **不验不算完。** 生成结果与原图逐层比对，五个不可协商特征先过表，再谈细节。

本仓库的每一条纪律，都来自一次真实的翻车。

### 功能一览

| 模块 | 做什么 |
|---|---|
| **六层结构提取** | 几何 → 姿态解剖 → 造型 → 光色结构 → 材质渲染 → 景深空气 |
| **人物五维审计** | 动作 / 表情生理 / 神态 / 眼神（独立成维）/ 情绪——带证据规则（没有可见的泪，就不许写哭） |
| **光影复刻协议** | 高光图读法、先定全图调性、投影形态＝光源签名 |
| **结构控制协议** | 元素计数锁、发丝走向图、遮挡分工、否定式定义、反默认脸 |
| **风格 DNA 协议** | 系列风格存档、禁用色清单、40 字风格种子、五项不可协商特征验收 |
| **mode-91 输出格式** | 紧凑括号体、≤3000 字符、自然文风——量测只留在流程内部，绝不以坐标形式漏进提示词 |
| **约束前置** | 构图锁 → 静态锁（背景材质与数量、道具定数、投影形态）→ 主体与质感；约束写在后半段等于写进脚注 |
| **参考词库** | 编号姿态构图库、朝代光照库（唐/宋/秦光气质）、人像工艺检查表、朝代造型指南 |

### 快速开始

**Claude Code / Agent 技能**

```bash
git clone https://github.com/sandmrk/aiartgallery-image-reverse-prompt.git ~/.claude/skills/aiartgallery-image-reverse-prompt
```

然后给 Agent 一张参考图，让它出复刻提示词即可。

**其他 Agent 或聊天模型**

把 `SKILL.md`（连同它指向的 `references/` 文件）作为上下文喂给模型，再发参考图。英文全方法见 [`docs/method-overview.md`](docs/method-overview.md)。

**产出**——一个代码块，直接粘进 GPT Image 或你用的生图端：

1. 完整提示词（括号体、英文、自然文风）
2. 一行 Negative
3. 一行 Signature（可选水印规格，换成你自己的或整行删掉）

完整范例见 [`examples/`](examples/)。

### 仓库结构

```
SKILL.md                          技能本体：全流程与全部纪律
references/
  bracket-format-mode91.md        输出格式规范（紧凑括号体 mode-91）
  portrait-craft-checklist.md     人像写词与验收检查表
  china-dynasty-style-guide.md    朝代造型指南（先断代、再落笔）
  recreation-meta-prompt.md       复刻元提示词
  mj-tone-preset.md               MJ 基调预设
  pose-composition-bank.md        姿态构图词库（编号、中英对照）
  dynasty-light-bank.md           朝代光照与渲染词库
  absorbed-*.md                   吸收记录：从其他方法里学了什么、收了什么、
                                  拒了什么、为什么
examples/
  night-market-swordswoman.md     一份完整范例
docs/
  method-overview.md              英文版全方法
```

### 方法一览

```
参考图
   │
   ├─ 0. 视觉核心句——这张图之所以是它自己的那个组合
   ├─ 1. 元素审计（没审过的元素不许进词）
   ├─ 2. 人物五维审计（有人物时）
   ├─ 3. 六层提取（几何 → 景深空气）
   ├─ 4. 光影协议 + 风格 DNA（系列图）
   ├─ 5. 写词——约束前置、自然文风
   └─ 6. 反向验收——生成后逐层比对
```

### 参与贡献

欢迎 Issue 和 PR——尤其欢迎新的翻车案例。哪条纪律在你手上失效了，就按 failure-case 模板开 Issue：参考图描述、产出的提示词、错在哪一层。这个技能就是靠翻车案例长大的。

### 许可证

[MIT](LICENSE)——随便用、随便改、随便发。署名感谢，但不强制。

### 署名

由 **AI art gallery | @sandmrk** 制作与维护，源自画廊每日复刻背后的生产工作流。

### 来源致谢

本技能是自研体系，同时靠学习他人长大：历次吸收的方法来源（LunarXuan、liangdabiao、luozhilzh、Zemon-tech、Murkhvail_I、AZURE ORNAMENT 反推词作者、X 复刻挑战冠军词作者等）逐条列在英文版 [Sources & acknowledgements](#sources--acknowledgements) 与各 `references/absorbed-*.md` 记录里——收了什么、拒了什么、为什么，都写明了。吸收只取方法、用本技能自己的话重写并经本机实证，不复制任何来源的代码与词面文本。

## Contributing

Issues and pull requests are welcome — especially new failure cases. If a rule failed you, open an issue with the reference image description, the prompt, and what went wrong; failure cases are how this skill grows.

## License

[MIT](LICENSE) — use it, fork it, ship it. Attribution appreciated, not required.

## Credits

Built and maintained by **AI art gallery | @sandmrk**, from the production workflow behind the gallery's daily recreations.

### Sources & acknowledgements

This skill is an original system, and it also grows by studying other people's work. Every absorbed method is credited below and recorded in detail in the matching `references/absorbed-*.md` file (what was taken, what was rejected, and why). Absorption is at the **method level only** — ideas re-implemented in this skill's own words and validated on local jobs; no code or prompt text is copied from the sources.

- **[LunarXuan/image-prompt-reverse](https://github.com/LunarXuan/image-prompt-reverse)** (GPL-3.0) — medium×purpose routing, 3–5 anchors front-loaded, medium-paired negatives (2026-11); the iteration revision mode behind §1.22's freeze protocol (v1.6.0).
- **ChatGPT's review of the magenta-fur case** (owner-supplied, 2026-12-07) — two increments taken in v1.6.5: fiber organization for pile materials (§1.12) and directional hair specular bands (§1.6). The rest of that review was triaged and declined with reasons (duplicates of existing machinery, claims contradicted by the case's own run record, and routes conflicting with standing owner decisions); full triage in `references/absorbed-chatgpt-magenta-20261207.md`.
- **cgfan's full queue prompts** (Prompt Hub author, via the workshop, 2026-12-07) — six increments taken in v1.6.8: the expression micro-leak slot, spatial-layer registration (foreground / top frame / suspended media), per-material light-response sentences, light-source hex registration, and the consistent-repetition correction. His fixed template values and persona anchor were not taken; study notes in `references/absorbed-cgfan-20261207.md`.
- **[liangdabiao/image-prompt-studio](https://github.com/liangdabiao/image-prompt-studio)** — field-level prompt diffing and the freeze-rate report behind §1.22 (v1.6.0).
- **[luozhilzh/image-prompt-reverse](https://github.com/luozhilzh/image-prompt-reverse)** (MIT) — the palette control card: core colors are constraints, never picture content (§2.5 palette keep-out check, v1.6.0).
- **[Zemon-tech/contentCreationAgent](https://github.com/zemon-tech/contentcreationagent)** (`image-style-reverse-engineer`) — the Kelvin color-temperature audit field (§2.5, v1.6.0).
- **[devanshug2307/Awesome-Nano-Banana-Prompts](https://github.com/devanshug2307/Awesome-Nano-Banana-Prompts)** and the GenAI-Bench compositionality taxonomy — per-subject registration blocks (§1.6.9, v1.6.0).
- **[linzhiqiu/t2v_metrics](https://github.com/linzhiqiu/t2v_metrics)** (VQAScore) and the DSG question-dependency method — the acceptance question order in §2.5 (v1.6.0).
- **[chaofengc/IQA-PyTorch](https://github.com/chaofengc/IQA-PyTorch)**, **[image-evaluator](https://pypi.org/project/image-evaluator/)**, **[IDEA-Research/GroundingDINO](https://github.com/IDEA-Research/GroundingDINO)** — named (not yet installed) as the designated metric toolchain in §2.5 (v1.6.0).
- **[freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2)** — its single-source-of-truth JSON pattern is recorded as a proposal, not adopted (v1.6.0 notes).
- **Prompt-inversion research** (the PH2P / PEZ line; comparative study arXiv:2408.06502) — the finding that a reverse prompt's embedding similarity poorly proxies the generated image's similarity; basis for the "embedding scores are alarms only" rule (§2.5).
- **Murkhvail_I**, *GOLDEN LIGHT TRAILS V6.0* (shared prompt system) — media-blend ratios, effect provenance, directional ghosting (§1.20, v1.3.4).
- **The AZURE ORNAMENT reverse prompt** (another author's prompt for the same Qingjin original, shared by the owner) — motif-source-first reading, negative-space priority, the repair & extension layer (§1.10.3 / §1.19.2 / §1.21, v1.3.8).
- **X 「今日复刻挑战」 winning prompts** — ThiThaoTri17219, mbj109953c (《GPT 指令 V2.4》), chinagt1 (《白羽与黑曜石》): priority layering with a closing geometry lock, same-motif-different-system registration, joint-by-joint pose registration, front-loaded density (§1.19, v1.3.3).
- **A Chinese sectioned reverse prompt of the Qingjin image** (author unknown, shared by the owner) — makeup itemization, the lighting-rig compile form, pattern organization & termination, the negative category sweep (v1.5.4).
- **The style-DNA infographic method** (《如何偷取任意图像的视觉风格》) — style archive, forbidden-color list, 40-char style seed (§1.7).
- **An expert review panel's critique** (photography / illustration / design / concept-art / film reviewers, supplied by the owner, 2026-12-05) — §1.9–§1.18 and the five-dimension acceptance protocol.
- **《白蕾丝蔷薇·精准复刻版》** (exemplar prompt supplied by the owner) — the structure-control protocol (§1.6).
