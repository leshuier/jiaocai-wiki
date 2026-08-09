# 教材知识图谱（jiaocai-wiki）

初中教材知识库，独立 Obsidian Vault + git 仓库。

采用 Karpathy **LLM Wiki 模式**：不是每次临时 RAG，而是让 LLM 持续编译、维护、交叉引用这一份持久化知识图谱。

## 三层结构

- `raw/` — 原始教材 PDF（math/physics/wuli/yingyu），**不可变**
- `schema/` — schema.md 维护规约（agent 操作手册）
- `wiki/` — LLM 维护的知识层：书档案、概念、方法、考点、综述、索引

## 四本教材

| 文件 | 内容 | 页数 |
|---|---|---|
| math.pdf | 数学 | 215 |
| physics.pdf | 物理 | 235 |
| wuli.pdf | 物理 | 203 |
| yingyu.pdf | 英语 | 200 |

## 使用

- 用 Obsidian 打开本目录（vault）
- 图谱总览：`wiki/教材知识图谱.canvas`
- 查询：先读 `wiki/index.md`
- 摄入新资料 / 维护：遵循 `schema/schema.md`