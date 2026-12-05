# 姿态构图词库（2026-12-05 吸收自用户转来的 image-reverse-engineering 技能包，作查用资产：编号姿态＋中英对照词，按图取用；与本机姿态解剖层分工——本库管「有哪些姿态、怎么说」，正本管量测与落词纪律）


# 人物姿态与构图知识库

> 本文件为 CGfan 提示词生成提供系统化的姿态分类、构图法则、镜头语言和人物-环境关系参考。
> 每个分类均包含中文描述和英文提示词术语，可直接用于 AI 图像生成。

---

## 1. 人物姿态体系

### 1.1 站姿 Standing Poses

#### 直立端庄
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 双手交叠于腹前 | hands folded in front of abdomen, demure standing pose | 闺阁、宫廷、正式场合 |
| 双手自然下垂 | arms relaxed at sides, natural standing posture | 日常、庭院、漫步 |
| 双手背后 | hands clasped behind back, upright posture | 沉思、远眺、文人 |
| 一手叉腰一手下垂 | one hand on hip, other arm relaxed, confident stance | 侠女、英气角色 |
| 一手抚鬓/整理发簪 | hand reaching to hairpin, adjusting hair ornament | 梳妆、闺阁、晨起 |

**详细姿态参考（SKILL.md 动作库）：**
- #44 合十垂首：正面微垂首端立，双手于胸前合十，眉目低垂平和
- #45 双手展裙：端正站立，双手向两侧微提齐胸襦裙的大摆
- #61 交叉腿立：双腿交叉站立，前腿脚尖点地，后腿承重，臀部微侧形成S型曲线
- #62 双手叠腹：双手交叉叠放在腹部，双腿交叉站立，身体修长线条
- #63 举臂理妆：一臂高举弯曲整理发髻，另一臂自然下垂
- #64 抱头自信：双手抱头，手肘向外张开，双腿交叉站立

**英文提示词模板：**
```
standing upright, hands folded gracefully in front of abdomen, demure and elegant posture, [朝代] attire, [场景]
standing with hands clasped behind back, contemplative pose, gazing into distance
standing with one hand on hip, confident and spirited stance, [侠女/女将军] aura
standing with legs crossed, weight on one leg, S-curve silhouette, elegant and refined
adjusting hairpin with one hand raised, the other arm relaxed, morning toilette scene
```

#### 倚靠 Leaning Poses
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 倚树 | leaning against a tree trunk, one shoulder relaxed | 林间、竹林、梅下 |
| 倚栏 | leaning on a railing, body slightly forward | 水榭、亭台、楼阁 |
| 倚墙 | leaning against a wall, one arm supporting | 闺阁、书房、庭院 |
| 倚竹 | leaning on bamboo, one hand resting on stalk | 竹林、文人意境 |
| 斜靠椅 | reclining in an ornate chair, one knee raised | 闺阁、书房、慵懒 |

**详细姿态参考：**
- #30 倚竹独立：侧身立于翠竹旁，一手自然扶竹，身形挺拔端庄
- #24 倚墙托腮：坐在靠墙位置，一侧手臂支在上面，手托着下巴
- #49 斜靠抬膝：斜靠于雕花太师椅上，一膝抬起弯曲，另一腿自然伸展
- #50 斜靠支颐：半躺于圈椅中，一手支颐，另一手持酒杯
- #51 斜靠弄扇：斜靠于雕花木椅上，双手持半开折扇
- #57 水榭倚栏：倚靠于水榭雕花栏杆上，身体前倾，一手撑栏

**英文提示词模板：**
```
leaning against an ancient tree, one shoulder relaxed and lowered, the other side turned toward camera, natural and relaxed posture, forest setting
leaning on a carved wooden railing, body slightly forward, gazing at the water below, waterside pavilion
leaning against a whitewashed wall, one arm supporting weight, chin resting on hand, casual and contemplative
leaning on bamboo stalks, one hand gently touching the bamboo, upright and graceful, bamboo grove atmosphere
reclining in an ornate rosewood chair, one knee raised, one leg extended, languid and elegant, boudoir setting
```

#### 回眸 Looking Back
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 转身回望 | turning head back over shoulder, looking at viewer | 离别、相遇、叙事 |
| 大侧身回眸 | three-quarter back view, face turned toward camera | 行走中、飘逸 |
| 甩袖回眸 | turning with sleeves flowing, dramatic glance back | 舞蹈、动态 |
| 跪姿回眸 | kneeling, torso twisted, looking back | 闺阁、妩媚 |

**详细姿态参考：**
- #10 提裙回眸：正在行走，突然转头看向镜头，双手提起裙摆
- #35 回眸甩袖：大角度背对镜头迈步，上身与脸庞向后回转
- #54 跪姿回眸：跪于地面，躯干扭转向后望向镜头
- #55 跪姿回首：跪坐于地面，身体微微后仰，头向后转
- #58 斜身回眸：身体斜侧站立，头转向另一侧回望

