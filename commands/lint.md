---
name: llm-wiki-zh:lint
description: 对 wiki 进行健康检查。扫描矛盾、过时内容、孤立页面、缺失的交叉引用，以及值得单独建页的概念。
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
argument-hint: ""
---

# Lint 命令

扫描 wiki 目录的质量问题并生成建议报告。

## 执行流程

1. **全面扫描**：编录 `wiki/` 下所有 `.md` 文件，读取 frontmatter，映射所有 `[[wikilink]]` 引用
2. **检测问题**：
   - **矛盾**：按共享标签分组页面，再用 Grep 在各组内查找关于同一实体/属性的冲突表述
   - **过时内容**：将 wiki 页面的 `updated` 日期与较新的原始资料对比
   - **孤立页面**：没有入站 wikilink 的页面
   - **缺失页面**：指向不存在页面的 wikilink；被提及 3 次以上但没有独立概念页的概念（阈值可根据 wiki 规模调整）
   - **弱交叉引用**：wikilink 少于 2 个的页面
3. **生成报告**：按严重程度组织发现（严重 / 警告 / 建议）
4. **等待确认**：用户确认具体操作前不做任何修改
5. **执行并记录**：执行已批准的修改，追加记录到 `wiki/log.md`

## 数据边界

- `raw/`：**只读**（作为事实来源）
- `wiki/`：**读写**（仅在用户确认后修改）

## 边缘情况

- **空 wiki**：报告无页面存在，建议先运行 `/llm-wiki-zh:ingest`
- **缺少 log.md**：先创建 `wiki/log.md` 并写入顶级标题，再追加记录
- **格式错误的 frontmatter**：在报告中标记该页面，跳过自动分析

加载 `llm-wiki-zh:lint` skill 以获取详细检测方法和页面格式参考。
