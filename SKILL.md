---
name: llm-wiki
description: >-
  基于 Karpathy LLM Wiki 模式的个人知识库管理。支持初始化知识库、摄入素材（ingest）、
  查询知识（query）、健康检查（lint）、状态统计（status）、随手记（note）、收藏（bookmark）。
  当用户提到知识库、wiki、/init-wiki、/ingest、/query、/lint、/status、/note、/bookmark 时使用此 skill。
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
- **note**：随手记 — 时间戳、内容、标签、关联上下文
- **bookmark**：收藏 — URL、标题、描述、标签、类型（website/github）

---

## 操作指令

### /init-wiki <路径>

在指定路径初始化一个全新的 LLM Wiki 知识库。

**步骤**：
1. 确认目标路径（默认当前工作目录）
2. 创建目录结构：
   ```
   mkdir -p raw/articles raw/books raw/media raw/assets raw/bookmarks
   mkdir -p wiki/entities wiki/concepts wiki/sources wiki/syntheses wiki/notes/work wiki/notes/thoughts wiki/notes/daily wiki/bookmarks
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

### /note <内容> [--tag <标签>]

快速记录一条笔记。

**参数**：
- `内容`：笔记正文（支持多行）
- `--tag`：可选，添加标签（如 `work`, `idea`, `bug`, `meeting`）

**步骤**：
1. 根据内容判断类别：
   - 工作相关 → `wiki/notes/work/`
   - 灵感/想法 → `wiki/notes/thoughts/`
   - 其他 → `wiki/notes/daily/`
2. 生成文件名：`YYYYMMDD-HHMMSS-<摘要>.md`
3. 使用模板创建笔记：
   ```markdown
   ---
   type: note
   tags: [标签1, 标签2]
   created: YYYY-MM-DD HH:MM:SS
   ---

   笔记内容。

   ## 上下文

   （如从对话中提取的相关背景）
   ```
4. 更新 `wiki/index.md` 添加笔记链接
5. 在 `wiki/log.md` 记录

### /bookmark <URL> [描述] [--tag <标签>]

收藏一个网站或 GitHub 项目。

**参数**：
- `URL`：网址（自动识别 GitHub 项目）
- `描述`：可选，一句话描述
- `--tag`：可选，标签（如 `工具`, `AI`, `待研究`, `参考`）

**步骤**：
1. **识别类型**：
   - GitHub URL (`github.com/用户/项目`) → 提取项目信息
   - 普通网站 → 抓取页面标题和简介
2. **保存原始信息**到 `raw/bookmarks/`：
   - GitHub 项目：保存项目 README 和元数据
   - 网站：保存页面内容快照
3. **创建/更新收藏页**：
   - GitHub 项目 → `wiki/bookmarks/github-projects.md`
   - 普通网站 → `wiki/bookmarks/websites.md`
4. **格式**：
   ```markdown
   - [项目名称/网站标题](URL) — 一句话描述
     - 标签: `#工具` `#AI`
     - 添加日期: YYYY-MM-DD
     - 备注: （用户提供的额外描述）
   ```
5. 如 GitHub 项目重要，可在 `wiki/entities/` 创建项目实体页
6. 更新 `wiki/index.md`
7. 在 `wiki/log.md` 记录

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
- 各目录页面数（entities / concepts / sources / syntheses / notes / bookmarks）
- 总页面数
- 最近 5 条 log 记录
- raw/ 中未 ingest 的素材（存在于 raw/ 但没有对应 source 页的文件）
- 最近 5 条笔记（按时间倒序）
- 最近 5 条收藏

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

## 随手记
- [[笔记标题]] — 一句话摘要（类别，日期）

## 收藏
- [[websites|网站收藏]] — 共 N 个网站
- [[github-projects|GitHub项目]] — 共 N 个项目
```

## log.md 格式

按时间倒序，每条记录：

```markdown
## [YYYY-MM-DD] 操作类型 | 标题

描述。涉及页面：[[页面1]]、[[页面2]]、...
```

操作类型：`init`、`ingest`、`query`、`lint`、`update`、`note`、`bookmark`。