**英文提示词模板：**
```
turning back to look at viewer over shoulder, hair and sleeves caught mid-motion, narrative tension, [场景]
three-quarter back view, face turned toward camera with a gentle smile, walking away yet looking back
dramatic glance over shoulder, wide sleeves flowing with the turn, dynamic movement, classical dance aesthetic
kneeling with torso twisted backward, one hand on thigh, looking back with serene eyes, boudoir setting
walking forward, suddenly turning head back, both hands lifting the skirt hem, hair and ribbons flying behind
```

#### 提裙 Lifting Skirt
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 双手提裙行走 | both hands lifting skirt hem while walking | 庭院漫步、游园 |
| 单手捏裙摆 | one hand delicately pinning the skirt | 优雅行走 |
| 提裙过水 | lifting skirt to step over water/puddle | 水边、雨中 |

**英文提示词模板：**
```
walking forward, both hands delicately lifting the flowing skirt hem, revealing embroidered shoes, garden path
one hand gently pinning the skirt hem while walking, the other arm relaxed, elegant gait, courtyard setting
lifting skirt hem to step over a shallow stream, careful and graceful, waterside scene
```

#### 撑伞 Holding Umbrella
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 手持油纸伞漫步 | holding oil-paper umbrella, walking gracefully | 烟雨江南 |
| 伞架肩头 | umbrella resting on shoulder, other hand lifting skirt | 雨中漫步 |
| 伞斜撑背后 | umbrella tilted behind, looking back | 阑珊意境 |
| 伞下低眉 | under umbrella, eyes lowered | 含蓄、静谧 |

**详细姿态参考：**
- #21 撑伞漫步：手持油纸伞，身体微侧，另一手挽袖前行
- #37 提裙撑伞：一手高举油纸伞架于肩头，另一手轻捏裙摆前行
- #38 伞下回眸：反手将油纸伞倾斜撑于背后，身形微侧

**英文提示词模板：**
```
holding a traditional oil-paper umbrella, body slightly turned, walking through misty rain, Jiangnan atmosphere
umbrella resting on one shoulder, other hand lifting skirt hem, graceful stride through rain, wet stone path
umbrella tilted behind the back, looking back at viewer with a gentle smile, rain-soaked garden
standing under umbrella, eyes lowered, rain dripping from umbrella edge, quiet contemplative mood
```

---

### 1.2 坐姿 Sitting Poses

#### 端坐 Upright Sitting
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 正襟危坐 | sitting upright with straight back, hands on knees | 正式、礼仪、抚琴 |
| 端坐案前 | sitting upright at a desk/table | 书写、阅读、品茗 |
| 端坐凳上 | sitting upright on a stool/bench | 日常、刺绣、乐器 |

**详细姿态参考：**
- #11 抚琴低眉：坐在地上或低几前，低头看古琴，一手轻抚琴弦
- #12 抚琴弄弦：端坐长案前，双手平置古琴之上
- #14 捧书对镜：坐在桌前，双手捧着线装书卷，含笑看向镜头
- #19 坐姿抱阮：侧坐长凳，双手持琴斜抱于身前
- #20 坐姿弹阮：侧坐木凳上，怀抱中阮，左手按弦右手拨弹
- #25 独坐举杯：侧身端坐案几旁，一手持杯轻举
- #39 停笔沉思：伏案端坐，一手执笔停顿，另一手托腮
- #40 伏案挥毫：端坐长案前，一手按桌沿，一手执笔
- #42 引线刺绣：端坐圆凳上，一手托绣绷，另一手引线
- #67 跪坐正坐：双膝跪地，臀部坐脚跟上，双手放腿上

**英文提示词模板：**
```
sitting upright at a low table, hands placed on a guqin (ancient zither), eyes lowered to the strings, focused and serene
sitting upright at a writing desk, one hand holding a calligraphy brush, the other pressing the table edge, absorbed in creation
sitting upright on a round stool, holding an embroidery frame, one hand threading the needle, eyes focused on the work
sitting upright with hands on knees, straight posture, formal and dignified, [朝代] ceremonial attire
sitting at a tea table, one hand holding a tea cup raised to chin level, the other hand shielding the chest with sleeve, refined tea ceremony
```

#### 斜倚 Reclining Sitting
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 侧身倚靠 | sitting sideways, leaning on one arm | 慵懒、闲适 |
| 半躺半坐 | half-reclining, half-sitting | 闺阁、午后 |
| 侧坐撑地 | sitting on ground, one hand supporting behind | 户外、草地 |

**详细姿态参考：**
- #16 罗汉榻阅卷：半靠坐于室内软榻上，双手捧书轻读
- #24 倚墙托腮：坐在靠墙位置，一侧手臂支在上面，手托下巴
- #43 凭栏托腮：侧坐于木栏前，一手搭膝上，另一手屈肘托下颌
- #65 坐地撑手：坐在地上，一手向后撑地，一腿弯曲一腿伸直
- #66 侧坐伸腿：侧坐在地，一手向后撑地，一腿弯曲一腿伸展

**英文提示词模板：**
```
half-reclining on a soft couch, one arm supporting the head, the other holding a book, leisurely afternoon reading
sitting sideways against a wall, one arm propped up, chin resting on hand, relaxed and contemplative
sitting on the ground, one hand supporting behind, one leg bent and the other extended, casual outdoor pose
half-reclining in an ornate chair, silk cushions, one leg raised, one hand holding a wine cup, languid elegance
sitting sideways on a wooden bench, leaning on the armrest, chin resting on hand, gazing thoughtfully into distance
```

