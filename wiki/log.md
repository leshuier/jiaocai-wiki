---
title: "操作日志"
tags: [日志]
created: 2026-08-09
updated: 2026-08-09
---

# 操作日志（log）

按时间追加记录每一次 ingest / question / lint。

## 2026-08-09
### [2026-08-09] ingest | 四本教材照片 → OCR（首次搭建）
- **来源**：手机拍摄的 4 本教材照片（853 张）→ PDF → OCR 全文
  - `raw/books/*.pdf`（4 本）
  - `raw/ocr/{math,physics,wuli,yingyu}.txt`（共 853 页文本）
- **动作**：
  - 初始化独立 git 仓库 + Obsidian vault（`jiaocai-wiki/`）
  - 建立 schema（`schema/schema.md`）
  - 建 4 个书档案页（books/）
  - 建 12 个核心概念页（concepts/：数学6、物理6、英语3）
  - 建 3 个老谭提分绝招方法页（methods/，浓缩 148 口诀）
  - 更新 `index.md`、创建 `overview.md`
- **注**：OCR 中文识别在公式/图形页有噪声，引用页码在 `raw/ocr/*.txt` 中可二次核对。

### [2026-08-09] question | 图谱位置
- 用户确认：作为**独立仓库**管理 → 建独立 vault + git。

## 待办
- [ ] Lint：孤儿页检查（首次）
- [ ] 补充概念页缺口（overview 中列出的待补项）
- [ ] 与 Obsidian 连接 QA