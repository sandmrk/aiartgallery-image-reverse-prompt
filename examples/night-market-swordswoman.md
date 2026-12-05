# Worked example — Night-market swordswoman

**Input**: a reference image — a young swordswoman in a white robe turning back over her shoulder in a lantern-lit old-town night market, warm lantern glow against cold blue night.

**What the workflow does with it** (condensed):

- **Visual core**: the turn-back glance across the shoulder, split warm/cold light on one face, lanterns dissolving into bokeh behind her.
- **Element audit**: one subject only; sword shows *hilt only*, low and unraised; lanterns in strings receding to the right; no readable text anywhere.
- **Key locks**: face position and frame share measured in the audit (kept internal — the prompt itself uses natural wording); light divides the face diagonally, warm on the left cheek, cool shadow on the rest; hair rimmed gold by the lanterns behind.
- **Style DNA (single image, no archive needed)**: must-keep = warm/cold face split, gold-rimmed hair edges, layered lantern bokeh, matte cloth against glowing background, cold blue-grey shadow side. Forbidden = drawn weapon, readable signage, daylight balance.

**Output** (exactly what the skill delivers — one code block):

```text
Image generation prompt:
Ultrawide 2.2:1, photorealistic cinematic, young swordswoman turning back over shoulder in lantern-lit night market, warm lantern glow vs cold blue night. One subject.

Three-quarter back view, left of center, face turned fully toward camera. Right half of frame is background: lantern orbs receding into blur. Dark sword hilt low at her side, unraised. Camera at shoulder height, telephoto compression, shallow depth of field.

Young woman, oval face, soft jaw, pointed chin, warm night light on skin, satin sheen. Dark brown eyes, smoky eyeshadow, defined lashes, straight strong brows. Lips muted dark red, closed, no smile. Expression: calm, aloof, quietly alert — like a skilled swordswoman assessing her surroundings. Body walking away, head turns back over shoulder, eyes meet viewer directly with clear deep gaze, brows level. Loose black strands naturally fall across forehead and cheek, wind-swept, not damp.

Very long black hair, half tied back half loose, natural flowing texture, strands blowing gently in night breeze, edges rimmed gold by lantern light. Plain white wandering swordsman's robe, wide sleeves, dark teal-black cross-collar inner layer, matte fine-woven cloth, white warmed to pale gold. No jewelry, no embroidery — understated elegance. Sword shows only plain dark hilt, short cord wrap.

Torso faces away toward street depth, shoulders three-quarter back, weight shifting forward mid-step. Only head and neck rotate back, chin level, face meets lens across shoulder. Arms unemphasized, sword low behind. Turn continuous through spine and neck.

Old-town night market: wooden shopfronts dim on the left, blurred signboard top center, strings of paper lanterns receding right into warm orange bokeh. Far street and lower right carry cold blue-grey shadow, wet stone sheen. No readable text. No other people.

All light from lanterns. Large lantern group behind right blooms warm orbs, rims hair and shoulder gold. Nearer lantern throws diagonal warm patch across left cheek and jaw, rest of face in cool blue shadow — warm and cold divide the face. Background left amber-brown, right blue-grey night. Palette: lantern amber #E8A04C, night blue #33455C, shadow brown #241A14, robe white #E9DCC8, hair black #14100E, lip red #8E4A42, skin highlight #D9A37E.

Photorealistic cinematic, filmic and grain-free: skin fine satin, hair natural flowing strands with specular edges, cloth matte and weighty. Sharpness on eyes and face strands; lanterns and street dissolve into layered bokeh, air carries faint night haze.

Negative: second person, drawn weapon, readable text, watermark, logo, anime, cartoon, oversaturated, plastic skin, extra limbs, centered, full-body, focused background.

Signature: Add the exact watermark "AI art gallery | @sandmrk" at the bottom center. Montserrat Regular, pure white, slightly expanded letter spacing (+1.5px), medium-small size (2% of image height), maximum 25% image width, positioned 10% above the bottom edge. Crisp, elegant, consistent typography. No shadow, outline, glow or background.
```

**Notes**

- The Signature line is the maintainer's own watermark spec — replace it with yours, or delete the line entirely.
- Notice what is *not* in the prompt: no percentages or coordinates. The measurements were taken during the audit and converted into natural wording ("left of center", "right half of frame"). That is deliberate — see §"Prompt wording" in `SKILL.md`.