#### 盘坐 Cross-legged Sitting
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 席地盘腿 | sitting cross-legged on the ground/mat | 禅意、抚琴、对弈 |
| 莲花坐 | lotus position, feet on thighs | 修行、冥想 |
| 散盘 | casual cross-legged | 随性、日常 |

**英文提示词模板：**
```
sitting cross-legged on a woven mat, hands resting on knees, meditative calm, incense smoke curling nearby
sitting cross-legged before a guqin, the instrument laid across the knees, fingers poised over strings, bamboo grove visible through window
sitting in lotus position, eyes half-closed, serene expression, Buddhist temple or mountain retreat
casual cross-legged sitting on grass, one hand supporting behind, the other picking a flower, spring outing
```

#### 跪坐 Kneeling Sitting
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 日式跪坐/正坐 | kneeling with buttocks on heels, back straight | 茶道、正式礼仪 |
| 侧跪折叠 | legs folded to one side, sitting on heels | 温婉、恭顺 |
| 跪坐回首 | kneeling sitting, turning head back | 妩媚、叙事 |

**详细姿态参考：**
- #54 跪姿回眸：跪于地面，躯干扭转向后望向镜头
- #55 跪姿回首：跪坐于地面，身体微微后仰，头向后转
- #67 跪坐正坐：双膝并拢跪地，臀部坐在脚后跟上
- #68 侧跪折叠：双腿折叠在身下，臀部坐在脚后跟

**英文提示词模板：**
```
kneeling in formal seiza position, back straight, hands resting on thighs, dignified and composed, tea ceremony setting
kneeling with legs folded to one side, sitting on heels, hands on lap, gentle and submissive, boudoir setting
kneeling on silk cushion, torso twisted to look back at viewer, one hand on thigh, elegant yet alluring
kneeling with body slightly leaning back, head turned over shoulder, one hand touching hair, the other on the ground, classical feminine grace
```

---

### 1.3 卧姿 Lying Poses

#### 侧卧 Side-lying
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 手托头侧卧 | side-lying, head resting on hand | 慵懒、闺阁 |
| 侧卧拈珠 | side-lying, holding pearl near lips | 妩媚、含蓄 |
| 侧卧持扇 | side-lying, fan touching lips | 午后闲适 |
| 侧卧弄花 | side-lying among flowers, smelling blossom | 春日娇慵 |

**详细姿态参考：**
- #46 侧卧拈珠：侧卧于木榻上，一腿微弯，一手拈玉珠凑近唇边
- #47 侧卧持扇：侧卧于软榻上，一手持半开折扇轻触唇边
- #48 侧卧弄花：侧卧于花丛中软垫上，一手拈花枝凑近鼻端

**英文提示词模板：**
```
side-lying on an ancient wooden couch, head resting on one hand, one leg slightly bent, the other hand holding a jade pearl near the lips, overhead view, languid and alluring
side-lying on a silk-padded couch, one hand holding a half-open folding fan touching the lips, eyes gazing through the fan ribs, hair scattered on the couch
side-lying among scattered flower petals on a cushion, one hand holding a flower branch near the nose as if smelling it, the other hand gently touching petals, spring drowsiness
side-lying on a stone couch, one elbow supporting the head, the other hand trailing in water, ripples reflecting light, summer leisure
```

#### 仰卧 Supine
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 面朝上平躺 | lying on back, face up | 仰望、沉思 |
| 仰卧赏花 | lying on back, looking up at flowers/canopy | 春日、浪漫 |
| 仰卧撑头 | lying on back, hands behind head | 放松、自在 |

**英文提示词模板：**
```
lying on back on a grassy slope, face up, gazing at the sky through flower canopy, hair spread like a halo, dreamy and romantic
lying supine on a silk sheet, one arm behind head, the other resting on abdomen, eyes half-closed, morning light on skin
lying on back among fallen petals, arms outstretched, eyes closed in peaceful repose, overhead shot, poetic stillness
```

#### 俯卧 Prone
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 手托腮俯卧 | lying on stomach, chin on hands | 少女、俏皮 |
| 榻上俯身 |俯卧于榻上，头靠近镜头，回头望 | 妩媚、叙事 |
| 池边趴卧 |趴于池边，双臂交叉搁在池沿 | 水边嬉戏 |

**详细姿态参考：**
- #52 榻上俯身：俯身于木榻上，头靠近镜头，臀部高抬，回头望向镜头
- #53 案前俯身：俯身于书案前，头靠近镜头，双手撑在案面上
- #56 池边趴卧：趴于荷塘边，双臂交叉搁在池沿，下巴轻搁手臂上

