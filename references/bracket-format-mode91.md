# 紧凑括号体 · GPT Image 复刻规格（mode-91，2026-10-28 学自用户范文定版）

来源：用户提供的另一工作流（Hermes cgfan profile mode-91）对夜市侠女图的反推成品 + 摘要说明。本规格为 GPT Image 纯文生图复刻的**新默认格式**，取代全大写分段散文体。

## 一、提示词结构（一个代码块，自上而下）
0. **标题行（2026-11-12 用户固化）**：代码块第一行固定为 `Image generation prompt:`，其后才是总述行。
1. **总述行**：画幅 + 风格 + 主体一句话 + 场景 + 光色对位 + `One subject.`（如 `Ultrawide 2.2:1, photorealistic cinematic, young swordswoman turning back over shoulder in lantern-lit night market, warm lantern glow vs cold blue night. One subject.`）
2. ****：机位/视角、主体位置与占比（坐标百分比内联：face at 41% width, 38% height, 30% frame height）、背景占比、关键道具位置、景深一句话
3. ****：脸型与五官短语 + 表情定调句（神态 + 题材化比拟，如 `calm, aloof, quietly alert — like a skilled swordswoman assessing her surroundings`）+ 眼神落点 + 发丝在脸上的状态
4. ****：发型质地与动态、服装逐件（款式/穿法/材质/颜色变化）、配饰有无（无也写明 No jewelry）、武器/道具只写可见部分
5. ****：身体朝向、重心、只动了什么（only head and neck rotate back 类句式）、动作连续性一句
6. ****：场景元素按方位列举 + 虚化程度 + `No readable text. No other people.`
7. ****：光源逻辑、光在脸上的分割、背景明暗分布 + `Palette:` 一行 hex 色板（6–8 色，命名+色值）
8. ****：风格定位、材质三件（皮肤/发丝/布料各一句）、锐度落点、雾化/空气一句
9. **Negative:** 一行名词清单，按片取用：second person, drawn weapon, readable text, watermark, logo, anime, cartoon, oversaturated, plastic skin, extra limbs, centered, full-body, focused background
10. **Signature:** `Add the exact watermark "AI art gallery | @sandmrk" at the bottom center. Montserrat Regular, pure white, slightly expanded letter spacing (+1.5px), medium-small size (2% of image height), maximum 25% image width, positioned 10% above the bottom edge. Crisp, elegant, consistent typography. No shadow, outline, glow or background.`（2026-11-02 用户改版全文，覆盖此前 "small white Montserrat bottom center" 简版：新增字距 +1.5px、字高 2% 图高、最大宽 25% 图宽、距底 10% 图高、明确无阴影/描边/发光/背景。字体 Montserrat 系 2026-10-30 拍板，对照图 `~/workspace/user/files/watermark_font_options.png`。本机 PIL 烧字同步执行此规格：纯白无阴影，字高=图高×2%，超 25% 图宽时等比缩小，基线距底 10% 图高，逐字 +1.5px 字距排版。GPT Image 文字渲染已实测可用、字形无走样，见 SKILL.md GPT 专项知识；长文字仍有走样风险）
11. **声明行已取消（2026-11-12 用户令去掉并固化）**：不再在代码块末尾加 `This is a reverse-engineered prompt; ...` 解释句；代码块以 Signature 行收尾。

写法：全段电报式短句、名词短语为主，不写叙事长句、不编画外故事；坐标只进 Composition（Character 段可重述关键落点）；全词不设字符上限——按全量提取写满，不为字数精简删减已锁定的约束（2026-12-05 用户令去除原 ≤3000 字符限制）。

## 二、交付物（提示词之外另附）
- **策展笔记**：中文三段式诗意叙事，≤150 字，单独一个代码块。三段分工参考范例：①人物与光影关系一句 ②服装/动作/表情一句 ③背景与意境收束一句
- **变体（并入策展笔记，去模板化修正 2026-11-01）**：2026-10-29 用户定 — 「改一个词」变体不再单独写在代码块外的聊天正文里，而是并入策展笔记代码块内：笔记正文后空一行，以「改一个词：X→Y，……」起行收尾（如把"白色游侠袍"换成"黑色夜行衣"，画面从清冷变神秘），只改一个变量；块外只留一句是否出变体版的询问。**2026-11-01 去模板化修正**：每帖必带变体＋同款起行＋块外选择题询问，三件连用已成模板指纹（算法降权风险），改为——变体只在真有好想法时给（约半数帖子不给）；给时轮换说法与位置（改词/改时段/改景别/换一个元素皆可，不必都叫「改一个词」）；块外的「要不要出变体版」询问取消默认，只在变体想法确实强时才问一句，且问法每次换。

