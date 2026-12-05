# 朝代光照与渲染词库（2026-12-05 吸收自用户转来的 image-reverse-engineering 技能包，作查用资产：自然光/人造光/特殊光效英文词组＋唐宋秦朝代光气质整段词，写 Lighting 层时按图取用）


# 08 · 光照与渲染风格 Lighting & Rendering Styles

> 光不是照亮画面的工具，光是气质的载体。
> 唐的光是矿物饱和的辉煌，宋的光是雨后一色的渐变，秦的光是铁灰无温的威压。

---

## 1. 光照体系 Lighting System

### 1.1 自然光 Natural Light

| 光型 | 气质 | 色温 | 阴影 | 适用朝代 |
|------|------|------|------|----------|
| 晨光 | 柔和温暖、斜射、苏醒感 | 3000-4000K 暖金 | 长而柔和 | 宋·闲适、唐·初醒 |
| 正午 | 强烈顶光、硬阴影、无处遁形 | 5500-6500K 中性 | 短而硬 | 秦·威压、战场 |
| 黄昏 | 金色暖光、长影、物哀 | 2500-3500K 暖橙 | 极长、橘红 | 唐·繁华落幕 |
| 月光 | 冷调银蓝、柔和、清冷 | 4100K 冷蓝银 | 极淡、弥散 | 宋·空寂、文人 |
| 阴天 | 漫射均匀、无硬影、沉静 | 6500-8000K 冷灰 | 无阴影 | 宋·理趣、水墨 |

#### 英文提示词

```
# 晨光
soft morning light, golden dawn rays, warm斜射斜射, gentle sunrise glow,
first light of day, amber morning haze, soft directional warm light

# 正午
harsh midday sun, overhead light, hard shadows, high-contrast noon light,
unforgiving vertical sunlight, sharp shadow definition

# 黄昏
golden hour light, warm sunset glow, long amber shadows,
dusk light, orange-red horizon light, fading daylight, twilight warmth

# 月光
cool silver-blue moonlight, liquid silver light, pale lunar glow,
cold blue-white moonlight, soft diffused moonlight, moonlit night

# 阴天
overcast diffused light, soft even illumination, no hard shadows,
flat grey daylight, muted ambient light, cloud-filtered light
```

---

### 1.2 人造光 Artificial Light

| 光型 | 气质 | 色温 | 特征 | 适用场景 |
|------|------|------|------|----------|
| 烛光 | 温暖摇曳、局部照明、亲密感 | 1800-2000K 暖橙 | 跳动、暖黄、范围小 | 宫廷夜宴、文人书房 |
| 灯笼 | 暖色透射、节日氛围、喜庆 | 2000-2500K 暖红黄 | 纸透射、红光、圆润 | 节日、市井、上元夜 |
| 油灯 | 昏暗温暖、古典感、朴素 | 1800-2200K 暖黄 | 微弱、稳定、局部 | 寒士、古道、驿站 |
| 宫灯 | 精致华美、宫廷感、辉煌 | 2200-2800K 暖金 | 多光源、华贵、装饰性 | 宫廷、大殿、庆典 |

#### 英文提示词

```
# 烛光
warm flickering candlelight, intimate candle glow, dancing flame light,
soft warm candle illumination, candlelit interior, amber candle warmth

# 灯笼
warm light through red paper lantern, festive lantern glow,
lantern-lit night scene, red translucent lantern light,
festival lantern atmosphere, warm paper lantern radiance

# 油灯
dim warm oil lamp light, classical oil lamp glow,
flickering oil lamp illumination, humble warm lamplight,
ancient oil lamp ambiance, low warm artificial light

# 宫灯
ornate palace lantern light, elaborate imperial lantern glow,
multi-source warm palace illumination, luxurious ceremonial lantern light,
grand hall lantern radiance, gilded palace lamp ambiance
```

---

### 1.3 特殊光效 Special Light Effects