**英文提示词模板：**
```
lying prone on an ancient wooden couch, head near camera at bottom of frame, hips raised, turning back to look at viewer, shy yet alluring gaze
lying on stomach at a writing desk, head near camera, both hands supporting on the desk surface, looking back with flushed cheeks
lying prone at the edge of a lotus pond, arms crossed on the stone rim, chin resting on arms, playfully looking at camera, lower body visible in clear water below
lying on stomach on a garden cushion, chin propped on crossed hands, feet kicked up behind, reading a book, youthful and carefree
```

---

### 1.4 动态 Action Poses

#### 舞蹈 Dance
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 水袖飞舞 | water sleeves flowing in dance | 古典舞、戏曲 |
| 舒袖迎风 | arms spread, sleeves catching wind | 飘逸、自由 |
| 掩面甩袖 | one sleeve covering face, other extended | 含蓄、戏曲 |
| 旋转 | spinning, skirt flaring out | 动感、华丽 |

**详细姿态参考：**
- #33 水袖微拂：身体微蹲起势，一只手抬起，水袖自然飞扬
- #34 舒袖迎风：双臂向两侧自然展袖，裙摆与发丝飘扬
- #35 回眸甩袖：大角度背对镜头，上身回转，大袖甩开
- #36 掩面甩袖：身姿侧转，一手展袖，另一手以水袖半掩眉眼

**英文提示词模板：**
```
classical Chinese dance pose, water sleeves (shui xiu) flowing gracefully through the air, one sleeve arcing overhead, the other trailing behind, body in a gentle crouch preparing for the next movement
arms spread wide, long sleeves catching the wind, skirt hem and hair ribbons billowing, cloud-walking celestial maiden aesthetic
one water sleeve half-covering the eyes, the other sleeve extended forward, body turned in three-quarter view, classical opera-inspired pose
spinning mid-dance, pleated skirt flaring outward in a perfect circle, sleeves creating spiral patterns, dynamic motion blur on fabric edges
```

#### 抚琴 Playing Guqin
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 抚琴低眉 | looking down at guqin, fingers on strings | 专注、温柔 |
| 抚琴弄弦 |双手平置琴上，视线落于琴弦 | 庄重、文雅 |
| 抱阮 | holding a ruan (moon lute) | 温婉、乐伎 |
| 弹阮 | playing ruan, left hand on strings | 演奏、文雅 |

**英文提示词模板：**
```
sitting before a guqin on a low table, head bowed, one finger lightly touching the strings, the other hand pressing the sleeve, focused and gentle expression, bamboo grove visible through window
both hands placed flat on the guqin strings, eyes lowered to the instrument, solemn and scholarly atmosphere, incense smoke curling beside
sitting sideways on a bench, holding a ruan (Chinese lute) diagonally across the body, eyes gazing at the instrument, devoted and graceful
seated on a wooden stool, cradling a ruan in her arms, left hand pressing the frets, right hand plucking the strings, head slightly bowed listening to the sound
```

#### 挥毫 Calligraphy/Painting
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 停笔沉思 | brush paused, one hand supporting chin | 构思、灵感 |
| 伏案挥毫 | brush on paper, focused writing | 书韵、墨香 |
| 案前插花 | arranging flowers in a vase | 雅致、生活 |

**详细姿态参考：**
- #39 停笔沉思：一手执笔停顿，另一手托腮仰望
- #40 伏案挥毫：一手按桌沿，一手悬腕执笔
- #41 案前插花：一手捻花枝，一手扶案面，正欲插花

**英文提示词模板：**
```
sitting at a writing desk, one hand holding a calligraphy brush paused above rice paper, the other hand supporting the chin, eyes gazing upward in contemplation, seeking poetic inspiration
leaning over a long desk, one hand pressing the table edge, the other hand holding a brush with suspended wrist, focused on the characters forming on paper, ink stone and brushes nearby
standing before a table, one hand holding a flower branch, the other steadying the table edge, about to place the bloom into a blue-and-white vase, delicate and careful gesture
```

#### 赏花 Enjoying Flowers
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 闻花折枝 | pulling down a branch, smelling the flower | 春日、生机 |
| 拂枝赏春 | hand touching hanging flower branch | 游园、欣喜 |
| 探身折梅 | leaning toward plum branch | 冬日、静谧 |
| 手持花枝 | holding a flower branch | 通用、优雅 |

**详细姿态参考：**
- #13 闻花折枝：一手轻拉花枝，闭眼凑上去轻嗅花香
- #31 探身折梅：身体前倾，双目微垂，一手抬起欲抚梅枝
- #32 拂枝赏春：一手挽裙，另一手轻抚悬垂花枝，侧头仰望

**英文提示词模板：**
```
leaning forward, one hand gently pulling down a flowering branch, eyes half-closed as if inhaling the fragrance, immersed in the moment, spring garden
one hand lifting the skirt hem, the other reaching up to touch a hanging flower branch, head tilted upward, delight and wonder on the face, spring outing
leaning toward a plum blossom branch, eyes lowered to the buds, one hand raised to gently touch the branch, quiet winter contemplation
standing among blossoms, holding a picked flower branch near the face, comparing the bloom to her own beauty, playful and elegant
```

