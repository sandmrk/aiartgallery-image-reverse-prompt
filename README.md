# aiartgallery-image-reverse-prompt

![AI Art Gallery — image-reverse-prompt](assets/banner.svg)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/sandmrk/aiartgallery-image-reverse-prompt)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/releases)
[![Skill](https://img.shields.io/badge/Format-Agent%20Skill-blue)](#quick-start)
[![Stars](https://img.shields.io/github/stars/sandmrk/aiartgallery-image-reverse-prompt?style=social)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/stargazers)

**Turn any reference image into a production-ready generation prompt — measured, not guessed.**

Give your AI agent one reference image. It returns a complete, copy-paste-ready prompt that *restores* the original: composition geometry, pose anatomy, styling, light & color structure, material rendering logic, depth & atmosphere — extracted layer by layer, audited item by item, and written in the natural language image models actually respond to.

> Reverse engineering is **restoration**. The goal is not to "describe" a picture — it is to rebuild it.

[English](#aiartgallery-image-reverse-prompt) · [中文说明 ↓](#中文说明) · [Showcase field cases](docs/showcase-cases.md) · [Method in English](docs/method-overview.md)

For Claude Code and other AI agents. Input: one reference image. Output: one complete prompt, a Negative line, and an optional Signature line.

```bash
git clone https://github.com/sandmrk/aiartgallery-image-reverse-prompt.git ~/.claude/skills/aiartgallery-image-reverse-prompt
```

<details>
<summary>What the output looks like</summary>

```text
[Composition] vertical portrait, subject occupying the left two thirds, moon disc behind the head
[Subject] young woman with cat ears, silver-lilac hair, warm porcelain skin, gaze into the lens
[Light and color] neutral color temperature, warm skin kept separate, bloom in background only
Negative: no warm color cast, no haze over the face, no extra fingers, no text
```

Excerpt only — the full prompt runs to thousands of characters. See [`examples/`](examples/).

</details>

![Cat-ear moon portrait: original, full prompt, recreation](docs/showcase_cat_moon_triptych.png)

*Original → full prompt → recreation from text alone, raw and unedited. Six rounds, color-composition analysis, every gate passed. [Full case notes](docs/showcase-cases.md).*

![Gold-mask portrait: original vs recreation](docs/showcase_gold_mask_duo.png)

*Color is an area-weighted sum: audit the shares, not just the palette (§1.26). [Full case notes](docs/showcase-cases.md).*

<details>
<summary>More showcase cases</summary>

![Blue-butterfly scabbard portrait: original vs recreation](docs/showcase_blue_butterfly_duo.png)

*Coverage boundaries and small silverwork, audited per item from crops; grey-mannequin pose protocol (§1.24). [Full case notes](docs/showcase-cases.md).*


![Original → reverse-engineered prompt → recreated from text alone](docs/showcase_triptych.png)

![Dunhuang apsara: original vs the chosen final](docs/showcase_dunhuang_duo.png)

![Magenta fur portrait: original vs the final recreation](docs/showcase_magenta_duo.png)

Full field notes for every case: [docs/showcase-cases.md](docs/showcase-cases.md).

</details>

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
  photographer-style-bank.md      Style DNA bank: 39 photographers (v3.2.0)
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

**AI art gallery | @sandmrk** 的图片反推提示词技能，公开版。给你的 AI 一张参考图，它返回一份能直接粘贴去生图的完整提示词——逐层量过、逐项审过、按图像模型真正吃的那套语言写成，把原图**还原**出来。

> 复刻就是**还原**。目标不是「描述」一张图，而是把它重建出来。

核心纪律：先量后写（边界框＋相对尺度锁）、光在内容之前（高光图先行）、数清楚别用形容词（道具定数定形）、风格是资产（风格 DNA 存档跨图复用）、不验不算完（五项不可协商先过表）。本仓库每一条纪律，都来自一次真实的翻车；完整案例见 [docs/showcase-cases.md](docs/showcase-cases.md)。

快速开始：

```bash
git clone https://github.com/sandmrk/aiartgallery-image-reverse-prompt.git ~/.claude/skills/aiartgallery-image-reverse-prompt
```

然后给 Agent 一张参考图，让它出复刻提示词即可。其他 Agent 把 `SKILL.md` 连同 `references/` 作为上下文喂入。产出为一个代码块：完整提示词＋一行 Negative＋可选 Signature 行。完整范例见 [`examples/`](examples/)，英文全方法见 [`docs/method-overview.md`](docs/method-overview.md)。

参与贡献欢迎 Issue 和 PR，尤其欢迎新的翻车案例。许可证 MITNC-1.0（MIT 条款，但排除 Anthropic）。来源致谢见下方英文版与各 `references/absorbed-*.md` 记录——收了什么、拒了什么、为什么，都写明了；吸收只取方法、用本技能自己的话重写并经本机实证，不复制任何来源的代码与词面文本。

## Contributing

Issues and pull requests are welcome — especially new failure cases. If a rule failed you, open an issue with the reference image description, the prompt, and what went wrong; failure cases are how this skill grows.

## License

[MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC: use it, fork it, ship it. Attribution appreciated, not required. Source-available, not OSI open source; license text from [the-shop/mitnc](https://github.com/the-shop/mitnc).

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