| 光效 | 气质 | 视觉效果 | 适用场景 |
|------|------|----------|----------|
| 丁达尔效应 | 神圣、神秘、穿透感 | 光束穿透烟雾/尘埃 | 寺庙、仙境、石窟 |
| 逆光 | 轮廓光、剪影、戏剧性 | 主体边缘发光、正面暗 | 人物出场、意境表达 |
| 侧光 | 强调质感、立体感、戏剧 | 一侧亮一侧暗、强对比 | 肖像、质感表现 |
| 顶光 | 神秘、戏剧性、压迫感 | 上方照射、眼窝阴影 | 神像、帝王、审讯 |
| 底光 | 恐怖、超自然、诡异 | 下方照射、阴影反转 | 鬼怪、夜话、志异 |

#### 英文提示词

```
# 丁达尔效应
Tyndall effect, god rays through smoke, volumetric light beams,
light shafts through mist, crepuscular rays, divine light through haze,
dust particles in light beam, cathedral light rays

# 逆光
backlit silhouette, rim lighting, strong backlight,
glowing outline against light source, halo effect,
contre-jour lighting, luminous edge lighting

# 侧光
dramatic side lighting, Rembrandt lighting, chiaroscuro,
strong lateral light, half-lit face, dramatic shadow split,
directional side illumination

# 顶光
overhead dramatic lighting, top-down mysterious light,
divine overhead illumination, oppressive top light,
theatrical overhead spotlight, downward dramatic light

# 底光
eerie underlighting, horror uplighting, supernatural bottom light,
ghastly upward illumination, ghostly under-light,
unsettling light from below, ominous upward glow
```

---

## 2. 朝代光照气质 Dynasty Light Character

### 2.1 唐 · Tang — 辉煌内透

| 光效 | 中文描述 | 英文提示词 |
|------|----------|------------|
| 烛光内透 | 温暖的光从内部透出，如壁画洞窟 | warm light glowing from within, inner radiance |
| 矿物散射 | 矿物颜料的哑光漫射光 | matte diffused light off mineral pigment |
| 月光冷洗 | 冷调银蓝月光洗涤 | cool silver-blue moonlight wash |
| 金尘悬浮 | 光束中金色尘埃悬浮 | golden dust particles in light shaft |
| 薄雾消融 | 形体消融在薄雾中 | forms dissolving into haze |

#### 唐朝完整光照提示词

```
Tang Dynasty light quality: warm mineral-pigment glow with golden dust
particles suspended in light shafts, inner radiance from within forms,
oxidized fresco warmth, confident fullness in illumination,
Silk Road luxury in every reflected photon
```

---

### 2.2 宋 · Song — 清透渐变

| 光效 | 中文描述 | 英文提示词 |
|------|----------|------------|
| 雨后天光 | 雨后洁净的漫射光 | clean diffused light after rain |
| 雪中微光 | 雪景中微妙的环境光 | subtle ambient light in snow |
| 茶汤透光 | 温暖琥珀色透过茶汤 | warm amber glow through tea liquor |
| 月光如水 | 液态银般的月光 | liquid silver moonlight |
| 烛纸微明 | 烛光透过纸的微弱光 | candlelight through paper |

#### 宋朝完整光照提示词

```
Song Dynasty light quality: refined restraint in illumination,
one color in multiple states of light — sky-after-rain blue shifting
between moon-white at edges and muted jade where it pools,
elegant through elimination, what is left in shadow defines the work
```

---

### 2.3 秦 · Qin — 铁灰无温

| 光效 | 中文描述 | 英文提示词 |
|------|----------|------------|
| 铁灰天光 | 平坦阴天铁灰色，无暖意 | flat overcast iron-grey, no warmth |
| 青铜反光 | 青铜器上的冷金属反光 | cold metallic reflection off bronze |
| 火光映铁 | 火把光映照在铁器上 | torchlight reflecting off iron |
| 地宫暗光 | 地下墓宫的幽暗光线 | dim sealed light of underground tomb |

#### 秦朝完整光照提示词

```
Qin Dynasty light quality: profound black as authority,
iron-grey overcast with no warmth, cold metallic reflections,
torchlight on bronze and iron, every light source functional not decorative,
beauty in the precision of obedience, light as decree
```

---

## 3. 渲染风格 Rendering Styles

### 3.1 超写实 Hyperrealism

**特征**：
- 真实皮肤质感：毛孔、细纹、光泽变化
- 材质真实：丝绸光泽、金属反光、玉石温润
- 光影物理：正确反射、折射、阴影

