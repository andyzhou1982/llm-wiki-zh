---
name: llm-wiki-zh:ingest
description: 将原始资料导入 wiki。读取 raw/ 中的文件，提取要点，在 wiki/ 中创建来源/实体/概念页面。
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
argument-hint: "[文件1] [文件2] ...（可选；默认处理 raw/ 下所有文件）"
---

# Ingest 命令

将 `raw/` 中的原始资料导入 wiki 知识层。

## 执行流程

1. **解析参数**：若指定了文件，仅处理指定文件。若无参数，扫描 `raw/` 中所有未处理的文件（通过已有 `wiki/sources/` 页面的 `sources` frontmatter 字段判断）
2. **阅读并提取**：逐个读取文件，提取 3-7 条核心要点，与用户确认关键信息
3. **创建来源页**：在 `wiki/sources/<名称>.md` 写入来源摘要页，遵循 wiki 页面格式
4. **创建/更新关联页**：根据内容创建或更新实体页（`wiki/entities/`）和概念页（`wiki/concepts/`）
5. **更新索引和日志**：在 `wiki/index.md` 添加条目，在 `wiki/log.md` 追加记录

## 数据边界

- `raw/`：**只读**
- `wiki/`：**读写**
- 其他目录：**禁止修改**

## 错误处理

- **无法读取的文件**：报告错误，跳过该文件，继续处理其余文件
- **已处理过的文件**：若已有对应来源页，询问用户是重新导入还是跳过
- **提取结果为空**：若无法提取要点，通知用户并跳过页面创建
- **文件名冲突**：在 wiki 文件名后追加数字后缀

加载 `llm-wiki-zh:ingest` skill 以获取详细工作流和页面格式指引。
