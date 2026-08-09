# 教材知识图谱 Wiki — Schema（Vault 级维护指南）

> 本文档定义 **jiaocai-wiki** 的结构、惯例和工作流程。
> 本知识库由 LLM Agent 维护，采用 Karpathy LLM Wiki 模式（持续编译知识，而非每次查询临时 RAG）。

## 一、三层架构

| 层 | 路径 | 谁写 | 谁读 | 说明 |
|---|---|---|---|---|
| **Raw Sources** | `raw/` | 人类 | LLM | 原始教材 PDF/OCR 文本，永不修改 |
| **The Wiki** | `wiki/` | LLM | 人类 + LLM | LLM 全权维护，创建/更新/交叉引用 |
| **The Schema** | `schema/` | 人机共进化 | LLM | 本文件 |

## 二、目录结构

```
jiaocai-wiki/
├── raw/                      # 原始资料 — 不可变
│   ├── books/                #   教材 PDF 原件（math.pdf 等）
│   ├── ocr/                  #   逐页 OCR 文本（每书一 txt）
│   └── README.md
├── wiki/                     # Wiki — LLM 维护
│   ├── overview.md           # 综述页：四本教材整体知识蓝图
│   ├── index.md              # 索引：每页一条
│   ├── log.md                # 操作日志（追加式）
│   ├── books/                # 每本书的档案页
│   ├── concepts/             # 学科概念页（数学/物理/英语）
│   ├── methods/              # 解题方法 / 提分技巧页
│   ├── questions/            # 题型 / 考点档案
│   └── summaries/            # 跨书综合总结（复习提纲等）
└── schema/
    └── schema.md             # 本文件
```

## 三、页面格式约定

### 通用 Frontmatter

```yaml
---
title: "页面标题"
tags: [数学|物理|英语, 概念|方法|考点, ...]
created: YYYY-MM-DD
updated: YYYY-MM-DD
related:
  - "[[其他页面]]"
sources:
  - "[[raw/books/math.pdf]]"
---
```

### 页面类型

- **books/**（书档案页）：书名、作者、册别、适用年级、模块结构、整书思想
- **concepts/**（概念页）：定义、公式、核心要点、关联概念、来源页码
- **methods/**（方法页）：解题套路、提分绝招、步骤化做法
- **questions/**（考点页）：题型模式、常见考法、易错点
- **summaries/**（综合页）：跨章跨书的提纲、对比

## 4、工作流

### Ingest（摄入新源）
1. 读 `raw/ocr/<book>.txt` 或 PDF
2. 建 `wiki/books/<book>.md` 书档案页
3. 创建/更新 concept、method、question 页面（带来源页码）
4. 更新 `index.md`，追加 `log.md`

### Query
1. 读 `index.md` 定位页面 → 综合回答 → 有价值回答归档进 `summaries/`

### Lint（健康检查）
- 矛盾、过时、孤儿页、缺失概念、弱链接、建议新方向

## 五、命名与风格
- 文件名：中文为主（教材内容天然中文，便于人类阅读）；内部链接用 `[[页面名|显示文本]]`
- 日期：`YYYY-MM-DD`；标签：`数学` `物理` `英语` `概念` `考点` `方法` `P-老谭物理` `P-学霸数学` 等来源标
- 所有引用必须能回溯到具体页码（OCR 有 `===== PAGE N =====` 分页标记）

## 六、Obsidian 整合
- `[[wikilink]]` 链接；YAML frontmatter 供 Dataview 查询
- 总览 Canvas：`wiki/教材知识图谱.canvas`
- 整个 `jiaocai-wiki/` 是独立 git 仓库，保留版本历史