#### 英文提示词

```
# 整体风格
hyperrealistic rendering, photorealistic detail, ultra-detailed textures,
physically accurate lighting, ray-traced reflections, 8K resolution

# 皮肤
realistic skin texture, visible pores, subtle skin imperfections,
natural skin subsurface scattering, lifelike complexion,
micro-detail skin rendering, authentic flesh tones

# 材质
physically accurate material rendering, true-to-life surface properties,
realistic subsurface scattering, accurate specular highlights,
physically-based rendering (PBR), true material response to light

# 光影
physically correct light behavior, accurate shadow softness,
realistic light falloff, natural ambient occlusion,
physically-based reflection and refraction
```

---

### 3.2 工笔画 Gongbi Meticulous Style

**特征**：
- 线条精细：铁线描、游丝描、兰叶描
- 色彩平涂：矿物色层层渲染
- 细节丰富：花鸟草虫纤毫毕现

#### 英文提示词

```
# 整体风格
Chinese gongbi meticulous painting style, fine brushwork,
traditional Chinese academic painting, court painting technique,
meticulous detail rendering, classical Chinese fine-line art

# 线条
iron-wire fine outlines, hair-fine precise linework,
gossamer-thin controlled strokes, even-weight classical lines,
razor-sharp delicate contours, traditional Chinese brush precision

# 色彩
layered mineral pigment application, flat color with subtle gradation,
traditional Chinese painting pigments, opaque layered washes,
rich saturated mineral colors, classical Chinese color palette

# 细节
extraordinary fine detail, every petal and leaf rendered precisely,
botanical accuracy, feather-by-feather detail,
intricate pattern rendering, microscopic attention to detail
```

---

### 3.3 水墨写意 Ink Wash Expressive Style

**特征**：
- 墨分五色：焦、浓、重、淡、清
- 留白生意：计白当黑
- 笔意纵横：挥洒自如、一气呵成

#### 英文提示词

```
# 整体风格
Chinese ink wash painting, xieyi expressive brushwork,
traditional Chinese literati painting, spontaneous ink style,
scholar-painter aesthetic, freehand brushwork

# 墨色
five tones of ink: scorched, dense, heavy, light, clear,
ink gradation from deepest black to palest grey,
wet ink bleeding, dry brush texture, ink splash effects,
monochrome ink with infinite tonal variation

# 留白
strategic negative space, white as active element,
counting white as black, breathing space in composition,
void as form, emptiness as presence,
deliberate unpainted areas, paper as light

# 笔意
spontaneous brushwork, expressive calligraphic strokes,
free-flowing ink movement, vigorous brush energy,
unrestrained artistic expression, qi-infused brushwork,
one-breath completion, spirit resonance in strokes
```

---

### 3.4 CG幻想 CG Fantasy Style

**特征**：
- 超现实光影：戏剧性、氛围感
- 材质夸张：发光、粒子、特效
- 色彩饱和：高对比、强视觉

#### 英文提示词

```
# 整体风格
CG fantasy art style, hyper-stylized digital painting,
dramatic cinematic lighting, epic fantasy aesthetic,
concept art quality, AAA game cinematics

# 光影
dramatic volumetric lighting, god rays through atmosphere,
cinematic rim lighting, epic backlighting,
atmospheric depth with light shafts,
theatrical spotlight effects, magical glow sources

# 材质
luminous materials, glowing particles, ethereal energy effects,
magical aura, supernatural radiance,
particle effects, energy wisps, sparkling highlights,
enhanced material properties beyond reality

# 色彩
high saturation, strong contrast, vivid color palette,
dramatic color grading, cinematic color treatment,
rich deep shadows with bright highlights,
intense color relationships, visual impact priority
```

---

### 3.5 胶片摄影 Film Photography Style

**特征**：
- 胶片颗粒：film grain texture
- 色彩偏移：褪色、暖调/冷调
- 光晕：lens flare、光斑

#### 英文提示词

