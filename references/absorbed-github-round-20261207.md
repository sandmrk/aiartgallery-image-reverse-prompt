# GitHub 同类库调研吸收记录（2026-12-07，技能 v1.6.0）

用户令：以本机体系为基础，去 GitHub 找同类开源库、吸取优点、分批实施、不用问。调研全程笔记存 `~/workspace/video/prompt-craft/github_reverse_skills_study_20261207.md`（含候选仓清单、star、阅读深度、没拿清单与原因）。

## 来源与证据层级
- LunarXuan/image-prompt-reverse（1,351★）：SKILL.md 与 references/analysis-framework.md **原文亲读**（只读克隆，系统标执行风险，全程只读文本、未运行）。
- luozhilzh/image-prompt-reverse（73★）：SKILL.md **原文亲读**（GitHub 网页全文）。
- liangdabiao/image-prompt-studio、Zemon-tech image-style-reverse-engineer、freestylefly/awesome-gpt-image-2、image-evaluator、chaofengc/IQA-PyTorch、IDEA-Research/GroundingDINO、linzhiqiu/t2v_metrics、richzhang/PerceptualSimilarity：经两路调研深读 README/文档后转述，本机未逐字复核原文——吸收时只取其方法要点，不引原文措辞。

## 吸收六件（落点）
1. **迭代修词冻结协议 → 新增 §1.22**。源：LunarXuan「根据生成结果修词」（保留已奏效语句、只改造成歧义或遗漏的 1–2 处）＋ liangdabiao 字段级 diff 与冻结率报告。本机实证锚：敦煌飞天 R15 只想改眼神、光段被顺带改动带平整图光影（失败库第 11/12 例）——本机此前有单变量纪律的实践、无成文的词面冻结核对，本条补齐。
2. **多主体登记 → §1.6 第 9 条**。源：Nano-Banana 条目库的多主体 elements 数组（逐主体 details）＋ GenAI-Bench 组合性分类。本机锚：多人/群像审计是专家评审时已登记的弱项；视频线双人替换串脸同源。
3. **待装工具登记 → §2.5 几何维**。源：pyiqa（LPIPS/DISTS/SSIM/PSNR 一包到位）、image-evaluator（ArcFace 身份距离、DINOv2 结构相似、MetricRegistry 声明式登记法）、GroundingDINO（计数与 bbox IoU）。本机原状：§2.5 只写「未装、列为待装」无具体路径，本条点名到包与用途；安装须用户点头＋装后小样校准，本轮未装。
4. **嵌入相似度定位 → §2.5 几何维同段**。源：prompt inversion 研究（PH2P/PEZ；arXiv 2408.06502 对比研究）——反推词的 CLIP 相似度是成图相似度的差代理。与本机「量化是报警器」总则合流成文。
5. **色温 Kelvin 审计字段 → §2.5 色彩维色温项**。源：Zemon 18 维取证的 `lighting_quality_Kelvin_ratio` 字段。本机原状：色温只有 R/B 比值一闸；Kelvin 只入审计作归因参考、不入词面（守 §1.9.2）。
6. **色板防入画 → §2.5 色彩维新段**＋**验收题序 → §2.5 细节维**。源：luozhilzh 配色控制卡自检条（核心色只作约束、不得以色块/条纹/图案形式进入画面）；VQAScore/DSG 的原子断言是非题＋依赖 DAG（父题错则子题不计分）。

## 没拿
- 惊艳增强层（与纯复刻定位冲突）；单一事实源 JSON 中间层（MAJOR 级骨架变更，登记为提案待用户拍板）；分数式占比语言（记 A/B 变量）；CLIP 词库打分（备查）；OCR text_slots（与 E 级证据同源，不重复立规）；指标包立即安装（未授权装包，只登记）。
