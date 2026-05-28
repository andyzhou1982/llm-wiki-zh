# llm-wiki-zh

Wiki 知识管理插件，用于 Claude Code。实现 Karpathy llm wiki 定义的 Ingest / Query / Lint 三大工作流。

## 功能

- **Ingest**（`/llm-wiki-zh:ingest`）—— 将原始资料导入为结构化 wiki 页面
- **Query**（`/llm-wiki-zh:query`）—— 基于 wiki 知识搜索并回答问题
- **Lint**（`/llm-wiki-zh:lint`）—— 对 wiki 进行健康检查和质量审核

## 安装

```bash
claude plugin marketplace add andyzhou1982/llm-wiki-zh
```

## 使用方法

### Ingest（导入）

导入一个或多个原始文件到 wiki：

```
/llm-wiki-zh:ingest raw/example.pdf raw/notes.md
```

或不带参数，扫描 raw/ 下所有文件：

```
/llm-wiki-zh:ingest
```

### Query（查询）

向 wiki 提问，获取基于 wiki 内容的回答：

```
/llm-wiki-zh:query 什么是费曼学习法？
```

### Lint（检查）

对 wiki 进行健康检查：

```
/llm-wiki-zh:lint
```

## 项目结构

```
wiki/
├── sources/      # 来源摘要页
├── entities/     # 实体页（人物、书籍、项目）
├── concepts/     # 概念页（方法、理论、模型）
├── comparisons/  # 比较分析页
├── overview/     # 总览/综合页
├── index.md      # 内容索引
└── log.md        # 操作日志
```