```
# 整体风格
analog film photography aesthetic, vintage film look,
35mm film grain, medium format film quality,
classic film stock rendering, nostalgic photographic style

# 颗粒
visible film grain texture, organic grain structure,
analog noise pattern, photographic grain,
fine grain for detail, heavy grain for mood,
authentic film emulsion texture

# 色彩偏移
faded film colors, color shift, warm vintage tones,
cool desaturated palette, film color degradation,
aged photograph warmth, faded reds and yellows,
cross-processed colors, expired film color cast

# 光晕
lens flare, light leaks, film light artifacts,
anamorphic flare, circular bokeh highlights,
light bleeding, halo effects around bright sources,
optical imperfections, vintage lens character
```

---

## 4. 材质表现 Material Rendering

### 4.1 丝绸 Silk

| 属性 | 描述 | 英文提示词 |
|------|------|------------|
| 光泽 | 柔和反射、流动光泽 | soft lustrous sheen, flowing silk reflection |
| 褶皱 | 细腻、垂坠 | delicate draping folds, graceful silk wrinkles |
| 透明 | 薄纱透光 | translucent gauze, sheer fabric transparency |

#### 完整丝绸提示词

```
Chinese silk fabric rendering: soft lustrous sheen with flowing reflections,
delicate draping folds showing fabric weight and movement,
subtle color shifts in folds from light play,
sheer gauze sections with light passing through,
rich satin finish with depth of luster,
traditional Chinese silk texture with authentic drape
```

---

### 4.2 金属 Metal

| 金属 | 气质 | 英文提示词 |
|------|------|------------|
| 金 | 温暖光泽、细腻反射 | warm golden luster, fine gold reflection |
| 银 | 冷调明亮、清晰反射 | cool bright silver, clear metallic reflection |
| 铜 | 古朴氧化、绿锈 | aged bronze patina, oxidized copper green |

#### 完整金属提示词

```
# 金
warm golden luster, refined gold surface,
subtle gold reflections, noble metal sheen,
imperial gold finish, rich warm metallic glow

# 银
cool bright silver, clear mirror-like reflection,
polished silver surface, cold metallic luster,
bright silver sheen, crisp silver highlights

# 铜/青铜
aged bronze patina, oxidized copper green,
antique bronze finish, verdigris patina,
weathered bronze surface, ancient metal texture,
green-blue oxidation marks on bronze
```

---

### 4.3 玉石 Jade

| 属性 | 描述 | 英文提示词 |
|------|------|------------|
| 温润 | 半透明、内发光 | warm translucency, inner glow |
| 细腻 | 无颗粒、油润感 | fine-grained smooth, oily luster |
| 色彩 | 均匀渐变 | even color gradation |

#### 完整玉石提示词

```
Chinese jade rendering: warm translucency with inner glow,
fine-grained smooth surface with oily luster,
subtle light penetration creating depth,
even color gradation from edge to center,
nephrite jade warmth, hetian jade quality,
polished jade with soft internal radiance,
mutton-fat jade translucency
```

---

### 4.4 陶瓷 Ceramics

| 属性 | 描述 | 英文提示词 |
|------|------|------------|
| 釉面 | 光滑反光、色彩饱和 | smooth glazed surface, saturated glaze color |
| 开片 | 冰裂纹、自然裂纹 | ice-crackle glaze, natural crackle pattern |
| 质感 | 细腻、温润 | fine smooth texture, warm ceramic feel |

#### 完整陶瓷提示词

```
# 青瓷
celadon glaze with ice-crackle pattern,
Ru ware sky-blue glaze, Longquan celadon depth,
smooth jade-like ceramic surface, subtle glaze pooling

# 白瓷
ivory-white porcelain, smooth glazed finish,
Dehua blanc de Chine quality, warm white ceramic luster

# 开片
natural crackle glaze pattern, ice-crackle crazing,
aged ceramic surface with fine cracks,
vintage porcelain patina, time-worn glaze texture
```

---

### 4.5 皮肤 Skin

| 属性 | 描述 | 英文提示词 |
|------|------|------------|
| 真实 | 毛孔、细纹、光泽变化 | realistic pores, fine lines, luminosity variation |
| 妆容 | 粉质感、唇部光泽 | powdery complexion, glossy lips |
| 年龄 | 细纹、弹性、质感 | age-appropriate texture, elasticity, character lines |

#### 完整皮肤提示词

