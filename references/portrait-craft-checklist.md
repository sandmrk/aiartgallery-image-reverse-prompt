# 人像工艺检查表 — 结构 / 构图 / 色彩 / 光影 / 审美（提示词写作与验收用）

2026-11-13 用户令学习后立此表。凡人物图（生图、复刻、底图编辑），写词前过一遍「写进词的句子」，交付前过一遍「验收眼」。数字都是行业通行口径（Loomis/Proko 头身比体系、人像摄影构图与布光通识、Itten/Goethe 色彩权重），不是审美偏好。

## 一、人体结构（写词默认带，验收逐项对）

写进词（Anatomy 段或总述）：
- `natural well-proportioned anatomy on an eight-head figure; shoulders about two head-widths across; elbows level with the natural waist, wrists level with the hip joints, fingertips reaching mid-thigh when arms hang`
- 颈肩：`a graceful neck about half a head long, trapezius sloping gently, collarbones subtle and level`
- 躯干：`ribcage and pelvis as two masses with a real waist gap between them; shoulders and hips counter-tilted in a natural contrapposto S-curve`

验收眼（AI 最常翻的车）：
- 肘跑到腰以上（臂像断的）或腕跑到大腿中段以下（臂被拉长）→ 不合格
- 肩宽明显超过 2.5 头宽或窄于 1.5 头宽 → 不合格
- 脖子长过 1 头或短到头直接坐肩上 → 不合格
- 肩线与胯线同向平直（像衣架）→ 姿势死板，词里补 contrapposto

## 二、手与脸（特写/半身必查）

写进词：
- `hands the length of the face from chin to hairline; palm about as long as the middle finger; middle finger longest, index and ring nearly equal, the little finger reaching only the top joint of the ring finger; knuckles on a gentle arc, never a straight row; each finger three tapering segments, the thumb two`
- 脸：`eyes on the horizontal midline of the head; the face in three equal thirds — hairline to brow, brow to nose base, nose base to chin; one eye-width between the eyes, five eye-widths across the face`（2026-11-13 补两锁：**鼻翼宽 ≈ 两眼间距、唇宽 ≈ 双瞳间距**，`the nose wings as wide as the gap between the eyes, the mouth as wide as the distance between the pupils, the facial midline true and symmetrical`）
- 解剖计数锁（复杂姿势时 Pose 段加一行，模板见 `references/absorbed-prompt-craft-20261113.md`）：肢体与手指数目正向数清＋负向排净；承重点写明压陷，防悬浮。**计数锁之外还要给每条手臂派活**（哪条臂、什么路线、哪只手、干什么），只写总数时模型会把一个动作拆成两只手（2026-11-13 回眸图三臂实证）。
- **面部标志点相对量登记（2026-12-07 增补，源 ChatGPT 玫红单评审二轮复核）**：脸型不许只写形容词组合——逐项登记相对量：颧宽→颌宽的收束比（下颌收窄的速度）、眼距与单眼宽之比、鼻长占脸长之比、下巴长宽比、上下唇厚比。落词把比值转成关系句（jaw narrowing quickly below the cheekbones 一类），验收裁脸时按登记逐项对。脸「略宽略圆」这类整体漂移，根源常在收束比没登记。
- **交付前计数验收（2026-11-13 立，源于同单漏检）**：复杂姿势成图交付前必须逐个数清臂、手、腿、足的数目（亲眼数＋必要时计数工具复核），数目不对不许交付、不许用「看着还行」过关。

验收眼：
- 手明显大于脸或小于脸的 2/3 → 不合格（AI 常把手画小）
- 四指等长、指节排成直线、小指和食指一样长 → 不合格
- 眼睛画到头高 1/3 处（发际线以下立刻是眼）→ 脸比例崩，不合格

## 三、构图（Composition 段落词，别只写坐标）

写进词：
- 眼线定位：`the eye line sits on the upper third of the frame`；留白：`modest headroom, about 5-8% of the frame above the head (or a deliberate crop into the hair for intimacy)`
- 视线空间：三七脸/侧脸时 `more space in front of the face than behind it, in the direction of her gaze`
- 裁切铁律：`the frame cuts between joints — mid-chest, mid-thigh, mid-forearm — never through the neck, wrists, elbows, knees or ankles; hands and feet either fully in frame or decisively out`
- 动势：`a diagonal flow through the figure` / S 曲线（见一）；主体占位给主导眼一个三分法交点

验收眼：裁切线正落在手腕/肘/膝上（像截肢）、头顶留白超过 15% 人物下沉、视线撞框边无空间 → 构图不合格。

## 四、色彩（Palette 句要给角色分工，不许只报颜色名）

