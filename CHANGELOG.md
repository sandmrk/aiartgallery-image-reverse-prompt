# Changelog

## Versioning rule （版本规则，2026-12-05 用户令立）

- **MAJOR（大改版，X.0.0）**：输出格式或正本骨架变更——输出格式换代、六层结构重构、交付物构成变化；老词按新规矩需要重写。
- **MINOR（中改版，x.Y.0）**：新增协议/章节/审计维度，或纪律的新增、废止与反转（如新增 §1.19–§1.21、废止字符上限）。
- **PATCH（小改版，x.y.Z）**：既有条款的增补与修订、失败案例新增、措辞与参数修正。
- **进位规则**：任一段数字满 10 即进位——PATCH 到 10 进 MINOR（1.3.10 直接记 1.4.0），MINOR 满 10 进 MAJOR；版本号里不出现两位数段。

本规则自 1.3.9 起执行；1.3.x 之前的历史版本号不回溯重编。每版必打 git tag；MINOR 及以上另建 GitHub Release，PATCH 只打 tag（1.3.10 补入此条，并回填 v1.3.2–v1.3.8 的 tag）。

## [2.3.2] — 2026-12-08

- Patch, construction-order rule for the mannequin (§1.23.7 addendum). **Skeleton first, mannequin second**: the mannequin's first step is always the measured skeleton — joint positions are fixed from measurement of the original, and every grey volume block and clothing zone is then fitted along the bone lines (the torso block is the shoulder–hip joint quadrilateral, arm volumes run along the upper-arm/forearm bones, the skirt hangs from the hip line, the head follows the measured face box), with the bone lines kept on the top layer for registration checks. Drawing volume blocks from a silhouette impression first and overlaying the skeleton afterwards for reconciliation is forbidden: with the order reversed, zones and joints necessarily disagree (in this case the late overlay exposed a too-narrow torso and an elbow outside its sleeve zone), and a misregistered zone then bends the generated pose for a whole round. The skeleton is the mannequin's foundation, not its acceptance sticker.

## [2.3.1] — 2026-12-08

- Patch, head-block addendum to §1.23.7 from the same case. **Head zones are placed by measurement**: the face frame follows the measured face box, and the facial-feature marks the mannequin spec always required (eye rings with iris dots, brow lines, nose line, lip line) are mandatory and placed from Face-landmark measurements — four mannequin drafts in this case skipped them entirely, leaving the head with no orientation or expression anchor. **Ornament zones follow the measured outline**: a wreath is drawn as the shallow band it is; a solid oval is forbidden as a headdress summary — its area can exceed the real band's by more than two to one, and the model scales the headdress and the head up to match (in this case the measured crown zone is a horizontal arc band, x 0.231–0.883, y 0.037–0.209, not an oval mass). Acceptance adds a three-point head check: face-box share, feature placement, and headdress-zone area against the original, with any deviation over roughly eight points sending the mannequin back before generation.

## [2.3.0] — 2026-12-08

