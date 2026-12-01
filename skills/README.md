# 四本教材 · 原子技能包

用仓颉流程从四本初中教辅蒸馏出的 **14 个可调用 skill**，面向家庭辅导和中考冲刺。

知识点仍在仓库 `wiki/`；本包只装「怎么教 / 怎么记 / 怎么提分」。旧版大而全的 `laotan` 已拆开，只保留为分发入口。

| 来源 | 书 | 本包技能数 |
|---|---|---|
| 学霸手账系列（共用） | 杨友明 · 数学 / 物理 / 英语 | 3 |
| 学霸手账 · 数学 | 杨友明 | 2 |
| 学霸手账 · 物理 | 杨友明 | 2 |
| 学霸手账 · 英语 | 杨友明 | 2 |
| 老谭物理 · 提分绝招 | 谭清军 | 5 |

---

## 何时用哪个

### 学霸手账（三册共用）

| 场景 | skill |
|---|---|
| 记不住、太抽象、选哪种记法 | `xueba-five-compress` |
| 红膜 / 遮盖自测 | `xueba-hongmo-quiz` |
| 两个概念搞反、易错点 | `xueba-error-pairs` |

### 数学

| 场景 | skill |
|---|---|
| 压轴不像某一章、专题题型 | `math-nine-topics` |
| 运算/几何口诀（只当线索，不当证明） | `math-mnemonic-cue` |

### 物理学霸手账

| 场景 | skill |
|---|---|
| 实验探究题、实验注意 | `physics-lab-six` |
| 作图题（力 / 光 / 电磁） | `physics-three-diagrams` |

### 英语

| 场景 | skill |
|---|---|
| 语法不会：先定词法 / 句法 / 题型 | `english-three-layers` |
| 完形、阅读、写作等试卷技巧 | `english-exam-beats` |

### 老谭物理

| 场景 | skill |
|---|---|
| 听不懂、用生活讲 | `laotan-three-levers` |
| 要口诀 / 绝招（必须四件套，禁止只丢一句） | `laotan-combo-four` |
| 中考前先抓哪、148 条怎么排 | `laotan-freq-priority` |
| 母题和变式 | `laotan-mother-problem` |
| 点拨、光线/超声这类坑 | `laotan-dianbo` |

`laotan/` 是兼容入口：提到「老谭」时指向上面 5 个，不再一次塞 148 条口诀。口诀原文在原仓库 `wiki/methods/提分绝招-*.md`。

---

## 安装

每个技能一个目录，内含 `SKILL.md`（必装），以及 `test-prompts.json` / `test-results.md`（测试用，可一并复制）。

把目录复制到宿主的 skills 路径后，**新开一轮对话**才会稳定加载。

### Cursor（推荐，本包默认）

```bash
# 用户级（所有项目可用）
cp -r xueba-* math-* physics-* english-* laotan-* ~/.cursor/skills/

# 或当前项目
cp -r xueba-* math-* physics-* english-* laotan-* <项目>/.cursor/skills/
```

### Claude Code

```bash
cp -r xueba-* math-* physics-* english-* laotan-* ~/.claude/skills/
# 或项目级：<项目>/.claude/skills/
```

### 其他（OpenCode 等）

复制到该工具文档写明的 skills 目录，重启会话。

---

## 目录说明

```
jiaocai-skills/
├── README.md                 # 本文件
├── xueba-five-compress/
├── xueba-hongmo-quiz/
├── xueba-error-pairs/
├── math-nine-topics/
├── math-mnemonic-cue/
├── physics-lab-six/
├── physics-three-diagrams/
├── english-three-layers/
├── english-exam-beats/
├── laotan-three-levers/
├── laotan-combo-four/
├── laotan-freq-priority/
├── laotan-mother-problem/
├── laotan-dianbo/
└── laotan/                   # 兼容入口，可选
```

构建审计（整书理解、候选、验证）在原仓库 `books/`，不在本 zip 内。

---

## 使用约定（家庭辅导）

1. 先诊断「哪一页哪一题不会」，再调用对应 skill。
2. AI 只当第二问：引导不代答。
3. 物理口诀必须配题型闸门 + 原理 + 母题，禁止裸背。
4. 数学口诀只当提取线索，不能当证明。
5. 考频不能覆盖个人缺口：不会读数时，读数先于明星口诀。
