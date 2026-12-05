# MJ 基调预设（MJ Tone Preset）

用户 2026-11-13 在 Imagifly 工坊旁聊定版（赛博古风异瞳图三版迭代的收官口径）：
**后续遇到类似的图（CG/半写实美人肖像、古风华丽向）、或用户点名要求时，默认加上这个基调。**

## 基调定义（三层，按序叠加）

1. **MJ 厚涂写实层**：Midjourney v7 式 painterly photorealism——细节密度拉满（金工、刺绣丝线、发丝逐根可辨）、瓷肌带油画光泽与真实质感、电影级明暗对比＋暖金边缘光＋轻微体积光、色彩浓润微饱和、淡淡胶片颗粒。
2. **调和层（关键，别过头）**：MJ 的浓重只取一半，与干净透亮的 gloss 清透感对冲——画面要润、不要脏；要厚、不要糊。v1 的清 × v2 的浓，取中间值。
3. **朦胧梦幻层**：整幅罩一层柔雾——灯笼/金饰高光带 bloom 光晕、背景光斑梦幻化、空气里有细小光尘与花瓣微粒、阴影轻轻抬起、高光带粉彩暖意；**脸与眼睛保持锐利清晰**，只让画面边缘融进雾里。默认柔雾级（非大雾），用户说「更梦」再加档。

同时默认附带**人体结构优化**（用户同日第二令）：托腮/手部手指根数、长度比例、关节自然；颈肩线平顺；机械/道具关节按人体骨骼对位；躯干线条平滑、无拉长融合。

## 用法

- 已有成品图要加基调：走**底图编辑**（Imagifly CLI `image generate --reference <成品图>`，gpt-image-2，3 分/张）；有「清版＋浓版」两张时双参考一起喂做调和。
- 新图从零生成：在正词风格段直接写入下面三段英文模块。
- 身份锚点（人物、姿势、构图、服装、配色）在编辑时一字不动，只换渲染与氛围。

## 可复用英文模块（原文存档，2026-11-13 实证有效）

MJ 层：
> re-render with a strong Midjourney aesthetic — rich painterly photorealism, hyper-detailed textures and moody cinematic light, like a flagship Midjourney v7 render. Push the Midjourney signatures hard: intricate micro-detail in the gold filigree, embroidery threads and hair strands; luminous porcelain skin with fine realistic texture and a painterly sheen; deep cinematic chiaroscuro with warm golden rim light and gentle volumetric glow; rich, slightly saturated color grading, soft film grain, dreamy festive atmosphere, shallow depth of field.

调和＋梦幻层：
> Fuse into one balanced rendering, halfway between a clean luminous gloss version and the rich painterly version: keep the clean, luminous gloss and crisp freshness, and the rich painterly detail, warm golden grade and cinematic depth. Add a hazy dreamlike atmosphere: a soft veil of mist and diffused glow over the whole scene, gentle bloom on the highlights, dreamy out-of-focus light orbs, fine floating light motes and petal dust drifting in the air, slightly lifted soft shadows and a tender pastel warmth in the highlights; the face and eyes stay sharp and clear while the edges of the frame melt into the haze. Ethereal, romantic, half-awake mood.

结构层：
> Optimize the human structure throughout: natural, well-proportioned anatomy with a graceful neck and smooth shoulder line; hands anatomically correct — five fingers with natural length ratios, believable knuckles and joints, relaxed elegant curvature, nails following the finger direction; arms connecting to the shoulders at natural angles with correct elbow placement; torso lines smooth and natural, collarbones subtle and symmetric, no warped proportions, no stretched or fused forms anywhere.

Negative 追加：`harsh contrast, oversharpened, plastic CGI look, flat game render, deformed hands, extra fingers, fused fingers, distorted anatomy, warped proportions`

## 实证样本（2026-11-13，Imagifly gpt-image-2，每版 3 分）
- v1 清版 `imagifly_cyber_gufeng_cli_v1.png` → v2 浓版 `imagifly_cyber_gufeng_cli_v2_mj.png`（MJ＋结构）→ v3 定版 `imagifly_cyber_gufeng_cli_v3_blend.png`（双参考调和＋柔雾）
- 词正本：`imagifly_cyber_gufeng_prompt_v2_mj.txt`、`imagifly_cyber_gufeng_prompt_v3_blend.txt`（~/workspace/your_files/）
