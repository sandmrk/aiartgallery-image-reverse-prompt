# aiartgallery-image-reverse-prompt

![AI Art Gallery — image-reverse-prompt](assets/banner.svg)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/sandmrk/aiartgallery-image-reverse-prompt)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/releases)
[![Skill](https://img.shields.io/badge/Format-Agent%20Skill-blue)](#quick-start)
[![Stars](https://img.shields.io/github/stars/sandmrk/aiartgallery-image-reverse-prompt?style=social)](https://github.com/sandmrk/aiartgallery-image-reverse-prompt/stargazers)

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

给一张参考图，反推出一份能直接拿去生图的完整提示词。核心理念：**复刻就是还原原图**——不是描述它长什么样，而是把它拆开量过、再按生成端的脾气重新组装。

方法栈：六层结构提取（几何→姿态→造型→光色→材质→景深）、人物五维审计、光影复刻协议（先判光）、结构控制协议（计数锁/遮挡分工/否定式定义）、风格 DNA 资产协议（系列图风格存档＋禁用色＋40 字风格种子）、mode-91 括号体输出格式（≤3000 字符，自然文风，量测只做在内部、词面不露坐标）。

用法：克隆到你的 Agent 技能目录，或把 `SKILL.md` 与 `references/` 作为上下文喂给任意模型，再给它一张参考图即可。完整范例见 `examples/`。

本仓库的每一条纪律都来自真实复刻中的翻车与修正——`references/absorbed-*.md` 记录了我们从其他方法里吸收了什么、拒绝了什么、为什么。

## Contributing

Issues and pull requests are welcome — especially new failure cases. If a rule failed you, open an issue with the reference image description, the prompt, and what went wrong; failure cases are how this skill grows.

## License

[MIT](LICENSE) — use it, fork it, ship it. Attribution appreciated, not required.

## Credits

Built and maintained by **AI art gallery | @sandmrk**, from the production workflow behind the gallery's daily recreations.
