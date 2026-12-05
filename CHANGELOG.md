# Changelog

## [1.2.0] — 2026-12-05

External expert-panel review integrated (panel score 82/100; core critique: strong on "what is in the image", weaker on "why it renders this way and how to reproduce it exactly").

- §1.9 Photography optics & imaging: medium-route verdict first (real photo / composite / 3D / painting), lens imaging traits (never decorative focal lengths), camera-distance pair, exposure & dynamic range, light-source size & distance, color science, post-processing audit (filter vs. post vs. real scattering).
- §1.10 Design language & painting technique: silhouette language, shape language, garment structural engineering + historical-form double audit, brushwork audit.
- §1.11 Layout & visual communication (standalone protocol): visual hierarchy, grid & space (identify the real structure first — no forced rule-of-thirds), type & lettering audit, brand visual language.
- §1.12 Concept design: character / prop / environment design logic with fact-vs-inference separation, material design table, asset manufacturability.
- §1.13 Narrative audit + three-tier evidence marking (fact / implication / inference) as a skill-wide rule; inferences never enter the prompt as facts.
- §2.5 Quantitative cross-checks: brightness-distribution table, subject bbox deviation, key-color distance — alarms with provisional thresholds, not hard gates.
- `references/absorbed-expert-review-20261205.md`: the item-by-item adoption record.

## [1.1.1] — 2026-12-05

- README: the Chinese section is now a full mirror of the English one (rationale, feature table, quick start, repository structure, method diagram, contributing, license, credits).

## [1.1.0] — 2026-12-05

- `SKILL.md` gains standard agent-skill YAML frontmatter (`name` / `description`), so skill loaders can discover and auto-trigger it; insider shorthand normalized for public readers.
- `docs/method-overview.md`: the complete method in English — workflow, audits, protocols, writing rules, output format, verification.
- README: banner, release badge, English-overview link.
- `.github/ISSUE_TEMPLATE/failure-case.md`: structured failure-case reports.

## [1.0.0] — 2026-12-05

Initial public release.

- `SKILL.md`: the complete image reverse-prompt workflow — six-layer extraction, five-dimension character audit, lighting protocol (§1.5), structure control protocol (§1.6), Style DNA asset protocol (§1.7), peer-pack additions (§1.8: front-loaded constraints, shadow-shape light signature, still-frame emotion evidence, prop-split rule, itemized corrections, landscape realism).
- `references/`: mode-91 bracket format spec, portrait craft checklist, China dynasty style guide, recreation meta-prompt, MJ tone presets, pose & composition bank, dynasty lighting bank, and the absorption records documenting what was learned from other methods — and what was deliberately not taken.
- `examples/`: one complete worked example (night-market swordswoman).

The method is maintained from a live production workflow; rules are added when a real recreation fails without them.