写进词（四角色＋权重，60-30-10 起步、双色权重 75/25）：
- `palette with clear roles: a dominant ground (about 60-70%), a supporting subject color (25-30%), one small accent (5-10%) — nothing else competes`
- 和谐型先选一：互补（张力、主体跳）/ 类似色（柔和统一）/ 三角（活泼需控量）/ 单色（高级安静）
- 冷暖纵深：`warm subject against a cooler, receding background so the figure steps forward`（teal-and-orange 的原理）
- 肤色保护：`skin tones stay clean and luminous, no strong colored surface reflecting onto the face; saturation held back on skin, pushed only on the accent`
- 虹膜呼应：特写可让背景或配饰与虹膜同色或互补，点名写

验收眼：三种以上高饱和色抢戏、肤色被环境色污染发绿发灰、点缀色面积过大与主体争主角 → 色彩不合格。

**Selin 第 1 课增补（2026-11-14 吸收，笔记存 video/prompt-craft/selin_color_lesson1_study.md）**：
- **明暗归块先于配色**：写词先定基调（浅/中/深）与对比（拉满/收窄）；**暗场图留一个亮口**（受光皮肤/一片纱/一道缎面窄高光），**浅色图钉一颗黑钉**（腰带/头发/鞋等一处真深色）。人与紧邻背景必须差出一档明显灰度，只靠色相区分＝不合格。
- **色相家族 ≤2**：黑白灰米、金银、肤色不计；同色相深浅算一家。Palette 句先数家族再报颜色。
- **天生明度**：黄不许压暗（压暗必脏，深暖改用棕/焦糖/驼）；绿可放心压暗（墨绿/祖母绿）；蓝紫天生深；红压暗走酒红、提亮走粉但忌粉＋大面积＋多色。
- **面积四档**（替代 60/30/10 的细化口径）：底色 40–60 / 主色 20–40 / 辅色 10–15 / 点睛 3–8；最鲜的颜色面积最小、落在视觉重心（唇/锁骨/腰线/手）；**同一强色出现两次**（如墙＋腰带）才算设计。
- **贴脸浅色用骨白/米白/香槟，不用纯白**（纯白衬得肤色暗黄）；深色＋冷色邻肤最显气色（深推亮、冷推暖）。
- **降鲜只降鲜艳、保住明暗差**；永远不往肤色里加灰。
- 验收加两查：①**眯眼测试**——把成图缩小看，只剩 2–3 块大明暗、人站在块交界上才算归块，缩成麻点＝明暗太碎；②**溢色测试**——放大看脸的暗部（鼻翼、下巴下、眼窝），染上青绿/紫红等环境色＝不合格。

## 五、光影（Lighting 段必须点名布光型，不许只写 cinematic light）

五型选一并写明签名特征：
- **Butterfly/Paramount**（美妆、华丽正面）：`butterfly lighting — key high and straight in front, a small symmetrical shadow under the nose, cheekbones lit from above`
- **Loop**（最稳默认、自然讨喜）：`loop lighting — soft key 30-45 degrees to one side and slightly above eye level, a small loop shadow from the nose that does not touch the cheek shadow`
- **Rembrandt**（绘画感、戏剧）：`Rembrandt lighting — key about 45 degrees to the side and high, a small triangle of light on the shadow-side cheek, no wider than the eye, no longer than the nose`
- **Split**（硬朗、图形感）：`split lighting — key at 90 degrees to the side, half the face lit, half in shadow`
- **Broad/Short** 修饰：亮面朝镜头＝broad（平滑）、暗面朝镜头＝short（显瘦立体），按脸型选
- 眼神光铁律（所有型通用）：`a clear catchlight in each eye at 10-11 o'clock (or 1-2)`；无眼神光＝死眼，与神态防呆滞规则同罪
- 光比用词：柔和 2:1–3:1、经典人像 4:1、戏剧 8:1，写 `a gentle 3:1 lighting ratio` 之类
- 轮廓光与背景分离：`a warm rim light separating her from the darker background`

验收眼：鼻影形状对不上所写布光型、双眼无眼神光、脸与背景糊成一片无分离 → 光影不合格。

## 六、审美总纲（落笔前自问，五问）

1. **焦点唯一**：第一眼落点只有一个（通常是眼），其余元素按主次排队；两个同等亮的点＝打架。
2. **减法**：每多一个元素先问它抢不抢焦点；抢就降饱和、降亮度、推虚、推出框。
3. **呼吸**：主体四周留负空间，密处（发饰、刺绣）与疏处（雾、虚化背景）成对出现。
4. **势**：画面有一条主导线（对角/S 曲线/视线方向），所有次级线条顺势不逆势。
5. **真**：质感服从媒介——写实靠微观纹理（毛孔、发丝、织物经纬），CG 靠材质分工（金属/瓷/纱各写各的光泽行为），不许全场一种塑料光泽。