## 三、读图纪律（与范文的「核心调整」对应，写词前先过）
1. **眼神先判直视**：落点先分直视/斜视/垂目；直视写 `eyes meet viewer directly with clear deep gaze`，不把平视误读成眉下上视
2. **发丝按证据**：只写可见状态（自然飞扬/随风轻拂/分组垂落），不预设沾湿、潮气、赶路感等无据质感
3. **气质不编叙事**：表情 = 可见神态 + 题材定位（清冷/沉静/警觉/侠女），不写"被叫住的旅人"式画外故事
4. **情绪与意境分离**：人物情绪（人物的）与画面意境（画面的）分开各写一句，互不借用

## 四、氛围五要素（Lighting/Rendering 落词前自查）
配色（hex 色板齐）/ 虚化（背景溶解层次）/ 柔光（光在脸上的分割方式）/ 雾化（空气层一句话）/ 意境（题材化收束词）

## 五、格式审核（交付前）
- [] 提示词无字符上限：全量提取写满，未为字数删减任何已锁定约束
- [] 策展笔记 ≤150 字、三段式
- [] 两个代码块（提示词 + 策展笔记）
- [] 策展笔记：变体按去模板化修正执行（有真想法才给、说法轮换；块外不另写变体正文、不默认附选择题询问）
- [] 第一行是 `Image generation prompt:`、末尾无反推解释声明行（以 Signature 行收尾）

## 六、范例（夜市侠女图，2026-10-28 定版，全文）
```
Ultrawide 2.2:1, photorealistic cinematic, young swordswoman turning back over shoulder in lantern-lit night market, warm lantern glow vs cold blue night. One subject.

Three-quarter back view, left of center, face at 41% width, 38% height, 30% frame height. Right 55% background: lantern orbs receding into blur. Dark sword hilt at 24% width, low unraised. Camera shoulder height, telephoto, shallow DOF.

Young woman, oval face, soft jaw, pointed chin, warm night light on skin, satin sheen. Dark brown eyes, smoky eyeshadow, defined lashes, straight strong brows. Lips muted dark red, closed, no smile. Expression: calm, aloof, quietly alert — like a skilled swordswoman assessing her surroundings. Body walking away, head turns back over shoulder, eyes meet viewer directly with clear deep gaze, brows level. Loose black strands naturally fall across forehead and cheek, wind-swept, not damp.

Very long black hair, half tied back half loose, natural flowing texture, strands blowing gently in night breeze, edges rimmed gold by lantern light. Plain white wandering swordsman's robe, wide sleeves, dark teal-black cross-collar inner layer, matte fine-woven cloth, white warmed to pale gold. No jewelry, no embroidery — understated elegance. Sword shows only plain dark hilt, short cord wrap.

Torso faces away toward street depth, shoulders three-quarter back, weight shifting forward mid-step. Only head and neck rotate back, chin level, face meets lens across shoulder. Arms unemphasized, sword low behind. Turn continuous through spine and neck.

Old-town night market: wooden shopfronts dim left, blurred signboard top center, strings of paper lanterns receding right into warm orange bokeh. Far street and lower right carry cold blue-grey shadow, wet stone sheen. No readable text. No other people.

All light from lanterns. Large lantern group behind right blooms warm orbs, rims hair and shoulder gold. Nearer lantern throws diagonal warm patch across left cheek and jaw, rest of face in cool blue shadow — warm and cold divide face. Background left amber-brown, right blue-grey night. Palette: lantern amber #E8A04C, night blue #33455C, shadow brown #241A14, robe white #E9DCC8, hair black #14100E, lip red #8E4A42, skin highlight #D9A37E.

Photorealistic cinematic, filmic grain-free: skin fine satin, hair natural flowing strands with specular edges, cloth matte weighty. Sharpness on eyes and face strands; lanterns and street dissolve into layered bokeh, air carries faint night haze.

Negative: second person, drawn weapon, readable text, watermark, logo, anime, cartoon, oversaturated, plastic skin, extra limbs, centered, full-body, focused background.

Signature: Add the exact watermark "AI art gallery | @sandmrk" at the bottom center. Montserrat Regular, pure white, slightly expanded letter spacing (+1.5px), medium-small size (2% of image height), maximum 25% image width, positioned 10% above the bottom edge. Crisp, elegant, consistent typography. No shadow, outline, glow or background.
```
策展笔记范例：
她背对镜头站在夜市，头转回来，眼神清澈而深邃。灯笼暖光打在左脸，右脸沉入冷蓝阴影，两个世界在她脸上交汇。白色游侠袍朴素，发丝随风轻扬，剑柄低垂。表情清冷而警觉，像江湖中独行的侠女。身后灯笼化成暖橙光斑，木招牌模糊不清。那一刻的回眸，是侠客沉静，也是江湖疏离。
变体提问范例：试着改一个词：把"白色游侠袍"换成"黑色夜行衣"，画面就从清冷变神秘——你更喜欢哪个版本？