- Minor, one discipline landed from the blue-butterfly case after its freeze (eleven generations, final v11). **The grey mannequin must carry skeleton lines** (§1.23.7 addendum): a mannequin of grey volume blocks alone has no joint geometry — arm routes, elbow and wrist positions get hand-guessed and land wrong (in this case the hand-drawn left elbow sat low and inward, while the measured joint lies outside the frame edge at x≈1.012, y≈0.428, and five generations inherited the mannequin's wrong forearm angle). Rule: once the mannequin is drafted, overlay skeleton lines whose joint positions (nose, shoulders, elbows, wrists, hips, knees) come from measurement of the original (MediaPipe Pose), never from hand estimation; bones are drawn over the grey zones, measured joints as solid lines and filled dots, occluded or low-visibility joints as dashed lines and hollow dots. Acceptance first checks bone-to-zone registration: every joint must fall inside its own skin/garment zone, and where a bone's direction disagrees with a block's direction, the bone wins and the zone is redrawn — zones are a volume approximation, bones are the geometry of record.

## [2.2.0] — 2026-12-08

- Minor, four disciplines landed from the blue-butterfly scabbard case (seven generations, owner-directed throughout; full case in references/failure-cases.md #14). (A) **The grey mannequin must carry the clothing map** (§1.23.7): beyond body volume, the mannequin marks garment coverage in graded greys — bare-skin zones, opaque garment, sheer zones, hard props — with boundaries traced on the original's real clothing edges; for images whose design lives in the coverage boundaries (deep V, sheer panels, high slit), the clothing-map mannequin is a mandatory pre-generation step, not a rescue after text-only rounds drift. (B) **Per-item crop audit for ornaments and props** (§1.6.10): at full-frame scale, small items are misread by default — this case read three necklace layers as two, a full silver-relief scabbard as three plain bands, and missed a waist pendant entirely; every ornament class is cropped at 2x or more and registered with count, size as a ratio to face or torso, material system, and surface craft before any wording. (C) **Generation ratio follows the original** (§1.23.8): recreation output uses the original's measured aspect (a 9:19 wallpaper stays 9:19); default house ratios may not crop the composition. (D) **Exposure-lift calibration** (§1.5.6 note): the one-stop lift lands on the subject and mid-tones — when the background dominates the frame, the global median can stay under the target band while the lift is correct; verification then reads subject-zone local brightness alongside the near-black anchor instead of failing the lift on the median alone. The case also records an expression misread (decorative under-eye lines read as tear streaks) under the standing rule that ambiguous facial marks never convert directly into an emotion.

## [2.1.0] — 2026-12-08

- Minor, new discipline (§1.5.6 + §2.5 anchor change), ordered by the owner after the blue-butterfly scabbard case ran six generations: **exposure compensation of one stop.** This pipeline's generator systematically renders darker than the measured original and lets the contrast character drift — with the audit values fed verbatim, one round crushed the near-black share to twice the original's, the next overshot the median to 1.6×. The rule: the prompt's exposure target is set one stop above the measured original — median and mean targets at roughly 1.4–1.6× the original's, with the lift written into the subject and the mid-tones, never as a global wash. Contrast is calibrated separately against the original's distribution: the near-black share stays anchored to the measured value (±6 points), so brightening may not lift the black floor and darkening may not crush it. Verification follows the split anchor: median/mean are judged against the raised band, near-black against the original value.

## [2.0.1] — 2026-12-08

- Patch, two clause additions absorbed from mbj109953c's *Hongzhuang Yimeng* V1.3 reverse prompt (a sectioned narrative spec by the author of the V2.4 coordinate hard-lock prompt absorbed at §1.19; study note kept with the case files). (A) **Selective-illumination hit list + dark complement** (§1.5.5): when light strikes selectively, the key light's entry must enumerate exactly which elements it lights, in order, and state what the unlit remainder lives on (faint ambient reflection, rim only, or pure dark) — verification then checks the list item by item instead of judging "lighting" as a whole. (B) **Foreground hero-element blur triplet** (§06 layer): a large foreground element (a hand reaching at the lens, a near prop) is written with three clauses together — blur grade, how much contour survives the blur, and its occlusion ban (never covering the face's features); "foreground blurred" alone reliably returns either a shapeless blob or a focus-stealing sharp hand. Not absorbed, per standing rules: camera/EXIF anchors as style magic (depth magnitude is written in words), and the poster itself as a feeding format (it is a presentation artefact; feeding stays plain text).

## [2.0.0] — 2026-12-08

- Minor discipline reversal, carried to 2.0.0 by the no-two-digit-segment rule (§1.22.7 + §2.5): **text-to-image recreation counts only the model's own output.** Colour, exposure or texture being wrong is a generation failure whose only remedy is the skill pipeline — recompile the complete prompt in full and regenerate. Post-processing colour matching is demoted to an offline diagnostic (it may measure the direction and size of a deviation to inform the rewrite); a colour-corrected file may not be delivered, may not be reported as passing the colour gate, and may not stand as a final candidate. The previous §2.5 route ("colour-correct first, re-run only if it does not converge") is superseded. Post-processing remains legitimate only for diagnostics and for the explicitly separate image-editing route (a finished render as base, named-point changes, labelled per image). Prompted by the white-and-silver close-out: the owner accepted the v17 straight render's colour and closed the correction line — "text-to-image is the model's output; if the colour is wrong, optimise the skill and the full prompt — no shortcuts."

## [1.9.1] — 2026-12-08

- Patch, the colour-correction ("matching") recipe in §2.5 is re-based after the white-and-silver cc1→cc10 rounds, where the owner caught red skin and reddish hair that the global numbers had passed. **Per-channel quantile mapping is demoted from default**: it stretches each channel by its marginal distribution, and at the high red percentiles where skin lives it pulled R far harder than G/B — cheek R−G went from the original's +16.5 to +56.9 while every global figure sat in gate. The new default is **layered matching**: (1) a luminance quantile map as the base (per-pixel proportional scaling, hue ratios untouched) plus partial-strength channel gains that fade out in the darks; (2) a skin layer taken from the source's own pixels when its skin ratios are already right (level settle only, no mapping); (3) a hair layer applied on top of the corrected base as a mid-band lift, band-passed to zero in the deep shadows so the near-black share survives; (4) saturation may only be trimmed down, never boosted back (an HSV saturation boost re-reddens skin). Also recorded: the **percentile trap** — a global curve aligns by in-frame percentile, and a feature whose percentile differs between the two frames (cheek, hair mass) is systematically over- or under-lifted by any single-curve method; that is why matching is layered, not one curve per frame.

## [1.9.0] — 2026-12-08

- Minor, a new discipline at §1.22.6: **an optimisation round re-runs the full pipeline — single-point patching is banned.** Five rounds on the white-and-silver case chased the shoulder line and then the collar one named item at a time while the overall grade drifted unmeasured: the chest block fell from luminance 202 to 144 (the subject's luminous-white structure gone), near-black share from 4.9% to 0%, R/B from 0.95 to 0.83, saturation from 51 to 60. Every optimisation round now (1) re-measures all dimensions of the original and the current best render and tables the drift before touching the prompt, (2) recompiles the prompt as a whole from the audit — frozen means "verified clauses survive re-checking", not "untouchable" — with every new clause passing the compile-consistency check (§1.22.4; the v16 "snug at the throat" clause fought the flat-collar clause and produced a high wrapped collar), and (3) verifies against the full §2.5 question order, not just the round's target item. The freeze protocol (§1.22.1–3) still governs not breaking landed items; this rule governs not letting un-watched dimensions drift.

## [1.8.2] — 2026-12-08

- Patch, a second required addition to the grey mannequin (§1.23.7): **facing cues must encode the turn direction — which way the subject is rotating.** A back-panel mannequin locked the rotation backwards for three rounds on the white-and-silver case: the original turns toward her own right, opening her chest to the camera, while the renders turned her left — back to the camera, chest buried in profile — and the downstream damage (far arm swung behind the body and lost, waist buckle rotated to the side) all traced to that one mirrored rotation. Corrected with a front-panel mannequin (collar wrap line and necklace drawn on the chest, near shoulder mass in front of the torso, back panel and blades removed) plus explicit turn-direction wording; the next round landed direction, frontal buckle and the missing arm together. Turn direction is now read from markers — collar opening direction, whether the necklace lies on a camera-facing chest, waist ornaments frontal or in profile, which ear is visible, which way the hair part falls — never from a default "looking back means back turned" template; unreadable markers are logged as undecided.

## [1.8.1] — 2026-12-07

- Patch, a required addition to the grey mannequin (§1.23.7): **the mannequin must carry facing cues.** A position-and-volume-only mannequin was read as a frontal figure — on the white-and-silver case v8 matched span, tilt and both shoulder points yet the owner still judged "the shoulder never turned", and side-by-side review proved him right: the original's back faces the camera with girdle and chest pointing in opposite directions, which the flat frontal mannequin never encoded. Mannequins now ship with four facing cues: a hair mass behind the head, a darker back panel with shoulder-blade ellipses, the chest reduced to a light sliver at the far edge, and explicit opposite-direction wording in the prompt. v9 then landed the turn for the first time in nine rounds — at the cost of the tilt flattening in the same round (7.1° → 2.6°): turning and tilting compete on this route, so verification reports them separately and never lets one mask the other.

## [1.8.0] — 2026-12-07

- Minor, a new pose-anchor variant at §1.23.7: **the grey-volume mannequin.** When the failure is volumetric rather than trajectorial — shoulder masses and their height difference, a twisted torso, foreshortened limb bulk — line skeletons under-deliver: three rounds of line maps plus numeric sentences stalled at 22.0% span / 5.0° tilt on the white-and-silver case while the rendered near shoulder kept dissolving into the arm. The mannequin is built from the same measurements as solid grey volumes (a torso block, a large low dome for the near shoulder, a small high dome for the far one, thick limb bars, the occluded arm dark behind the torso, a simply-marked head) and fed with volume language in the prompt. One round landed span 24.8% and tilt 7.1° against the original's 29.1% / 7.9°, with the far shoulder within a point. Known costs, both checked at verification: domes can translate literally into garment bulk, and framing may tighten a step. Routing rule: trajectory errors take the line skeleton, volume/twist/shoulder-axis errors take the mannequin, both wrong takes the mannequin first.

## [1.7.6] — 2026-12-07

- Patch, two §2.5 checks the white-and-silver case proved missing, both after the owner named faults the gates had passed for seven rounds. (1) **Three-channel cast check**: the R/B ratio only watches the red-blue axis and is structurally blind to a green/magenta cast — the original's hair block reads RGB (62, 70, 67), green-dominant teal, while the renders read (48, 51, 59) blue-grey with R/B in gate the whole time. Key blocks (hair, background, main garment) now compare full channel ordering, and a cast mismatch fails the colour dimension with the direction named in the grade sentence. (2) **Local sparkle-density check**: glitter fabrics get a local proxy — the fabric block's share of pixels above luminance 200 plus its p95 (original sleeve 9.6% / 211 vs render 0.1% / 170: a hundred-fold sparkle gap, i.e. matte, while whole-frame proxies stayed silent). Prompt side: glitter wording must carry a density magnitude, not just "scattered star points".

## [1.7.5] — 2026-12-07

- Patch, three closing calibrations from the white-and-silver case's final round (§1.23.5): (1) **tilt magnitude sentences work once rotation is guarded** — with the anti-profile sentence holding the torso, an explicit "about eight degrees, plainly visible, never level" clause moved shoulder tilt from 2.3° to 5.0° (original 7.9°) and span to 22.0%; magnitude wording is not useless, it just needs the anti-rotation guard in place first. (2) **The neck-line hypothesis is falsified**: removing the pose map's chin-to-shoulder lines entirely did not remove the stand collar (it only shrank) — across three levers (flat-collar wording, an explicit Negative ban, map surgery) the collar proved to be a route-level stubborn default for cross-collar garments; record it as a known residual instead of burning rounds on it. (3) **A text ceiling for fine sub-structure**: the belt's scalloped sub-tier failed six rounds in six phrasings (list, structural, apron-tier with cast shadow); audit and prompt still register such elements, but iteration stops at the ceiling and the residual is reported, not chased.

## [1.7.4] — 2026-12-07

- Patch, the shoulder repair round (§1.23.5): **emphasized rendering works, partially.** Re-rendering the same measured map with the shoulder segment as a thick bar with large joint discs and a filled torso panel from shoulders to hips (the torso's orientation becomes an area, not two points), plus an anti-profile sentence in the prompt, recovered shoulder span from 13.2% to 21.3% of frame width (original 29.3%) and put the far shoulder within measurement noise; tilt reached 2.3° against the original's 7.9° — right direction, roughly a third of the magnitude. Standing guidance: the shoulder axis can be repaired to "most of the way"; report the residual honestly instead of promising a full lock. (A recurring stand-collar error across all three pose-map rounds, absent in text-only rounds, is recorded in the case notes as an unverified hypothesis about the map's neck triangle — not promoted to a rule.)

## [1.7.3] — 2026-12-07

- Patch, an attribution step added to §1.23.2 after the owner twice challenged the shoulder verdict: **before a pose map is fed, overlay it back onto the original and check every named joint against the anatomy.** In this case the overlay acquitted the map — both shoulder points sit exactly on the real joints, the 29.3% span and 7.9° rightward-opening tilt intact — and convicted the generator: on the v5 output's overlay, both shoulder joints collapse onto a single near-side shoulder mass. Without the overlay step, extraction error and reproduction error are indistinguishable and iteration goes blind. The shoulder-axis weakness is the generator's, documented across three rounds (narrowed / levelled / torso-rotated).

## [1.7.2] — 2026-12-07

- Patch, second calibration correction to §1.23, from the very next run (v5 of the same case): the numeric shoulder sentence added in v1.7.1 is **necessary but not sufficient**. With the sentence in place, the model executed "tilt" as rotating the whole torso side-on — shoulder span collapsed further to 13.2% and tilt to 0.2°, the worst of the three rounds (text-only 24.5% / 1.9°, pose-map 16.4% / 1.4°). On this route, emphasizing pose makes the torso over-rotate; the shoulder line as a picture-plane quantity is a structural blind spot that text pressure cannot fix. Amended rule: when span/tilt fail, suspect torso over-rotation first and pin the chest-direction angle instead of adding more shoulder pressure. (The workshop's return note for that run claimed the shoulders had opened; the re-measurement showed the opposite — garment volume mistaken for shoulder width. Acceptance stays measurement-first.)

## [1.7.1] — 2026-12-07

- Patch, a calibration correction to §1.23 from the same first run, caught by the owner after delivery: **the shoulder line is the first thing a pose map loses.** The original's shoulders span 29.3% of frame width with a 7.9° tilt (frame-left shoulder 4.0% lower, pulled down by the reaching arm); the skeleton-fed output read them at 16.4% span and 1.4° tilt — narrower and flatter than even the text-only round (24.5% / 1.9°). Two dots and one line carry too little weight in the map, so the model defaults to narrow-and-level. Rule added: whenever a pose map is fed, the prompt text must restate the shoulder line numerically (span share, tilt angle, which side sits higher and why), and the acceptance joint table gets two dedicated rows for shoulder span and tilt. The initial report had verified the arm trajectory and called the pose matched while missing this — the miss and the measurements are recorded in `references/absorbed-skeleton-pose-20261207.md`.

## [1.7.0] — 2026-12-07

- Minor, new §1.23 **skeleton pose-map protocol** (owner's suggestion, first live-tested the same day on the white-silver hanfu case): when text alone fails the same action twice (here: the forward-reaching forearm and the over-shoulder head turn), stop stacking words and extract a pose map from the original to feed alongside the full prompt as a structural reference — joint geometry only, no appearance, so it stays inside the text-to-image route. Spec follows the OpenPose 135-point convention (body 25 + face 70 + hands 2×21); the local equivalent is MediaPipe Pose 33 + Face 478 (subset) + Hand 21 per hand. Drawing rules: body points only at visibility ≥0.5 and never the body model's coarse face points (they fight the face mesh); gaze direction is encoded by iris position inside the eye loops; occluded limbs are **completed, not omitted** — anchored on measured points at both ends, drawn dashed with hollow joints so inference never masquerades as measurement. Feeding: a pose-reference preamble states what to follow and bans drawing the skeleton into the picture (first run: zero leakage). Calibration from the first run: the map locks the action's family and trajectory, not pixel positions (joint re-measurement on the output: ~6.4% mean frame error vs ~4.5% for the best text-only round, the gap mostly global framing drift), and it taxes obedience elsewhere (a collar drift and an over-sharp window appeared), so acceptance adds a non-pose regression check plus a joint-error table that separates translation from trajectory. Full record in `references/absorbed-skeleton-pose-20261207.md`.

## [1.6.8] — 2026-12-07

- Patch, learned from cgfan's full queue prompts (the Prompt Hub author's complete ~10K-character originals, read via the workshop): six increments. (1) **Micro-leak slot** (expression audit): beyond the emotion-texture sentence, register one involuntary micro-action — surface state, inner texture, one leak; a face without a leak is a mask. (2) **Spatial-layer registration** (composition breakdown): the foreground layer (element / position share / blur degree), the top framing layer, and suspended media (type / height band / drift direction / lit color) become standing registration items instead of narrative asides. (3) **Material light-response sentences** (§1.12.4): each key material gets one sentence describing how light behaves on it, not an adjective. (4) **Light-source color registration** (§1.5.5): key and fill lights each get a sampled hex in the palette line; Kelvin stays audit-only. (5) **Consistent repetition is legal** (§1.22.4 correction): the top one or two constraints may be repeated verbatim across body, texture block and Negative as a chorus — the compile check bans value-conflicting repeats, not consistent ones; this corrects an over-rejection in the v1.6.7 triage. Not taken: the author's persona anchor and quality slogans, his fixed body/lighting template values (a creation canon, not measured fact), and the all-caps anatomy block format.

## [1.6.7] — 2026-12-07

- Patch, third pass over the same review — the owner asked for a deliberate hunt for this skill's own shortcomings rather than the review's. Six more increments: (1) **Compile-time consistency check** (§1.22.4): repeated descriptions of one feature inside the body must agree in value; only the geometry-lock restatement and the Negative may repeat — this case's nv1 eyelid sentence contradicted itself inside the body and the model simply picked one. (2) **Iteration priority order** (§1.22.5): geometry → pose → light/color → material → detail across rounds; downstream polish is wasted while upstream is still off. (3) **Visual-weight ranking** (§2.5): beyond area shares, register the expected first-glance landing order; a secondary element that steals first glance by contrast fails composition even at a legal area share. (4) **Facial landmark ratios** (portrait checklist): cheek-to-jaw taper rate, inter-eye ratio, nose-length ratio, chin proportions, lip ratio — a face is registered relations, not adjective bundles. (5) **Three-layer skin sampling** (§2.5): lit / midtone / shadow skin samples, the palette hex demoted to a midtone anchor; the review's hex objection was wrong on the facts, but this constructive kernel had been thrown out with it. (6) **High-risk reading double-check gate** (§1.13.4): before compiling, re-read the two or three riskiest readings (pattern vocabulary, negative space, gaze, key-prop form and count) from a fresh crop; disagreement marks the item undecided. The skill's worst losses were analysis errors, not short prompts — this gate is the review's core point, institutionalized.

## [1.6.6] — 2026-12-07

- Patch, second-round triage of the same external review. The owner pushed back on the first triage as over-defensive — and the final's own numbers backed the review: brightness −6.6, the fur locally darker and more burgundy, hair mass +4.7 points, shoulder dome still high, eyes slightly round. Four strengthenings landed, each aimed at a measured residual: (1) **Dominant-block local sampling** (§2.5): local sampling extends from skin to every dominant color block (garment / fur / prop / backdrop) — global gates passed while the fur drifted, because nobody sampled it; the same clause adds **facial luminance-gradient registration** (which side is lit, transition width, falloff toward the far side, written as falloff sentences — light must sculpt, not just illuminate). (2) **Regional area-share registration** (§2.5): the hair-share gate generalizes to face / hair / exposed skin / garment / backdrop shares, audited and cross-checked; a pose can be joint-correct and still drift in area weight — this case's shoulder did, three runs in a row. (3) **Eye relative scale** (§2.5): iris-to-eye ratio, fissure length-to-height, binocular width to face width — registered like the nose since v1.6.2; unanchored "very large eyes" is how this case's eyes stayed slightly round and large through every run. (4) **Expression-tension registration** (five-dimension audit): eyelid pressure over the iris, brow tension, gaze weight, lip tension, with a mandatory emotion-texture sentence in the prompt — geometry alone produced eyes that were correct but not calm.

## [1.6.5] — 2026-12-07

- Patch, two increments absorbed from an external review (ChatGPT's critique of the magenta-fur case, supplied by the owner; full triage in `references/absorbed-chatgpt-magenta-20261207.md`): (1) **Fiber organization, four registrations** (§1.12 material table): pile materials — fur, plush, feathers, long-pile fabrics — are registered by fiber length distribution, directional flow, inter-layer occlusion and tip highlights, and compiled into organization sentences; texture adjectives alone (fluffy / soft / luxurious) are what left this case's fur reading as clumped plush for three runs. (2) **Hair specular-band direction** (§1.6 hair-direction map): highlights are registered per hair mass — position, width, direction of each band — and written as directional band sentences, never as uniform mirror gloss. The rest of the review was triaged and declined with reasons recorded: its difference-attribution workflow, three-round rebuild and proportion table duplicate existing machinery (A/B attribution + failure library, §1.22 freeze protocol, the five non-negotiables, the five-dimension audit); its delete-the-repetition and prose-eyelid advice contradicts this case's own run record; its reference-conditioned generation routes and watermark-removal advice conflict with standing owner decisions (pure text-to-image validation; Signature in-prompt on this route); and its skin-hex objection fails against the measured cheek sample.

## [1.6.4] — 2026-12-07

- Field patch, same case closed (failure case 13, third sequel — the owner picked the third run raw as the final): (1) **Geometry-lock completeness** (§1.19.1): every element carrying a count or size lock in the body must be restated in the closing geometry lock, box and magnitude included — the earring had a full spec in the body but was absent from the lock, and undershot for two runs; once written into the lock ("fills the box"), it landed at exactly the original's height share (6.1%). Pre-flight check: walk the body's lock list and name each item in the lock. (2) **Outline taper** (§1.19.4): a shape name is only half a form — state which side is wider and which way it tapers; "trapezoid" alone produced a rectangular emerald cut. (3) **Ratio-sentence efficacy bound** (§2.5): ratio sentences work but do not finish the job — hair mass moved 59.0% → 54.7% against the original's 50.0% in one round; expect roughly half the gap closed per round and score it a half-pass, not a wording failure. The case also records a process fault worth naming: the undershoot was *noted* in the nv2 acceptance and still shipped with the final — a noted miss on an owner-named dimension is not a closed miss.

## [1.6.3] — 2026-12-07

- Patch: color-match recipe gains a second option. Full per-channel quantile mapping nails the whole-frame numbers but amplifies a source image's own skin hue-ratio error (this run's cheek went to 209/181/183, discarded); when the source skin hue ratio is already off, use the gentle recipe instead (hue-preserving gamma lift + light channel gains + saturation trim) and judge by the local skin patch, not by whole-frame numbers matching. Failure case 13 gains its nv2 appendix: the hair-mass sentence failed to move the router's default volume, and "compact" shrank the earring — volume-class elements need relative-quantity relations, adjectives govern form, not scale.

## [1.6.3] — 2026-12-07

- Field patch, same case continued (failure case 13, sequels): (1) **Color-match direction check** (§2.5): a correction can sit inside every gate and still be wrong — the first gentle-recipe match pushed R/B to 1.400 against the original's 1.269 (Δ0.13, inside the 0.25 gate) and the whole frame read red; the owner caught it. Post-match acceptance now reports each metric's deviation *direction*, and a recipe's channel gains must be checked for their net effect on R/B before applying (red gain plus green cut is a systematic red push; the converged recipe used counter-gains, R×0.965/B×1.035 → R/B 1.280). (2) **Mass elements take ratio sentences, not adjectives** (§2.5 geometry): "slim and close" left hair mass untouched across two runs (59% vs the original's 50%); bulk quantities are written as ratios (side hair-mass width against face width). (3) **Single-item spec takes a relative-size anchor** (§1.19.4): adjectives govern form, not magnitude — rewriting the earring as a "compact stud" fixed its form and shrank it a size; specs now anchor size against a body part (earlobe, knuckle, pupil).

## [1.6.2] — 2026-12-07

- Field patch from the magenta-fur recreation (failure case 13): the new skill's first validation run passed every quantitative gate and all five non-negotiables, and the owner still caught five real misses — the gates' coverage was the blind spot. Three acceptance dimensions added to §2.5: (1) **Local skin sampling + anti-contamination compile rule** (color dimension): whole-frame tone numbers cannot see local skin — acceptance now samples cheek and shoulder patches against the original (value and blue share are the cool-porcelain criteria), and when a large saturated mass dominates the frame the prompt must carry a skin-isolation sentence (the skin keeps its own cool white, no environmental color bleed). (2) **Hair-mass share check** (geometry dimension): hair is a geometric quantity, not a texture word — audit registers the hair region's frame share, acceptance compares it (this run drifted +8.7 percentage points while whole-image review passed it). (3) **Nose relative scale** (portrait dimension): nose width against face width, tip size and highlight form are registered; a small soft nose needs explicit understated phrasing — "small and straight" reliably produces a standard sculpted beauty nose. The case also records a self-inflicted wording failure: "fully open yet resting low and heavy" is self-contradictory, and the model simply took "fully open".

## [1.6.1] — 2026-12-07

- Attribution pass (owner's order: absorbed work must name its sources — no silent borrowing). The README gains a full **Sources & acknowledgements** section crediting every external method this skill has absorbed across all versions — the GitHub projects (with links and licenses), the shared prompt systems and winning challenge prompts, the expert review, and the prompt-inversion research — with a matching note in the Chinese section; §1.6.9 now names its sources inline (Awesome-Nano-Banana-Prompts' per-subject elements registration, GenAI-Bench's compositionality taxonomy) instead of only pointing at the absorption record. Method-level absorption only, restated in the README: ideas re-implemented in this skill's own words and validated locally; no source code or prompt text is copied.

## [1.6.0] — 2026-12-07

- Overnight GitHub survey of sibling open-source projects (owner's order: take this skill as the base, absorb their strengths in batches, no check-ins needed). Two screening sweeps plus full-text reads of the two closest skills (LunarXuan/image-prompt-reverse, luozhilzh/image-prompt-reverse); full comparison and skip list in `references/absorbed-github-round-20261207.md`. Verdict up front: the analysis side here (measured extraction, count locks, gaze discipline, five-dimension acceptance) runs deeper than every sibling found — the genuine increments were engineering discipline and the evaluation toolchain, not analysis method. Six absorbed: (1) **Iteration freeze protocol** (new §1.22): before each rerun, declare the change list (1–2 root-cause sentences) and the freeze list (everything else); after editing, diff the new prompt against the previous version — any drift in a frozen section rolls back. Sourced from LunarXuan's revision mode plus liangdabiao/image-prompt-studio's field-level diff and freeze-rate reporting; the local wound it closes is Dunhuang R15, where a gaze-only fix quietly rewrote the lighting sentences and flattened the whole image. (2) **Multi-subject registration** (§1.6.9): every subject gets its own block — orientation, frame share, per-subject attribute list, relation sentences — attributes are never shared across subjects in one adjective sweep; multi-person work was the expert review's registered weak point. (3) **Named install registry for the missing metrics** (§2.5): the "not installed" placeholder now names the packages and what each one buys — pyiqa (LPIPS/DISTS/SSIM/PSNR), image-evaluator (ArcFace identity distance for the portrait dimension, DINOv2 similarity for structure), GroundingDINO (element counting and bbox IoU); installation stays gated on the owner's word and a calibration pass on already-final images. The same paragraph records the prompt-inversion finding (PH2P/PEZ line of research): a reverse prompt's embedding similarity to the original is a poor proxy for the generated image's similarity — embedding scores, if ever installed, are alarms only, never gates. (4) **Kelvin audit field** (§2.5 color item): alongside the R/B gate, the audit registers an estimated color temperature in Kelvin for attribution only — never written into the prompt (same rule as §1.9.2). (5) **Palette keep-out check** (§2.5): palette hex values are constraints, not content — acceptance now explicitly checks the generation did not draw the palette itself (swatch bars, color charts) into the frame, with a standing Negative line for design-flavored images. (6) **Acceptance question order** (§2.5 detail item, from VQAScore/DSG-style compositional checking): parent questions first (subject present? count right? position right?) — if a parent fails, downstream attribute questions (color/material/ownership) cannot pass; the five non-negotiables are scored as individual yes/no items, never waved through on overall impression. Not taken: luozhilzh's "stunning enhancement layer" (upgrading past the original conflicts with faithful recreation); the single-source-of-truth JSON intermediate (awesome-gpt-image-2 / image-prompt-studio) — real engineering value but a MAJOR skeleton change, recorded as a proposal for the owner rather than adopted overnight; fraction-of-frame phrasing (logged as an A/B variable); CLIP-interrogator vocabulary scoring (shelved); OCR text slots (already covered by the E-level evidence discipline).

## [1.5.4] — 2026-12-06

- Four increments absorbed from a third-party Chinese sectioned reverse prompt of the Qingjin image (the same original this skill iterated seven rounds on; take/skip record in `references/absorbed-qingjin-cn-20261206.md`). (1) **Makeup itemization** (five-dimension audit, expression item): foundation finish, blush placement/strength, eyeshadow family, eyeliner shape, lip color/gloss and contour/highlight points are registered as their own system instead of being folded into the Skin physiology line — fashion and portrait work was leaking makeup detail. (2) **Lighting-rig compile form** (§1.5.5): reading still runs on the highlight map, but studio-lit images may be compiled light by light — key (position + source form/apparent size + what it lights), fill (side + relative strength + job), rim (side + job) — alongside naming the lighting pattern: the pattern sets the character, the rig sets the execution. (3) **Pattern audit, seventh item — organization & termination** (§1.10.3): which body axis the pattern is organized around (center axis / waistline / neckline), the symmetry mode (mirror / axial / none), and how it terminates along the body (tapers to a point / disperses / stops at a structure line) — the Qingjin original's central taper is its structural signature, and motif + growth registration alone missed the organizing skeleton. (4) **Negative category sweep** (§1.6.8): draft the Negative by category — medium / face / hands & joints / worn-structure (bangles fused into skin, broken earring links) / pattern / proportion / image quality / background — the worn-structure category had never been written here and is exactly where fused-accessory failures come from. Not taken: their motif-source call (symmetrical scrollwork — the A-class misread AZURE disproved; the mineral/etching reading stands), count ranges instead of count locks, raw EXIF strings and quality tokens (against §1.9.2), and the English keyword tail line (duplicates the mode-91 lead summary).

## [1.5.3] — 2026-12-06

- **Gaze triple-check** (five-dimension audit, after the eye-line item) and **failure case 12 — the Dunhuang gaze misread**: the original's gaze is a *returning* one — face turned ~35° away, eyes turned back to the viewer through half-lowered lids. The extraction first read it as direct-to-camera, then overcorrected without re-reading the crop into "downcast, out of frame, lower right"; all 13 loop rounds were scored against the wrong target, and the Negative even banned the correct reading (`looking at camera, eyes meeting viewer, direct gaze`) — the error locked in three places at once (body sentence, geometry lock, Negative). The triple-check: (1) gaze direction is judged on the face crop only, with lid openness and eyeball return angle recorded as separate items — a turned head does not imply a turned gaze; (2) direction is written in both coordinate systems (frame coordinates and the subject's own left/right) — a bare "lower right" is unverifiable; (3) a corrected gaze requires a fresh crop read, never a pole flip, and any fix must land in all three places, with the Negative banning only the wrong readings (closed / fully downcast / averted), never the correct one. Field outcome: R15 patched the gaze but flattened the light and was rejected; R16 re-derived the full prompt with the winning round's method and the corrected gaze written in from the start — gaze and light both landed, owner-confirmed final.

## [1.5.2] — 2026-12-06

- **The quantitative gates are alarms, not the aesthetic verdict** (§2.5, owner's pick on the Dunhuang job): passing every tone/distribution/proxy number proves only "no measurable deviation" — beam direction, glow thickness, luminous silk and air are not measurable by any proxy in the kit. The lighting dimension of an acceptance report must carry its own by-eye conclusion next to the original, never just "all numbers pass". Field proof: the color-matched version pinned mean/median/R-B/saturation exactly to the original and scored 90, but the owner chose the 83-point native round as the final for one reason — "I like this one's light". The winning round won on beam and silk luminosity, precisely the part numbers cannot see. Scores advise; the owner's eye decides.

## [1.5.1] — 2026-12-06

- Dunhuang apsara iteration loop closed (13 generations, raw best 88 native / final raw 87 → 90 after the §2.5 percentile color match): five field upgrades landed. (1) **Lean compile** (§1.17): narrative feeds carry an attention budget — trimming a 9.4K feed to 7.3K while keeping every lock verbatim jumped the structural hit rate; iteration should raise lock density, not word count. (2) **Variance band** (§1.17): once a compile is locked, per-round scores oscillate in a ~8-point band on positional/texture micro-items; re-rolling the best compile unchanged is a legitimate iteration step when the misses are variance-class. (3) **Pinch-gesture phrasing** (five-dimension audit): "thumb pressing the side of the middle finger" rendered as a sword seal / V-sign six rounds running; "thumb and middle finger pinched tip to tip into a ring, index curving above" landed four rounds straight — contact geometry must be visualizable as a shape. (4) **Zone-split grade + median gate** (§2.5): one global "dim and murky" grade dragged the generated mean ~9 low across eight rounds (the original's brightness is carried by large luminous silk fields); grade sentences now name which zones are dark and which are bright. The median joins the luminance check as its own distribution gate (>10 alarms) — the closing round matched all three tone numbers yet sat +16 on the median until the percentile match pinned both. (5) **Cluster spread** (§1.19.4): a row of small items needs a span (share of frame width) plus per-item landing points, or the model clusters them at the knot (bell row: 21.5% vs the original's 21.3% once specified).
- Failure case 11 updated with the full loop ledger (65→73→82→82→78→80→84→88→85→80→80→83→87→90 after match) and the closing division of labor it proved: structure by prompt, distribution by color match.

## [1.5.0] — 2026-12-06

- New route discipline (§1.17, owner's order): prompts fed through the Imagifly / gpt-image sunburst route are compiled as narrative prose, never as mode-91 bracket-format long prompts — that route has a record of wholesale 400 rejections of bracket long prompts (Qingjin v4, 2026-12-05). The narrative compile must carry the identical lock set (inline coordinates, count locks, joint-by-joint pose, palette hex, geometry restatement, Negative, Signature); mode-91 remains the analysis/archive master and the feed format for other routes. Field note kept honest: on the Dunhuang job the bracket version ran fine once and the rejected submission was an older prose draft — the rule stands as the owner's standing call, with the mixed evidence recorded in failure case 11.
- Five-dimension audit: eye-line/gaze direction and forehead-ornament shape judgments from a thumbnail are void — both require an enlarged face crop before writing (Dunhuang v1 misread a downcast gaze as direct-to-camera and a flame-shaped huadian as a dot).
- §1.16: verify which submission a route error belongs to before classifying it — a first report is a lead, not an attribution.
- Failure case 11 (Dunhuang apsara): the six thumbnail misreads, three route execution misses (scale locks under-executed, grade adjectives under-executed, prop size needs a real-world comparator), and the misattribution incident.

## [1.4.3] — 2026-12-05

- Carry rule adopted (owner's order): no version component reaches two digits — a PATCH count of 10 rolls into MINOR. The four releases published past the old limit are renumbered: 1.3.10 → 1.4.0, 1.3.11 → 1.4.1, 1.3.12 → 1.4.2, 1.3.13 → 1.4.3. Alias tags v1.4.0–v1.4.2 point at the same commits as the old tags (kept for traceability); this entry is the renumbering record, and the rule text is updated in the preamble above and in §1.18 of the skill body.

## [1.3.13] — 2026-12-05

- Focus-center lock for portraits (§1.9 + §2.5): the focal plane is registered at extraction and pinned to the subject's eyes in the prompt — both eyes tack sharp, falloff starting behind the ears; foreground and background blur may frame but never steal focus. Acceptance gains an eye-sharpness cross-check: Laplacian variance of the eye band must lead the other facial-feature regions and stay above ~70% of the original's reading (red-garden baseline: original 1369 vs lips 115 / hair 622; v2 1012 — position right, total sharpness dragged down by overall softening).

## [1.3.12] — 2026-12-05

- §2.5 tone cross-check extended with two atmosphere proxies: highlight-shoulder width (share of pixels in the 230–255 band; gap >2 pts alarms — a narrow shoulder means hard-clipped highlights and thin glow) and background shadow floor (p10 of background dark areas; gap >15 alarms — a floated floor means grey, airless background). Same field case: the red-garden v2 measured 2.8% / 61 against the original's 6.8% / 21; after color matching it recovered to 4.7% / 32 — most of the way, not all, and recorded as such. A note separates face micro-contrast (texture, style dimension) from light softness so the two are not conflated.

## [1.3.11] — 2026-12-05

- §2.5 color dimension gains a mandatory measured cross-check ("tone trio"): luminance distribution (mean gap >8 alarms; median and near-white/near-black read together), color temperature as channel-mean R/B ratio (gap >0.25 fails), and mean saturation (gap >15 fails). Any breach fails the color dimension — fix by post color-matching first, re-prompt only if that does not converge; eyeball-only tone approval is banned. Field case: the red-garden v2 passed six structural checks while all three numbers were off (117.4 / 2.56 / 108 vs the original's 107.5 / 1.83 / 66), caught by the user, not the checklist. Failure case 10 records it.

## [1.3.10] — 2026-12-05

- Versioning rule completed: tag/Release policy added, missing tags v1.3.2–v1.3.8 backfilled, and a pointer to the rule added at the head of §1.18 in the skill body.

## [1.3.9] — 2026-12-05

- Adopt the versioning rule above (governance only, no change to prompt behavior).


## [1.3.8] — 2026-12-05

Learned from a peer reverse-engineering of the same teal image (AZURE ORNAMENT V2.0), whose author repaired the pose and extended the design into a full system:

- Pattern audit gains a first check: vocabulary source (mineral strata / botanical / geometric / heraldic) before any motif is named — seven local versions fought "damask" because the source vocabulary was misread.
- System counting now starts with a negative-space judgment: is the skin area a garment cut-out's empty space or a pigment carrier? (The abdomen was fabric bands plus negative space, not body paint.)
- New §1.21 repair & extension layer: pose repairs must be declared item by item; series work may extend unseen sides as marked inference, kept out of the single-image fact layer; garment design DNA complements Style DNA; palette entries gain role assignments.

## [1.3.7] — 2026-12-05

v6 crop-level review — what full-frame checks missed, crops exposed:

- Density registration gains unit specification: count and distribution were right, but the bangles came out as seven thick rings instead of fifteen-plus thin wires.
- Body paint locks a third item: composition mode (filled forms vs. outline work and their ratio) — v6 overshot from coarse leaves to pure line fronds; the original is filled forms with fine silver outlining.
- Pattern audit gains color-layer composition: how many color layers the pattern has and what each layer does (the original has four; v6 flattened to two).

## [1.3.6] — 2026-12-05

v6 two-route field review of the teal-pattern portrait:

- Negative-only prohibitions fail for decorative openings: "no shoulder cut-out" did not stop an extra shoulder cut-out on either route. Cut-out closure must be a positive continuity sentence (solid, unbroken upper-arm fabric; skin shows only at the elbows).
- Same-prompt cross-route comparison: Sparkles landed 4 of 5 new registrations; Imagifly (route recovered) ran the same prompt but weaker across the board — pattern back to mirrored damask, heavier paint, larger sheer panels, greyer tone. For long bracket prompts of this family, Sparkles executes a tier stronger; the line's final is the Sparkles v6.

## [1.3.5] — 2026-12-05

v5 field review of the teal-pattern portrait — the geometry locks held; five registration dimensions were still missing:

- Density now registers three things: amount, distribution span, and rhythm against the carrier (bangles written as merely "dense" fused into a solid metal cuff).
- Pattern audit gains a fifth item: growth mode (organic vine flow vs. mirrored geometric repeat).
- Scope locks must carry an area magnitude, not just a body-part name (the sheer zone still spread).
- Cut-outs are negative-space elements: counted, positioned, and closed with "only N", with a matching Negative entry.
- Body paint additionally locks line weight and two-color allocation.

## [1.3.4] — 2026-12-05

Learned from Murkhvail_I's "GOLDEN LIGHT TRAILS V6.0" — a non-entry recreation study of the Dec 1 challenge round, written as a full digital post-production pipeline rather than a single prompt:

- §1.20 added — five rules absorbed as supplements:
  1. **Medium blend ratios** — mixed-media images register a blend (dominant medium + secondary shares and duties) instead of a single medium verdict; ratios live in the analysis/preset layer, prompts get duty sentences, not percentages.
  2. **Effect provenance law** — every effect (light trails, ghosting, bloom, particles) must be a transformation of named existing image content; sourceless glowing entities are banned.
  3. **Directional ghosting technique card** (`references/directional-ghosting-card.md`) — anisotropic smearing, four-layer residue decay, per-zone path configuration, full-tonal-range color sourcing, three sharpness tiers; includes the owner's tuned preset for this style.
  4. **Post-pipeline ordering** — effects first, protected-detail recovery last.
  5. **Material identity lock** — materials carry a no-conversion list; material identity outranks all optical enhancement.
- §2.5 acceptance gains a §1.20 checklist item (effect provenance + material conversion check).
- Deliberately NOT absorbed: the percentage weight tables and ±% grading numbers throughout the source (same open A/B variable as prompt-embedded coordinates), and its 45-section format.

## [1.3.3] — 2026-12-05

Learned from the winning prompts of the owner's X "Daily Recreation Challenge" (7 rounds, Nov 20 – Dec 5; winners scored 88–92% on blind text-only recreation):

- §1.19 added — four rules absorbed as supplements (the six-layer structure and mode-91 format remain canonical):
  1. **Priority tiers + closing geometry lock** — mark 2–3 constraint blocks as top priority; end the prompt with a short paragraph that restates geometry only, before the Negative.
  2. **Same motif, separate systems** — when one motif appears in multiple places or one garment carries multiple pattern/material systems, register each instance with its own material, scale and scope ("same design vocabulary, independent materials"); a single summary phrase gets merged by the model (damask-wallpaper failure).
  3. **Joint-by-joint pose registration** — every limb gets direction, end position against a reference object, and end state (fingers individually or grouped); summary words like "extended" read as pointing.
  4. **Density up front** — density/quantity words for key ornamentation live in the subject block, never sunk into trailing qualifiers.
- §2.5 acceptance gains a §1.19 checklist item.
- Deliberately NOT absorbed: writing percentage coordinates into the prompt itself (the 88% coordinate-lock entry does this throughout) — it conflicts with the mode-91 rule that measurements stay in the audit layer; logged as an open A/B variable in `references/absorbed-challenge-winners-20261205.md`.

## [1.3.2] — 2026-12-05

Field lessons from a side-by-side audit of the teal-pattern portrait (original vs. generated):

- Pattern audit added to garment engineering (motif system / scale / repeat mode / zoning) — a generic "baroque pattern" defaults to damask wallpaper.
- Finger-by-finger gesture registration + geometric orientation locks for signature limbs — "fingers extended" alone reads as pointing.
- Attribute scope locks + body-paint locks (§1.6.7): local attributes must carry scope ("only the upper-arm panels are sheer"), and body paint must lock pigment color, surface quality and layout — unqualified "body paint" defaults to a black tattoo.
- Case logged in `references/failure-cases.md`.

## [1.3.1] — 2026-12-05

- Removed the ≤3000-character cap on mode-91 prompts (owner's call): prompts are written at full extraction depth, never trimmed for length.

## [1.3.0] — 2026-12-05

Complete expert review integrated (the first transfer was truncated at §7; the full text added the color/CG details, the five-dimension acceptance model, and the system-level protocols).

- Color science rewritten to the full text: four-layer color structure (global / regional / subject / material) with the ten-relation checklist.
- §1.9.8 CG rendering-pipeline audit (PBR attributes), gated on the medium verdict — never applied to real photographs.
- Evidence tiers upgraded to E1–E4 (directly visible / measured / professional inference / aesthetic reading); prompts build on E1–E2 only.
- §1.14 Constraint arbitration by task type (faithful recreation / identity consistency / style transfer / local edit — each with its own priority order).
- §1.15 Dynamic module scheduling by medium and task.
- §1.16 Two engines (forensics vs. reconstruction): errors are classified before fixing; three reconstruction paths (text-only / reference-conditioned / partitioned rebuild).
- §1.17 Per-model adaptation protocol (skeleton; GPT is the proven path, others marked unverified).
- §1.18 Failure-case database + A/B protocol; `references/failure-cases.md` seeded with five historical cases.
- §2.5 acceptance upgraded to five similarity dimensions + 100-point record + critical-structure veto gates.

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
