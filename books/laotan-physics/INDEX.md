# 老谭物理 — Skill Index

> 共产出 **5** 个 skills。148 条口诀仍在 `wiki/methods/`，不做成 148 个 skill。
> 处理时间: 2026-08-18

## 关于这本书

- **作者**: 谭清军
- **一句话主旨**: 生活讲懂 × 实验做会 × 口诀得分
- **整书理解**: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- **术语**: [GLOSSARY.md](./GLOSSARY.md)

## Skill 列表

- [`laotan-three-levers`](./laotan-three-levers/SKILL.md) — 讲题三杠杆
- [`laotan-combo-four`](./laotan-combo-four/SKILL.md) — 绝招四件套
- [`laotan-freq-priority`](./laotan-freq-priority/SKILL.md) — 考频 × 缺口
- [`laotan-mother-problem`](./laotan-mother-problem/SKILL.md) — 母题+变式
- [`laotan-dianbo`](./laotan-dianbo/SKILL.md) — 点拨避坑

## 引用图

```mermaid
graph LR
    L[laotan-three-levers] -->|composes-with| C[laotan-combo-four]
    C -->|composes-with| M[laotan-mother-problem]
    C -->|composes-with| D[laotan-dianbo]
    F[laotan-freq-priority] -->|composes-with| C
    D -.->|contrasts-with| E[xueba-error-pairs]
```

## 推荐调用顺序

1. 听不懂 → three-levers
2. 要口诀 → combo-four（禁止裸口诀）
3. 巩固 → mother-problem
4. 概念陷阱 → dianbo
5. 复习计划 → freq-priority

旧版 `skills/laotan/SKILL.md` 大而全包已拆分。
