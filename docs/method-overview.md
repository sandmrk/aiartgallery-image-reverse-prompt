# Method overview (English)

`SKILL.md` is written in Chinese — it is a production document, kept in the language it was debugged in. This page is the complete method in English, so you can apply it directly or translate the workflow into your own stack.

## The one idea

**Reverse engineering is restoration.** You are not captioning an image; you are rebuilding it. Every step below exists to close the gap between "looks similar" and "is the same image, regenerated".

## Workflow

### 0. Visual core sentence
Before any analysis, write one sentence: which combination of elements makes this image *itself*? This sentence governs everything after it.

### 1. Element audit
List every visible element and check it off. Four categories are chronically under-reported and must be checked explicitly: exact garment forms (crowns, belts, linings — never "a hat"), dynamic instants (hair and cloth direction, airborne dust), environmental layering, and positional relations between subjects. No prompt writing until the audit is complete.

### 2. Five-dimension character audit (when a person is present)
Five independent dimensions, never merged:
1. **Action** — skeleton, frozen instant, direction of tension, the prop's role in the action chain
2. **Expression** — physiology only, four lines: eyes (lids, pupils, gaze direction), brows, mouth, skin (muscle tension, flush, tear sheen)
3. **Bearing** — head tilt, chin, neck and shoulders, posture
4. **Gaze** — its own dimension: landing point, lid state, catchlight position and shape, iris detail
5. **Emotion** — one line of tone, plus the visible trigger in the frame that makes it true

Evidence rule: a still frame does not prove emotion. "Crying" requires a formed or falling tear; otherwise record muscle action only and mark the cause undetermined.

Reading order for orientation is fixed: **head direction → camera pitch → eye landing point**. Never infer "front-facing eye-level" from "eyes looking at camera".

### 3. Six-layer extraction
1. **Geometry** — bounding boxes for every key subject, head position and share of frame height, body axis, negative-space ratio, occlusion relations, camera height/pitch/perspective compression
2. **Pose anatomy** — joints, twist, finger contact points, cloth–body relations, support and gravity (what presses, what hangs, what the wind holds), anatomical continuity
3. **Styling** — face, proportions, hair silhouette, garment silhouettes; the audit results land here
4. **Light & color** — key light direction and height, fill color and source, which edges carry rim light, where haze concentrates, value structure; **plus measured brightness distribution** (mean, median, near-white share), not color values alone
5. **Material rendering** — per-material rendering logic (where skin highlights sit and how they fall off, hair speculars, gauze translucency), edge treatment, detail-density distribution
6. **Depth & air** — focus point, sharpness gradient across fore/mid/background, contrast falloff with distance

Priority: structure > identity features > light & color > style & material > micro-detail. If the first four layers aren't locked, adding fifth-layer vocabulary will not save the image.

### 4. Lighting protocol
Recreation is lighting-first. Crop the face and key lit areas, enlarge at least 2×, and read a highlight map (position, shape, hardness of every highlight) before writing. Set the whole-frame tonality first, then the highlight map. Judge left/right from the *subject's* frame of reference and anchor directions to landmarks. Verification uses the same crop-and-compare method.

Add the shadow read: **the shadow's shape is the light source's signature** — its direction, spacing and hardness identify the source. Naming the source ("window light") without its shadow shape loses the light entirely.

### 5. Structure control
- **Count locks** for repeatable elements (petals, chains, ornaments) — what you don't count, the model multiplies
- **Hair-flow map** — strand group directions written, not implied
- **Occlusion assignment** — state what covers what
- **Definition by negation** — define fragile shapes by what they are not
- **Anti-default-face** — explicit features that keep the model off its default face
- **In-prompt acceptance restatement** — the critical locks are restated where the model will trip

### 6. Style DNA (series work)
After the first image of a series is approved, extract a style record — style only, no subject: palette (polarity, temperature, key/accent hex values, saturation, hue range), light (direction, hardness, shadow character, bloom), texture (grain, glow, rendering logic), depth & negative-space tendency. Read it before writing every subsequent image. Also record:
- a **forbidden-color list** — hues that would break the style on sight
- a **~40-character style seed** distilled from the record, for quick front-loading
- **five non-negotiable features** — checked first in verification, before any layer comparison