#### 其他动态 Other Actions
| 中文描述 | 英文提示词 | 适用场景 |
|---------|-----------|---------|
| 横笛吹奏 | holding a horizontal flute (dizi) at lips | 潇洒、乐律 |
| 提灯夜游 | holding a palace lantern | 夜景、氛围 |
| 放河灯 | releasing a lotus lantern into river | 祈愿、温柔 |
| 合十祈愿 | hands pressed together in prayer | 虔诚、宁静 |
| 对镜试簪 | sitting at mirror, adjusting hairpins | 梳妆、晨起 |
| 林间探头 | peeking out from behind a tree | 活泼、好奇 |
| 双手捧脸 | both hands cupping the cheeks | 俏皮、可爱 |

**英文提示词模板：**
```
holding a bamboo dizi (horizontal flute) at the lips, head slightly tilted, immersed in playing, hair ribbons and sleeves drifting in the breeze
standing sideways, one hand holding an ornate palace lantern at chest level, the other hand folded in front, eyes lowered to the lantern, night scene atmosphere
crouching by a riverside, both hands cupping a small lotus-shaped water lantern, about to release it into the flowing water, hopeful and tender expression
standing facing forward, head slightly bowed, hands pressed together at chest in prayer, serene and devout, temple or shrine setting
sitting at an antique dressing mirror, both hands raised to the temples adjusting hairpins and buyao (tasselled ornaments), gazing at reflection, morning toilette
body peeking out from behind a tree trunk, both hands gripping the bark, head tilted curiously toward camera, playful and spirited, forest setting
sitting upright, both hands gently cupping the cheeks, body leaning slightly forward, bright and youthful expression, lively and charming
```

---

## 2. 构图法则

### 2.1 传统构图 Traditional Composition

#### 三远法 Three Distances (Guo Xi's Method)
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 高远 | 自山下仰山巅 | looking up from base to mountain peak, vertical towering composition | 威严、崇高 |
| 平远 | 自近山望远山 | horizontal view from foreground to distant mountains, layered recession | 开阔、平和 |
| 深远 | 自山前窥山后 | peering from foreground mountains into valleys behind, depth through overlapping | 幽深、神秘 |

**英文提示词模板：**
```
[高远] vertical composition, figure standing at mountain base looking up at towering peaks above, sense of awe and grandeur, monumental scale
[平远] horizontal panoramic composition, layered mountains receding into mist, figure in foreground gazing at distant peaks, vast and tranquil atmosphere
[深远] depth composition, foreground rocks and trees framing a view into misty valleys behind, layers of mountains overlapping, mysterious and profound
```

#### 边角构图 Corner Composition (Ma-Xia School)
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 马一角 | 马远"马一角"：景物集中于一角 | subject placed in one corner, vast empty space in remaining area | 空灵、意境 |
| 夏半边 | 夏圭"夏半边"：景物占半边 | composition filling only half the frame, other half empty or misty | 留白、余韵 |

**英文提示词模板：**
```
"Ma Yi-jiao" corner composition, figure and trees clustered in the lower-left corner, upper-right area filled with mist and empty sky, vast negative space creating contemplative mood
"Xia Ban-bian" half composition, landscape elements occupying only the left half of the frame, right half dissolving into white mist, poetic emptiness and lingering resonance
```

#### 留白 Negative Space (计白当黑)
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 大面积留白 | 画面60%+为空白/虚化 | large areas of negative space, empty sky/mist/water | 空灵、呼吸感 |
| 上下留白 | 人物居中，上下空白 | figure centered with generous space above and below | 聚焦、宁静 |
| 侧边留白 | 人物偏一侧，另一侧大面积空白 | figure offset to one side, vast empty space on the other | 平衡、意境 |

**英文提示词模板：**
```
generous negative space occupying 60% of the frame, figure small in one area, vast empty sky or mist filling the rest, "counting white as black" principle, breathing room and ethereal atmosphere
figure centered vertically with ample empty space above and below, minimalist composition, focus on the solitary figure in vast emptiness
figure placed at the left third, right two-thirds of the frame empty or filled with soft mist, asymmetric balance, poetic silence
```

#### 框景 Framed View (框景/借景)
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 窗洞取景 | 通过圆窗/方窗看到人物 | view through a circular or rectangular window opening | 窥视、画意 |
| 门框取景 | 通过门洞/月洞门看到人物 | view through a moon gate or doorway | 层次、纵深 |
| 树枝框景 | 树枝形成自然画框 | branches framing the subject like a natural picture frame | 自然、诗意 |

**英文提示词模板：**
```
view through a circular moon gate, figure visible in the garden beyond, layered depth through the architectural frame, classical Chinese garden composition
scene viewed through an ornate lattice window, window frame creating a natural border, figure inside the room, voyeuristic yet elegant
branches of plum blossoms forming a natural frame around the figure, the subject visible through the gaps in the foliage, poetic and organic framing
view through a rectangular window with carved wooden frame, figure seated inside reading, window creating a painting-within-a-painting effect
```

---

### 2.2 现代构图 Modern Composition

#### 三分法 Rule of Thirds
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 交叉点放置 | 人物眼睛/面部在三分线交叉点 | subject's eyes placed at rule-of-thirds intersection points | 自然、舒适 |
| 地平线三分 | 地平线在上/下三分线 | horizon line aligned with upper or lower third line | 平衡、专业 |

