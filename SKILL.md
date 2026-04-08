---
name: llm-wiki
description: >-
  基于 Karpathy LLM Wiki 模式的个人知识库管理。支持初始化知识库、摄入素材（ingest）、
  查询知识（query）、健康检查（lint）、状态统计（status）。当用户提到知识库、wiki、
  /init-wiki、/ingest、/query、/lint、/status 时使用此 skill。
---

# LLM Wiki — 个人知识库

LLM 增量构建并维护一个持久化的 Markdown wiki，而非每次从原始文档重新推导。知识编译一次，持续维护，随素材增长而复利积累。

**语言约定**：所有 wiki 内容使用中文。

## 知识库结构

```
<wiki_root>/                   # Obsidian Vault 根目录
├── raw/                       # 原始素材（只读，LLM 不得修改）
│   ├── articles/              # 网页文章
│   ├── books/                 # 书籍章节
│   ├── media/                 # 播客、视频字幕、演讲稿
│   └── assets/                # 图片附件
├── wiki/                      # 知识 Wiki（LLM 维护）
│   ├── index.md               # 全局索引
│   ├── log.md                 # 操作日志
│   ├── entities/              # 人物、项目、产品、工具、公司
│   ├── concepts/              # 方法论、技术概念、框架
│   ├── sources/               # 来源摘要（与原始素材一一对应）
│   └── syntheses/             # 跨源综合分析
```

**核心规则**：
- `raw/` 只读，LLM 绝不修改
- `wiki/` 由 LLM 完全维护
- 使用 Obsidian `[[双链]]` 做交叉引用
- 新信息与已有页面矛盾时，明确标注矛盾，不静默覆盖

## 页面模板

```markdown
---
type: entity | concept | source | synthesis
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

**类型要点**：
- **entity**：人/项目/产品/工具/公司 — 基本信息、特征、关系
- **concept**：方法论/概念/框架 — 定义、原理、应用、区别
- **source**：来源摘要 — 来源信息、核心论点、关键事实、引用
- **synthesis**：综合分析 — 研究问题、来源列表、分析、结论、开放问题

---

## 操作指令

### /init-wiki <路径>

在指定路径初始化一个全新的 LLM Wiki 知识库。

**步骤**：
1. 确认目标路径（默认当前工作目录）
2. 创建目录结构：
   ```
   mkdir -p raw/articles raw/books raw/media raw/assets
   mkdir -p wiki/entities wiki/concepts wiki/sources wiki/syntheses
   ```
3. 创建 `wiki/index.md`（空索引，含四个分类 section）
4. 创建 `wiki/log.md`（含初始化记录）
5. 如果是 Obsidian vault，将附件路径设为 `raw/assets`（修改 `.obsidian/app.json` 添加 `"attachmentFolderPath": "raw/assets"`）
6. 输出初始化完成摘要

### /ingest <URL 或素材路径>

摄入一个原始素材到 wiki。接受 URL 或本地文件路径。一次 ingest 可能触及 10-15 个页面。

**输入判断**：
- **URL**（以 http:// 或 https:// 开头）→ 先抓取并保存，再处理
- **本地路径**（raw/ 下已有文件）→ 直接处理

**步骤**：

1. **抓取**（仅 URL 输入时）：
   - 使用 WebFetch 获取网页内容
   - 转为干净的 Markdown 格式，保留：标题、正文、图片、作者、日期
   - 在文件顶部添加来源元数据：
     ```markdown
     ---
     url: <原始URL>
     title: <文章标题>
     author: <作者（如有）>
     date: <发布日期（如有）>
     fetched: YYYY-MM-DD
     ---
     ```
   - 保存到 `raw/articles/<标题slug>.md`（文件名用英文短横线连接，去除特殊字符）
   - 如文章包含关键图片，下载到 `raw/assets/` 并更新 Markdown 中的引用路径
2. **阅读**：完整读取素材，理解内容
3. **讨论**：向用户汇报关键发现，确认重点方向
4. **写摘要**：在 `wiki/sources/` 创建来源摘要页
5. **更新实体**：为重要实体创建或更新 `wiki/entities/` 页面
6. **更新概念**：为重要概念创建或更新 `wiki/concepts/` 页面
7. **更新索引**：将所有新页面添加到 `wiki/index.md`
8. **记录日志**：在 `wiki/log.md` 顶部追加 ingest 记录

**注意**：宁可多更新不要遗漏关键关联。

### /query <问题>

基于 wiki 回答知识性问题。

**步骤**：
1. **查索引**：读 `wiki/index.md`，定位相关页面
2. **深入阅读**：读取相关 wiki 页面，必要时追溯原始素材
3. **综合回答**：基于 wiki 内容回答，标注信息来源
4. **回写判断**：如产生有价值的新综合分析，询问用户是否写回 `wiki/syntheses/`

### /lint

检查 wiki 健康度，输出报告。

**检查项**：
- [ ] 矛盾检测：不同页面间互相矛盾的说法
- [ ] 过时信息：被新素材取代但未更新的旧结论
- [ ] 孤立页面：没有任何入链的页面
- [ ] 缺失页面：被 `[[双链]]` 引用但不存在的页面
- [ ] 缺失交叉引用：内容相关但未互相链接的页面
- [ ] 信息空白：已有主题中明显缺失的角度

**输出**：问题列表 + 建议修复方案。

### /status

显示 wiki 统计信息。

**输出内容**：
- 各目录页面数（entities / concepts / sources / syntheses）
- 总页面数
- 最近 5 条 log 记录
- raw/ 中未 ingest 的素材（存在于 raw/ 但没有对应 source 页的文件）

---

## index.md 格式

```markdown
## 实体
- [[名称]] — 一句话描述

## 概念
- [[名称]] — 一句话描述

## 来源摘要
- [[标题]] — 一句话描述（类型，日期）

## 综合分析
- [[标题]] — 一句话描述
```

## log.md 格式

按时间倒序，每条记录：

```markdown
## [YYYY-MM-DD] 操作类型 | 标题

描述。涉及页面：[[页面1]]、[[页面2]]、...
```

操作类型：`init`、`ingest`、`query`、`lint`、`update`。
