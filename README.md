# LLM Wiki

基于 Karpathy LLM Wiki 模式的个人知识库管理系统。

## 简介

LLM Wiki 是一种增量构建并维护持久化 Markdown 知识库的方法。不同于每次从原始文档重新推导，知识只需编译一次，持续维护，随素材增长而复利积累。

**核心特点：**
- 📚 **持久化知识库** - 知识只编译一次，持续维护
- 🔗 **双链引用** - 使用 Obsidian `[[双链]]` 做交叉引用
- 🤖 **LLM 维护** - 由 LLM 自动维护 wiki 内容
- 📝 **中文优先** - 所有 wiki 内容使用中文

## 知识库结构

```
<wiki_root>/                   # Obsidian Vault 根目录
├── raw/                       # 原始素材（只读，LLM 不得修改）
│   ├── articles/              # 网页文章
│   ├── books/                 # 书籍章节
│   ├── media/                 # 播客、视频字幕、演讲稿
│   ├── assets/                # 图片附件
│   └── bookmarks/             # 收藏的网站/GitHub项目
├── wiki/                      # 知识 Wiki（LLM 维护）
│   ├── index.md               # 全局索引
│   ├── log.md                 # 操作日志
│   ├── entities/              # 人物、项目、产品、工具、公司
│   ├── concepts/              # 方法论、技术概念、框架
│   ├── sources/               # 来源摘要（与原始素材一一对应）
│   ├── syntheses/             # 跨源综合分析
│   ├── notes/                 # 随手记
│   │   ├── work/              # 工作相关
│   │   ├── thoughts/          # 灵感/想法
│   │   └── daily/             # 日常记录
│   └── bookmarks/             # 收藏摘要
│       ├── websites.md        # 网站收藏列表
│       └── github-projects.md # GitHub项目收藏列表
```

## 快速开始

### 1. 初始化知识库

```bash
# 在指定路径创建新的 wiki
/init-wiki <路径>
```

### 2. 摄入素材

```bash
# 从 URL 摄入文章
/ingest <URL>

# 或摄入本地文件
/ingest <文件路径>
```

### 3. 查询知识

```bash
# 基于 wiki 回答知识性问题
/query <问题>
```

### 4. 健康检查

```bash
# 检查 wiki 健康度
/lint
```

### 5. 查看状态

```bash
# 显示 wiki 统计信息
/status
```

### 6. 随手记

```bash
# 快速记录一条笔记
/note <内容> [--tag <标签>]

# 示例
/note 今天解决了某个bug --tag work
```

### 7. 收藏网址/项目

```bash
# 收藏网站或 GitHub 项目
/bookmark <URL> [描述] [--tag <标签>]

# 示例
/bookmark https://github.com/xxx/yyy 一个不错的工具 --tag AI
```

## 页面类型

| 类型 | 说明 | 存放位置 |
|------|------|----------|
| **entity** | 人/项目/产品/工具/公司 | `wiki/entities/` |
| **concept** | 方法论/概念/框架 | `wiki/concepts/` |
| **source** | 来源摘要 | `wiki/sources/` |
| **synthesis** | 综合分析 | `wiki/syntheses/` |
| **note** | 随手记 | `wiki/notes/` |
| **bookmark** | 收藏 | `wiki/bookmarks/` |

## 页面模板

```markdown
---
type: entity | concept | source | synthesis | note | bookmark
tags: [标签1, 标签2]
sources: [素材路径或URL]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

一句话摘要。

## 正文

（结构化内容）

## 相关页面

- [[相关页面1]]
- [[相关页面2]]
```

## 核心规则

1. **`raw/` 只读** - LLM 绝不修改原始素材
2. **`wiki/` 由 LLM 完全维护** - 自动更新实体、概念、来源摘要
3. **使用 Obsidian 双链** - `[[页面名]]` 做交叉引用
4. **矛盾标注** - 新信息与已有页面矛盾时，明确标注，不静默覆盖

## 灵感来源

本项目基于 [Andrej Karpathy](https://karpathy.ai/) 的 LLM Wiki 理念构建。

## License

MIT