**英文提示词模板：**
```
rule of thirds composition, figure's eyes positioned at the upper-left intersection point, horizon on the lower third line, natural and balanced framing
subject placed along the right vertical third line, open space on the left for visual breathing room, landscape elements along the lower third
```

#### 黄金比例 Golden Ratio / Fibonacci Spiral
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 螺旋构图 | 主体在螺旋焦点 | subject at the focal point of a Fibonacci spiral | 和谐、美感 |
| 黄金分割 | 人物在0.618位置 | figure positioned at the golden ratio point | 经典美感 |

**英文提示词模板：**
```
Fibonacci spiral composition, the figure's face positioned at the spiral's focal point, landscape elements flowing along the spiral curve, harmonious and aesthetically pleasing
golden ratio placement, figure positioned at the 0.618 point of the frame, creating naturally balanced and classically beautiful proportions
```

#### 对角线 Diagonal Composition
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 对角线构图 | 主体沿对角线排列 | main subject arranged along a diagonal line | 动感、张力 |
| X形对角 | 两条对角线交叉 | two diagonal lines crossing, subject at intersection | 稳定中的动感 |

**英文提示词模板：**
```
diagonal composition, figure's body line running from lower-left to upper-right, creating dynamic tension and visual movement, flowing garments following the diagonal
X-diagonal composition, architectural elements creating two crossing diagonal lines, figure positioned at the intersection point, dynamic yet stable
```

#### 中心对称 Center Symmetry
| 方法 | 中文描述 | 英文提示词 | 效果 |
|------|---------|-----------|------|
| 绝对中心 | 人物在画面正中央 | figure placed at exact center of the frame | 庄重、仪式 |
| 轴对称 | 左右镜像对称 | mirror symmetry along the vertical axis | 平衡、正式 |
| 放射对称 | 元素从中心向外放射 | elements radiating outward from center | 华丽、聚焦 |

**英文提示词模板：**
```
perfect center composition, figure placed at the exact middle of the frame, symmetrical elements on both sides, solemn and ceremonial atmosphere
vertical axis symmetry, architectural elements mirrored on left and right, figure centered on the axis, formal and balanced, palace or temple setting
radial composition, decorative elements radiating outward from the centered figure, drawing all attention to the subject, ornate and magnificent
```

---

## 3. 镜头语言

### 3.1 景别 Shot Size

| 景别 | 中文描述 | 英文提示词 | 适用场景 |
|------|---------|-----------|---------|
| 特写 | 面部或手部细节 | extreme close-up, face only / hand detail | 情绪、细节、质感 |
| 近景 | 胸部以上 | close-up, chest and above, head and shoulders | 表情、对话感 |
| 中近景 | 腰部以上 | medium close-up, waist and above | 日常对话、半身像 |
| 中景 | 膝部以上 | medium shot, knees and above, cowboy shot | 姿态展示、互动 |
| 全景 | 全身 | full body shot, head to toe, full length | 完整姿态、服装 |
| 远景 | 人物在环境中 | wide shot, figure in environment, establishing shot | 环境叙事、意境 |
| 大远景 | 人物极小 | extreme wide shot, tiny figure in vast landscape | 渺小、壮阔 |

**英文提示词模板：**
```
[特写] extreme close-up of the face, showing only eyes and nose, shallow depth of field, skin texture and eyelash detail visible, emotional intensity
[近景] head and shoulders close-up portrait, chest and above visible, soft focus on background, emphasis on facial expression and gaze
[中近景] medium close-up from waist up, showing hand gestures and upper body posture, conversational distance
[中景] medium shot from knees up, cowboy shot framing, full upper body posture visible, figure interacting with immediate surroundings
[全景] full body shot from head to toe, complete attire and posture visible, figure filling most of the frame
[远景] wide shot, figure occupying about 30% of the frame, surrounded by environment, establishing the setting and mood
[大远景] extreme wide shot, figure appearing small within a vast landscape, emphasizing the grandeur of nature and the smallness of human presence
```

---

### 3.2 角度 Camera Angle

| 角度 | 中文描述 | 英文提示词 | 心理效果 |
|------|---------|-----------|---------|
| 平视 | 镜头与人物眼睛同高 | eye-level shot, camera at subject's eye height | 平等、对话、亲切 |
| 仰视 | 镜头从下向上看 | low angle shot, looking up at the subject | 威严、崇高、力量 |
| 俯视 | 镜头从上向下看 | high angle shot, looking down at the subject | 渺小、脆弱、被审视 |
| 斜视/荷兰角 | 镜头倾斜 | Dutch angle, tilted camera | 动态、不安、张力 |
| 鸟瞰 | 正上方俯视 | bird's-eye view, directly overhead, top-down | 全局、图案、上帝视角 |
| 虫瞰 | 正下方仰视 | worm's-eye view, directly from below | 极端崇高、压迫 |

