# laotan 老谭物理教学法（技能包）

> 源自《老谭物理·提分绝招》（谭清军，好课在线，148 个提分绝招）

## 这是什么

一个 **opencode 技能（skill）**：把老谭物理的"3 大杠杆 + 148 口诀 + 考频排序 + 讲题五步法"
封装成 AI 助手可直接调用的教学法。用 `/laotan` 触发后，讲题、辅导提分、命制提分方案都按老谭心法走。

## 在其他设备安装

1. 把本目录的 `SKILL.md` 复制到目标设备的一个技能目录，例如：

   - opencode（用户级）：`~/.config/opencode/skills/laotan/SKILL.md`
   - 或项目级：`<仓库>/.opencode/skills/laotan/SKILL.md`

2. **重启 opencode 会话**（技能列表是启动时缓存的）

3. 输入 `/laotan` 即可调用

## 取材边界（重要）

本技能只取材于**老谭教材**《老谭物理·提分绝招》（`raw/books/physics.pdf` / `raw/ocr/physics.txt`，235 页）。
其他三本《学霸手账》（math/wuli/yingyu）是另一作者体系，本技能不使用其内容。

## 依赖的知识图谱

完整的口诀明细（148 个绝招、3 年考频数据）在同一个仓库的：

- `wiki/methods/提分绝招-声光篇.md`（绝招 1-28）
- `wiki/methods/提分绝招-力热篇.md`（绝招 29-100）
- `wiki/methods/提分绝招-电学篇.md`（绝招 106-148）
- `wiki/老谭物理-精神内核.md`

建议连同本仓库一起拉取，技能与知识图谱配套使用效果最佳。

## 文件来源

- 本体：`/home/test/.config/opencode/skills/laotan/SKILL.md`
- 本目录副本与源文件 md5 一致（`59eb6f6f81693144c64846ea90380705`）