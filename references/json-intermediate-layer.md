# JSON 中间层（单一事实源）

立项：2026-12-14 用户拍板。源流：Reprompt「文本词＋JSON 词双出」的机制启发，经 gpt-6.1-sol 分析建议「定义本技能自己的 JSON 中间层」，用户立项。第三方 JSON 输出不作审计来源，本层只承载本机审计结果。

## 定位

每单一份 `<order>_audit.json`，是该单的单一事实源：审计先入 JSON，再由 JSON 编译出 mode-91 存档词、投喂叙事体、展示词；成图实测回填 O 账。散文审计 md 退为可读视图，与 JSON 冲突时以 JSON 为准并回改 md。数值、坐标、百分比只活在本层与审计层，编译入词时按 §0 第 4 条转关系句。

## 结构（schema_version 1）

```json
{
  "schema_version": 1,
  "meta": {"order": "", "date": "", "intent": "忠实复刻|只改点名处|换风格|改光线|做变体",
           "route": "R1-T|R1-S|R1-M|R2-E", "source_image": "", "skill_version": ""},
  "canvas": {"w": 0, "h": 0, "aspect": 0.0, "nearest_ratio": "", "target_ratio": ""},
  "precheck": {},
  "mood": {"visual_core": "", "intent": "", "holds_when": [], "breaks_when": [], "enhance_toward": ""},
  "non_negotiables": ["", "", "", "", ""],
  "facts_F": {
    "elements": [], "counts": {}, "coordinates": [], "relations": [],
    "person": {"face": "", "expression": "", "gaze": "", "body": "", "hair": ""},
    "lighting": {"key": "", "highlights": [], "lit_list": [], "dark_complement": []},
    "materials": [], "style_dna": {"palette": [], "banned_colors": [], "seed": ""}
  },
  "constraints": [
    {"id": "C01", "object": "", "fact": "", "measured": "", "evidence": "实测|估读|检测器",
     "priority": "不可释放|关键|普通", "depends_on": [],
     "enhance_status": "禁止改动|允许增强|明确修改",
     "compile_sentence": "", "verify": "", "result": "未验|通过|偏差|未执行|不可验证"}
  ],
  "target_T": {"enhancements": [], "authorized_changes": []},
  "compensation_C": [{"bias": "", "countermeasure": "", "route": ""}],
  "sacrifice_order": [],
  "unknowns": [{"item": "", "missing_evidence": ""}],
  "negative": [],
  "compile": {"mode91_file": "", "narrative_file": "", "display_file": ""},
  "outcomes_O": [
    {"round": 1, "file": "", "canvas": "", "metrics": {}, "verdict": "", "failures": []}
  ]
}
```

## 纪律

1. **四账不污染**（§1.27）：facts_F 只记原图事实，纠错须重新取证；target_T 与 compensation_C 不回写 F；outcomes_O 只读追加。
2. **约束闭环**：priority 为不可释放或关键的约束，compile_sentence 与 verify 不许为空；编译前三查（覆盖/冲突/依赖）以本表为据，工具 `json_layer.py validate` 先行机检，人再亲查语义。
3. **未定项**：unknowns 每项必须写 missing_evidence；验收时未定项不计过不计错，交付明报残差（§0.1）。
4. **编译出口**：由 JSON 编译的成品词仍过 §0.1 出口检查（无百分比坐标圆括号、尾部结构、展示词与投喂词一致、不可释放约束有落点句）。
5. **迭代**：每轮只改登记过的变更项，constraints.result 与 outcomes_O 逐轮回填；语义冻结与文本冻结按 §1.27。
6. **防形式主义**：普通纹理细节合并登记不逐条编号；字段宁缺毋滥，空字段留空不编造（证据准入，§0.1）。

## 工具

`json_layer.py`（本机工具）：
- `template` 输出空白骨架。
- `validate <file.json>` 机检必填路径、五不可协商条数、约束闭环、未定项证据、四账齐全，输出问题清单与退出码。