**英文提示词模板：**
```
[平视] eye-level camera angle, intimate and equal perspective, as if standing face to face with the subject, natural and approachable
[仰视] low angle shot looking up, the figure appears tall and imposing against the sky, sense of awe and reverence, architectural elements towering above
[俯视] high angle shot looking down, the figure appears small and vulnerable, viewed from above, gentle powerlessness and tenderness
[荷兰角] Dutch angle with tilted horizon, creating a sense of dynamic tension and unease, the world slightly off-kilter
[鸟瞰] bird's-eye view directly overhead, looking straight down at the figure, pattern and geometry of the scene visible, god-like perspective
[虫瞰] worm's-eye view from directly below, extreme low angle, the figure towering above the camera, dramatic and overwhelming
```

---

### 3.3 焦距 Focal Length

| 焦距 | 中文描述 | 英文提示词 | 视觉效果 |
|------|---------|-----------|---------|
| 广角 (16-24mm) | 宽视野，环境叙事 | wide-angle lens, 16-24mm, expansive field of view | 环境为主，人物较小 |
| 标准 (35-50mm) | 接近人眼视角 | standard lens, 35-50mm, natural perspective | 自然、真实 |
| 中长焦 (85-135mm) | 人像最佳 | portrait lens, 85-135mm, flattering compression | 人物突出，背景虚化 |
| 长焦 (200mm+) | 极度压缩 | telephoto lens, 200mm+, strong background compression | 人物特写，空间压缩 |
| 微距 | 极近距离 | macro lens, extreme close-up, fine detail | 纹理、质感 |

**英文提示词模板：**
```
[广角] shot on wide-angle lens 24mm, expansive environment surrounding the figure, architectural details and landscape elements clearly visible, environmental portrait style
[标准] shot on 50mm standard lens, natural perspective matching human vision, no distortion, true-to-life proportions, documentary feel
[中长焦] shot on 85mm portrait lens, beautiful background bokeh, subject sharply in focus with creamy blur behind, flattering facial proportions, professional portrait quality
[长焦] shot on 200mm telephoto lens, extreme background compression, distant mountains appearing close behind the figure, shallow depth of field isolating the subject
[微距] macro lens extreme close-up, showing fine texture details of fabric embroidery / skin pores / dewdrops on petals, hyper-detailed surface quality
```

---

## 4. 人物与环境关系

### 4.1 人物占比 Figure-to-Environment Ratio

| 类型 | 中文描述 | 英文提示词 | 适用场景 |
|------|---------|-----------|---------|
| 人物主导 | 人物占画面60%+ | figure-dominant composition, subject occupying 60%+ of the frame | 肖像、表情、服装展示 |
| 平衡 | 人物与环境各半 | balanced composition, figure and environment each taking roughly half | 叙事、情景交融 |
| 环境主导 | 环境占画面70%+ | environment-dominant composition, vast landscape with small figure | 意境、壮阔、渺小感 |

**英文提示词模板：**
```
[人物主导] figure-dominant composition, the subject occupying over 60% of the frame, detailed clothing and expression visible, environment softly blurred in background, portrait emphasis
[平衡] balanced composition, figure and environment sharing the frame equally, neither dominating, the person interacting with the setting as an equal partner in the scene
[环境主导] environment-dominant composition, vast landscape filling 70%+ of the frame, figure appearing small within the grand setting, emphasizing the majesty of nature and the contemplative solitude of the subject
```

---

### 4.2 互动方式 Figure-Environment Interaction

#### 人物融入环境 Merging with Environment
| 中文描述 | 英文提示词 | 效果 |
|---------|-----------|------|
| 人物色彩与环境融合 | figure's clothing color blending with surrounding environment | 和谐、一体 |
| 人物轮廓融入风景 | figure's silhouette merging into landscape contours | 诗意、物我两忘 |
| 人物被环境包围 | figure enveloped by environment (mist, foliage, water) | 沉浸、氛围 |

**英文提示词模板：**
```
figure's clothing color harmonizing with the surrounding environment, creating a unified color palette, the person becoming part of the landscape rather than separate from it
figure's silhouette partially dissolving into mist or fog, the boundary between person and environment becoming soft and blurred, poetic unity of self and nature
figure enveloped by hanging willow branches, leaves and tendrils surrounding her like a green curtain, immersed in the spring atmosphere
```

#### 人物与环境互动 Interacting with Environment
| 中文描述 | 英文提示词 | 效果 |
|---------|-----------|------|
| 倚靠 | leaning on tree/railing/wall | 松弛、自然 |
| 触摸 | touching water/flowers/fabric | 感官、亲密 |
| 凝视 | gazing at landscape/moon/flowers | 沉思、向往 |
| 行走其中 | walking through environment | 叙事、动态 |

**英文提示词模板：**
```
figure leaning against an ancient pine tree, one hand resting on the rough bark, body weight naturally supported, relaxed and grounded connection with nature
figure kneeling by a stream, fingertips gently touching the water surface, ripples spreading outward from the point of contact, sensory connection with the element
figure gazing at the full moon reflected in a pond, expression of longing and contemplation, the moonlight illuminating her face
figure walking through a corridor of hanging silk lanterns, one hand gently brushing past them as she passes, dynamic interaction with the environment
```