## 七、质感（肤感与面料：写光在材质上长什么样，2026-11-19 增补，源 Selin 第 2 课）

总纲：不写材质名＋形容词，写「什么光打在什么材质上、呈现什么细节」。一眼假的元凶是硅胶皮＋塑料衣，多半是词里写了「完美无瑕/光滑」把毛孔布纹磨平了。

肤感两式（按画面选一）：
- **真皮肤**：`soft window light on clean fair skin, tiny natural pores on cheeks, fine fuzz on jawline`——细小毛孔＋淡淡绒毛即够，禁写粗糙毛孔/斑点。
- **点位水光**：`warm light on face, tiny clear dewy shine on nose tip and lower lip, clean matte cheeks`——发亮处 ≤3 处（鼻尖/眼下高处/下唇），两颊必须干爽；只写「水光肌/shiny」＝满脸油，不许。

面料反光库（按服装材质对号；中文原句是 Selin 成句，写词时按本句意译进英文正文，不另 invent）：
- **粗毛衣**：柔和窗光落在厚实的粗毛线衣上，纱线纹路清晰，布面软糯吸光，只在肩边泛一层细绒柔光。
- **棉麻衬衫**：自然光打在干爽的水洗棉麻上，细密棉线与自然微皱清晰，光线柔和散开、零塑料光。
- **重磅真丝**：暖调侧光打在垂顺的重磅真丝上，温润珍珠光泽顺着水波衣褶自然流动，亮处不刺眼（禁强反光/高亮，变锡纸）。
- **深色丝绒**：暗调柔光打在深色厚丝绒上，凹陷衣褶把杂光吸净呈浓黑，仅隆起折角浮一线细绒光（禁闪亮反光绒）。
- **哑光皮衣**：侧光擦过柔软小羊皮外套，温润油蜡半哑光，只在肩肘弯曲处拉出柔和宽光带，不反死白光（治「皮衣像雨衣」）。
- **轻薄透纱**：午后侧逆光穿透半透明薄纱衣袖，单层隐约透出轮廓，叠层泛着柔和暖色漫反射。
- **顺毛呢大衣**：斜阳下厚重毛呢把正面杂光吃住，侧逆光在领口袖边勾出一圈暖金色绒毛漫反射。
- **粗花呢小香风**：粗纺羊毛底柔和吸光，夹在纱线里的极细金丝在衣褶转折处闪出零星微光。
- **碎发逆光**（第 2 课原式，管头发不关布面）：`side-backlight hitting loose hair tips, warm diffuse glow on fine strands`——发梢单根透光，另加「通透不糊白雾」防脸灰。

蜡像感坏词删除清单（交付前自查正文，命中即删）：完美无瑕/零毛孔（flawless/poreless）、极致丝滑/美颜磨皮（ultra-smooth/airbrushed）、不点位的 shiny/glossy/水光肌、只写衣服名不写吸光行为。

与 GPT 三条画质令的校准：「去点状噪点」用正向的细小毛孔＋绒毛来写，不写 smooth 类词——去噪 ≠ 磨皮，两者别在同一句里打架。

验收眼：放大看脸颊无毛孔绒毛＝硅胶皮；整脸均匀发亮＝油光；布面一层均匀亮膜＝塑料衣；黑发糊成死黑一块＝缺发梢透光。四项任一命中，质感不合格。

## 出处（2026-11-13 研读）
- 比例与地标：Loomis/Proko 八头身体系（skyryedesign、fiveable、visu.network 教程互证）：肩宽约 2 头、肘齐腰、腕齐胯、指尖及大腿中段、手长＝脸长（下巴至发际）、中指≈手掌长、小指及无名指末节、眼线在头高 1/2、脸分三等分、五眼宽。
- 构图：HSM University《Composing people》、WisWit 裁切指南：眼置上三分之一、头顶留白适度、视线方向留空间、裁切避关节取关节之间。
- 布光：Phlearn 与 Spektrum 的布光型谱系：Butterfly/Loop/Rembrandt/Split 的光位与鼻影签名、眼神光 10–11 点位、Rembrandt 三角不宽于眼不长于鼻、光比 2:1 至 8:1。
- 色彩：Phlearn 色彩和谐五型、Skylum 互补色与 Goethe 权重（主导可达 75–80%、点缀只在主体）、编辑人像调色 60/30/10 四角色与肤色保护（强色反射面远离脸部）。
