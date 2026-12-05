# aiartgallery-image-reverse-prompt

**AI art gallery | @sandmrk** 的图片反推提示词技能仓库。

给一张参考图，反推出一份能直接拿去生图的完整提示词——不是「描述这张图」，而是把图拆开量过、再按生成端的脾气重新组装：构图几何、姿态解剖、人物造型、光色结构、材质渲染、景深空气，六层逐项落词。

## 这套方法包含什么

- **六层结构提取**：几何坐标（关键主体边界框＋相对比例锁）→ 姿态解剖 → 人物造型 → 光色结构（色值之外连亮度/对比分布一起提取）→ 材质渲染逻辑 → 景深与空气
- **光影复刻协议**：复刻先判光——关键受光区裁出放大读高光图，先定全图调性，再落逐项高光
- **结构控制协议**：元素计数锁、发丝走向、遮挡分工、否定式定义、反默认脸
- **人物五维审计**：动作 / 表情生理 / 眼神（独立成维）/ 造型 / 光影，读不出就标「看不清」，不猜
- **风格 DNA 资产协议**：系列图建风格存档（只写风格不写主体）、禁用色清单、40 字风格种子、五个不可协商特征验收
- **括号体输出格式（mode-91）**：紧凑括号体、Negative 一行、Signature 收尾，全词 ≤3000 字符

## 仓库结构

```
SKILL.md                     技能正本：完整工作流与全部纪律
references/
  bracket-format-mode91.md   输出格式正本（括号体 mode-91）
  portrait-craft-checklist.md 人像写词与验收清单
  china-dynasty-style-guide.md 中国朝代风格指南（古风图先定朝代）
  recreation-meta-prompt.md  复刻元提示词
  mj-tone-preset.md          MJ 基调预设
  absorbed-prompt-craft-20261113.md  外部方法吸收记录（提示词工艺）
  absorbed-lunarxuan-20261101.md     外部方法吸收记录（LunarXuan 反推法）
  absorbed-her-pack-20261205.md      外部方法吸收记录（另一条反推专线技能包：三层前置/投影签名/静帧情绪证据等）
  pose-composition-bank.md   姿态构图词库（编号姿态＋中英对照，按图取用）
  dynasty-light-bank.md      朝代光照与渲染词库（光型色温＋唐宋秦光气质）
```

## 使用

把 `SKILL.md` 与 `references/` 一起交给你的 AI 助手（或放进它的技能目录），再给它一张参考图即可。成品提示词默认面向 GPT Image 类模型，英文撰写、自然文风——量测做在内部，词面不露数字与坐标。

---

*AI art gallery | @sandmrk — 方法在实战中迭代：每条纪律背后都是一次真实翻车或一次用户纠正。*