#### 人物独立于环境 Separate from Environment
| 中文描述 | 英文提示词 | 效果 |
|---------|-----------|------|
| 人物与环境形成对比 | figure contrasting with environment (color/texture/mood) | 突出、戏剧 |
| 人物超然独立 | figure standing apart, self-contained, not interacting | 孤高、独立 |
| 人物作为视觉焦点 | figure as clear focal point against environment | 聚焦、力量 |

**英文提示词模板：**
```
figure in bright red attire standing against a monochrome ink-wash landscape, strong color contrast making the subject pop dramatically against the muted background
figure standing alone on a cliff edge, self-contained and composed, not interacting with the wind or rocks, an island of calm amid the wild landscape, solitary grandeur
figure as the sharp focal point in the center of a vast field of flowers, everything else softly blurred, the subject standing out as the clear visual anchor of the composition
```

---

## 5. 综合提示词模板 Comprehensive Prompt Templates

### 5.1 站姿 + 传统构图
```
[朝代] adult female character, standing gracefully with [具体站姿], wearing [服装描述], in a [场景]. Traditional Chinese painting composition, [三远法/边角构图/留白], generous negative space, figure placed at [位置]. Eye-level camera angle, 85mm portrait lens, soft natural lighting. Classical Chinese aesthetic, refined and elegant atmosphere.
```

### 5.2 坐姿 + 现代构图
```
[朝代] adult female character, [具体坐姿], wearing [服装描述], in a [场景]. Rule of thirds composition, figure at [交叉点位置], golden ratio proportions. Medium close-up, waist and above. Warm side lighting, shallow depth of field. [氛围描述].
```

### 5.3 卧姿 + 框景
```
[朝代] adult female character, [具体卧姿], wearing [服装描述], on a [榻/垫/床]. Framed composition through [窗洞/月洞门/树枝], layered depth. [景别], [角度] angle. [光线描述]. Languid and poetic atmosphere, classical boudoir aesthetic.
```

### 5.4 动态 + 环境主导
```
[朝代] adult female character, [具体动态姿态], wearing [飘逸服装描述], in a [大场景]. Environment-dominant composition, vast landscape with figure occupying 30% of frame. Wide shot, [广角/标准] lens, [角度] angle. Dynamic movement, flowing fabric and hair. [氛围描述], epic and atmospheric.
```

### 5.5 人物融入环境
```
[朝代] adult female character, [姿态], wearing [与环境同色系的服装], in a [场景]. Figure merging with environment, clothing color harmonizing with surroundings. Balanced composition, figure and environment sharing the frame. [景别], eye-level angle, [焦距] lens. [光线描述]. Poetic unity of self and nature, contemplative mood.
```

---

## 6. 快速参考表 Quick Reference

### 姿态关键词速查

| 类别 | 中文关键词 | English Keywords |
|------|-----------|-----------------|
| 站姿 | 直立、倚靠、回眸、提裙、撑伞 | standing upright, leaning, looking back, lifting skirt, holding umbrella |
| 坐姿 | 端坐、斜倚、盘坐、跪坐 | sitting upright, reclining, cross-legged, kneeling |
| 卧姿 | 侧卧、仰卧、俯卧 | side-lying, supine, prone |
| 动态 | 舞蹈、抚琴、挥毫、赏花 | dancing, playing guqin, calligraphy, enjoying flowers |
| 手部 | 托腮、捻花、执笔、持扇 | chin on hand, holding flower, holding brush, holding fan |

### 构图关键词速查

| 类别 | 中文关键词 | English Keywords |
|------|-----------|-----------------|
| 传统 | 三远法、边角构图、留白、框景 | three distances, corner composition, negative space, framed view |
| 现代 | 三分法、黄金比例、对角线、中心对称 | rule of thirds, golden ratio, diagonal, center symmetry |

### 镜头关键词速查

| 类别 | 中文关键词 | English Keywords |
|------|-----------|-----------------|
| 景别 | 特写、近景、中景、全景、远景 | close-up, medium shot, full body, wide shot, extreme wide |
| 角度 | 平视、仰视、俯视、斜视 | eye-level, low angle, high angle, Dutch angle |
| 焦距 | 广角、标准、长焦、微距 | wide-angle, standard, telephoto, macro |

---

## 7. 注意事项 Notes

1. **姿态安全**：所有姿态描述遵循 CGfan 安全指南，避免挑逗、低俗化表达
2. **物理支撑**：姿态描述应包含明确的物理支撑点（倚靠物、支撑面），避免悬空不自然
3. **受力肩膀**：倚靠类姿态中，受力肩膀应描述为"放松下沉"
4. **手部简化**：手部姿态尽量简单明确，避免复杂交叠导致生成异常
5. **故事感**：每个姿态应暗示情节、情绪或时间，不只是物理位置
6. **朝代一致**：姿态应与服装朝代、场景氛围匹配（如唐代开放、宋代含蓄）
7. **构图服务叙事**：构图选择应服务于画面要传达的情绪和故事

---

*本文件为 CGfan 提示词生成系统的姿态与构图参考知识库，与 SKILL.md 中的76式动作库互补。动作库提供具体姿态的详细描述，本文件提供系统分类和英文提示词对照。*