```
# 古典仕女
classical Chinese beauty complexion, porcelain-smooth skin,
subtle powder finish, delicate rose-tinted cheeks,
glossy vermillion lips, painted eyebrows,
idealized feminine beauty standards

# 真实质感
realistic skin with visible pores and fine lines,
natural skin texture with subsurface scattering,
authentic complexion with subtle imperfections,
lifelike skin rendering with age-appropriate detail

# 妆容
traditional Chinese makeup, white powder base,
rouge on cheeks and lips, delicate eyebrow styling,
classical beauty cosmetics, period-accurate makeup
```

---

## 5. 氛围营造 Atmosphere Creation

### 5.1 仙境 Celestial Realm

| 元素 | 描述 | 英文提示词 |
|------|------|------------|
| 云雾 | 缭绕、流动、层次 | swirling mist, layered clouds, flowing fog |
| 光线 | 穿透、神圣、柔和 | divine light penetration, sacred rays |
| 色彩 | 淡雅、空灵、渐变 | ethereal pale colors, celestial gradient |

#### 完整仙境提示词

```
Chinese celestial realm atmosphere: swirling mist and layered clouds,
divine light penetrating through heavenly gates,
ethereal pale colors shifting between white and pale blue,
immortal realm ambiance, xian atmosphere,
flowing celestial fog, sacred mountain peaks emerging from clouds,
otherworldly luminosity, spiritual radiance
```

---

### 5.2 宫廷 Imperial Court

| 元素 | 描述 | 英文提示词 |
|------|------|------------|
| 金碧 | 辉煌、华贵、繁复 | golden splendor, imperial magnificence |
| 烛光 | 摇曳、温暖、多点 | flickering candlelight, multiple warm sources |
| 织锦 | 华美、精致、图案 | elaborate brocade, intricate textile patterns |

#### 完整宫廷提示词

```
Imperial Chinese court atmosphere: golden splendor and imperial magnificence,
flickering candlelight from multiple ornate sources,
elaborate brocade textiles with intricate patterns,
palace hall grandeur, ceremonial richness,
warm golden illumination on lacquer and gold,
opulent interior with silk and jade,
imperial yellow and vermillion color scheme
```

---

### 5.3 文人 Literati

| 元素 | 描述 | 英文提示词 |
|------|------|------------|
| 素雅 | 清淡、简朴、内敛 | understated elegance, refined simplicity |
| 光线 | 自然、柔和、变化 | natural soft light, subtle variations |
| 器物 | 简朴、雅致、古意 | simple elegant objects, antique refinement |

#### 完整文人提示词

```
Chinese literati atmosphere: understated elegance and refined simplicity,
natural soft light from paper windows,
simple elegant objects — ink stones, brushes, tea vessels,
scholar's studio intimacy, quiet contemplation space,
muted color palette with subtle gradations,
antique patina and aged refinement,
restrained beauty in essential objects only
```

---

### 5.4 战场 Battlefield

| 元素 | 描述 | 英文提示词 |
|------|------|------------|
| 烟尘 | 弥漫、浑浊、层次 | swirling dust and smoke, murky atmosphere |
| 火光 | 冲天、炽烈、危险 | blazing fires, intense flames |
| 铁血 | 肃杀、冷酷、威压 | cold iron atmosphere, martial severity |

#### 完整战场提示词

```
Chinese battlefield atmosphere: swirling dust and smoke obscuring vision,
blazing fires casting dramatic orange light,
cold iron atmosphere of martial severity,
war-torn landscape with dramatic lighting,
torchlight on armor and weapons,
smoke-filled sky with fire glow beneath,
harsh dramatic lighting with deep shadows,
autumn justice and martial solemnity
```

---

## 6. 提示词模板 Prompt Templates

### 6.1 唐朝人物模板

```
[Subject], Tang Dynasty aesthetic, warm mineral-pigment glow with golden
dust particles suspended in light shafts, confident fullness in illumination,
color palette of oxidized Tang mineral pigments — burnt ochre, patina bronze
green, traces of flaking gold leaf, flowing ribbon-like curves reminiscent
of Dunhuang apsara scarves, effortless grandeur, the fullness is not showing
off but simply how the world is
```

### 6.2 宋朝人物模板

