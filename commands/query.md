---
name: llm-wiki-zh:query
description: 查询 wiki 知识库。通过索引、标签和内容搜索已有 wiki 页面，综合生成带引用的回答。
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
argument-hint: "<问题文本>"
---

# Query 命令

从已有 wiki 知识库中搜索并综合回答。

## 执行流程

1. **解析问题**：从参数中提取核心概念、实体或主题
2. **定位候选页面**：通过 `wiki/index.md`、frontmatter 标签、内容关键词和 summary 字段搜索。按文件路径去重。若候选超过 10 个，优先索引和标签匹配结果
3. **阅读并综合**：读取所有候选页面，**仅基于 wiki 内容**综合回答。**不引入外部知识** —— 明确说明知识缺口
4. **建议贡献 wiki**：若回答涉及有价值的比较或综合分析，建议创建新的 wiki 页面（需用户确认）
5. **记录日志**：若创建了新页面，追加记录到 `wiki/log.md`

## 兜底策略

若无相关页面，通知用户并建议运行 `/llm-wiki-zh:ingest` 添加相关资料。

## 回答格式

1. 直接回答（2-3 句）
2. 支撑细节，附 `[[wikilink]]` 引用
3. wiki 覆盖缺口
4. 新建 wiki 页面建议（如适用）

加载 `llm-wiki-zh:query` skill 以获取详细工作流和页面格式指引。