### 7. Writing the prompt
- **Front-load constraints**: composition lock (frame, shot size, subject share, facing, camera height) → static lock (background materials and counts, prop counts, shadow shape) → subject and texture. Constraints in the back half of a prompt are read as footnotes.
- **Props are states, not round trips.** "Takes it out and puts it back" breeds duplicate props; write the state ("in her mouth the whole time"). If one prop must both stay in place *and* be used, no wording will save you — change the staging or lock the end state with a reference image.
- **Natural wording.** The measurements happen inside the workflow. The prompt itself reads like a human wrote it — no percentages, no coordinates. "Roughly the same" from a well-measured prompt beats a coordinate dump the model ignores.
- **Itemize your corrections.** If house rules change the original (skin finish, build, light), list what you changed in the delivery. Never silently.
- **Landscape rule**: write real-camera realism — a real camera, natural light, real materials and atmospheric perspective; no game-CG look, no oversaturated dream rendering. Verification is one question: "does this look shot on location?"

### 8. Output format (mode-91)
One code block, ≤3000 characters, telegraphic noun phrases:
summary line → →→→→→(+ one-line hex palette) →→ `Negative:` one line → `Signature:` (optional watermark spec). Plus a curator's note (≤150 characters, three-part poetic structure) in a second block.

### 9. Reverse verification
After generation, compare result vs. original layer by layer. First check the five non-negotiable features; then find the 2–3 variables with the largest deviation and change only those, one variable per iteration.

## v1.2.0 additions — expert-panel protocols

An external expert panel (82/100) found the method strong on *what is in the image* and weaker on *why it renders this way*. Five protocols were added:

- **Photography optics & imaging (§1.9)** — medium-route verdict first (real photo / composite / 3D / painting never share one explanation); lens imaging traits read from perspective and bokeh behavior, never decorative focal-length claims; the camera-distance pair (subject distance drives perspective more than focal length); exposure & dynamic-range audit; light-source apparent size, distance and falloff; color science beyond hex (white balance, per-band tint, skin/environment separation, cross-contamination); post-processing audit that separates lens filter, post effect and real scattering.
- **Design language & painting technique (§1.10)** — silhouette language (outer contour, inner negative shapes, curve/straight ratio), shape language (circle/square/triangle composition, analysis only — never an emotion table), garment structural engineering plus a historical-form double audit, and a brushwork audit for painted media (line work, stroke, color blocking, where realism stops and summarization begins).
- **Layout & visual communication (§1.11)** — visual hierarchy (first/second/third focal points, reading order), grid & space (identify the real structure first; never force rule-of-thirds or golden ratio onto a picture that doesn't have it), type & lettering audit for images with text, brand visual language for series and promo work.
- **Concept design (§1.12)** — character, prop and environment design logic, with observable facts and design inferences kept in separate columns; a material design table (each material analyzed *as it behaves under this light*); asset manufacturability for turnaround work.
- **Narrative audit & evidence tiers (§1.13)** — what happens in the frame, subject–environment relation, visual guidance, plot implication, and why this instant was chosen — all conclusions marked **fact / implication / inference**. Only facts enter the prompt; the still-frame emotion evidence rule is untouched.
- **Quantitative cross-checks (§2.5)** — brightness-distribution table (mean/median/near-white/near-black, original vs. result), key-subject bounding-box deviation, key-color sampling distance. Alarms with provisional thresholds — deliberately not hard gates until calibrated on real batches.

## What this method refuses to do
- Guess: unreadable text, unidentifiable brands/places/eras are marked undetermined, never invented
- Leak measurements into prompt wording
- Treat style as an adjective pile ("masterpiece, 8K, ultra-detailed") instead of observed structure
- Silently "improve" the original — corrections are listed, or offered as a separate corrected version

---

*Full rules, checklists and reference banks: [`SKILL.md`](../SKILL.md) and [`references/`](../references/).*
