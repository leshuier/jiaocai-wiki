# 学霸手账系列 — Skill Index

> 三册共用记忆法 + 各科独有。共产出 **9** 个 skills（另 5 个在老谭目录）。
> 处理时间: 2026-08-18

## 关于这本书

- **作者**: 杨友明 主编
- **一句话主旨**: 红膜/图示/拆分/浓缩/联想，把不懂压成可翻可测的手账页
- **整书理解**: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md) ；分册见 `../xueba-junior-*/BOOK_OVERVIEW.md`
- **术语**: [GLOSSARY.md](./GLOSSARY.md)

## Skill 列表

### 系列共用

- [`xueba-five-compress`](./xueba-five-compress/SKILL.md) — 五法选用
- [`xueba-hongmo-quiz`](./xueba-hongmo-quiz/SKILL.md) — 红膜遮-说-揭
- [`xueba-error-pairs`](./xueba-error-pairs/SKILL.md) — 易错成对

### 数学独有（文件在 `../xueba-junior-math/`）

- [`math-nine-topics`](../xueba-junior-math/math-nine-topics/SKILL.md) — 九大专题路由
- [`math-mnemonic-cue`](../xueba-junior-math/math-mnemonic-cue/SKILL.md) — 口诀当线索

### 物理独有（`../xueba-junior-physics/`）

- [`physics-lab-six`](../xueba-junior-physics/physics-lab-six/SKILL.md) — 实验六段
- [`physics-three-diagrams`](../xueba-junior-physics/physics-three-diagrams/SKILL.md) — 三大作图

### 英语独有（`../xueba-junior-english/`）

- [`english-three-layers`](../xueba-junior-english/english-three-layers/SKILL.md) — 三层路由
- [`english-exam-beats`](../xueba-junior-english/english-exam-beats/SKILL.md) — 题型三拍

## 引用图

```mermaid
graph LR
    FC[xueba-five-compress] -->|composes-with| HM[xueba-hongmo-quiz]
    FC -->|composes-with| EP[xueba-error-pairs]
    HM --> EL[english-three-layers]
    EL -->|composes-with| EB[english-exam-beats]
    NT[math-nine-topics] -->|composes-with| MC[math-mnemonic-cue]
    LS[physics-lab-six] -.->|contrasts-with| TD[physics-three-diagrams]
```

## 推荐学习/调用顺序

1. 记不住 → five-compress → hongmo-quiz
2. 分不清 → error-pairs
3. 数学压轴 → nine-topics；口诀 → mnemonic-cue
4. 物理实验/作图分流
5. 英语先三层再三拍

## 审计轨迹

- 候选: [candidates/](./candidates/)
- 淘汰: [rejected/](./rejected/)