```
[Subject], Song Dynasty aesthetic, refined restraint in illumination,
one color in multiple states of light — sky-after-rain blue shifting between
moon-white at edges and muted jade where it pools, razor-thin lines with
metallic precision, elegant through elimination, what is left in shadow
defines the work
```

### 6.3 秦朝人物模板

```
[Subject], Qin Dynasty aesthetic, profound black as authority, iron-grey
overcast with no warmth, cold metallic reflections, torchlight on bronze
and iron, every element positioned by decree, beauty in the precision
of obedience
```

### 6.4 仙境场景模板

```
[Scene], Chinese celestial realm, swirling mist and layered clouds,
divine light penetrating through heavenly gates, ethereal pale colors,
immortal realm ambiance, Tyndall effect with volumetric light beams,
otherworldly luminosity, spiritual radiance
```

### 6.5 宫廷场景模板

```
[Scene], Imperial Chinese court, golden splendor and imperial magnificence,
flickering candlelight from multiple ornate palace lanterns, elaborate
brocade textiles, warm golden illumination on lacquer and gold,
opulent interior with silk and jade
```

### 6.6 文人书房模板

```
[Scene], Chinese literati studio, understated elegance and refined
simplicity, natural soft light through paper windows, simple elegant
objects — ink stones and brushes and tea vessels, quiet contemplation
space, muted color palette with subtle gradations
```

### 6.7 战场场景模板

```
[Scene], Chinese battlefield, swirling dust and smoke, blazing fires
casting dramatic orange light, cold iron atmosphere of martial severity,
torchlight on armor and weapons, harsh dramatic lighting with deep
shadows, autumn justice and martial solemnity
```

### 6.8 材质特写模板

```
# 丝绸特写
Close-up of Chinese silk fabric, soft lustrous sheen with flowing
reflections, delicate draping folds showing fabric weight, sheer gauze
sections with light passing through, rich satin finish

# 玉石特写
Close-up of Chinese jade, warm translucency with inner glow,
fine-grained smooth surface with oily luster, subtle light penetration
creating depth, mutton-fat jade quality

# 青瓷特写
Close-up of celadon ceramic, ice-crackle glaze pattern, sky-blue glaze
with subtle pooling, smooth jade-like surface, refined Song aesthetic
```

---

## 7. 光照组合速查表 Quick Reference

| 情感 | 光型组合 | 提示词关键词 |
|------|----------|--------------|
| 盛唐繁华 | 烛光内透 + 金尘悬浮 | warm inner glow, golden dust particles |
| 宋人闲适 | 雨后天光 + 茶汤透光 | clean diffused light, warm amber glow |
| 秦之威压 | 铁灰天光 + 火光映铁 | flat iron-grey, torchlight on iron |
| 仙境空灵 | 丁达尔 + 月光冷洗 | god rays, cool silver-blue moonlight |
| 宫廷夜宴 | 宫灯 + 烛光摇曳 | palace lantern light, flickering candles |
| 文人清寂 | 月光如水 + 烛纸微明 | liquid silver moonlight, candlelight through paper |
| 战场肃杀 | 火光冲天 + 烟尘弥漫 | blazing fires, swirling dust and smoke |
| 志异诡谲 | 底光 + 烛光摇曳 | eerie underlighting, flickering candlelight |

---

## 8. 使用原则 Usage Principles

### 光照选择逻辑

1. **先定朝代气质**：唐辉煌、宋清透、秦铁灰
2. **再定情感方向**：繁华/凋零/宁静/肃杀
3. **后选具体光型**：从速查表选择组合
4. **最后加特效**：丁达尔/逆光/特殊光效

### 禁止写法

- ❌ "bright lighting"（不说气质）
- ❌ "dark and moody"（不说具体）
- ❌ "Chinese style light"（太笼统）
- ❌ 堆砌光效不说明目的

### 推荐写法

- ✅ "warm mineral-pigment glow with golden dust particles"（唐）
- ✅ "clean diffused light after rain, one color in multiple states"（宋）
- ✅ "flat iron-grey overcast with no warmth"（秦）
- ✅ "liquid silver moonlight with strategic negative space"（宋·空寂）

---

> **记住**：光不是技术参数，光是气质的物理显化。
> 选择光型时，先问：这个光要表达什么情感？属于哪个朝代的气质？


