# 博客编写、同步与可视化页面发布指南

本文档沉淀个人知识库（`knowledge-bank`）到静态博客（`blog`，基于 Astro 5 + Fuwari）与多平台分发的完整写作规范及标准运维流水线。

---

## 1. 整体架构与单一事实源原则

本博客采用**上游单向驱动**的数据管线，文章唯一权威源位于个人知识库 `knowledge-bank/raw/out-blogs/`：

```text
knowledge-bank/raw/out-blogs/*.md (+ assets/)
        │
        │  pnpm sync:kb (scripts/sync_kb.py)
        ▼
blog/src/content/posts/*.md (+ public/posts/assets/)
        │
        ├──▶ git push origin main ──▶ GitHub Actions ──▶ https://hugoyg-dev.github.io/
        └──▶ pnpm sync:cnblogs    ──▶ 博客园 (MetaWeblog XML-RPC)
```

### 核心约束

1. **禁止只改下游**：严禁仅在 `blog/src/content/posts/` 手动修改正文内容。`sync_kb.py` 基于源文件 SHA-256 做增量覆盖，下次修改源文章并执行 `pnpm sync:kb` 时会直接覆盖下游文件。
2. **禁止在 `raw/out-blogs/` 存放非文章文档**：`sync_kb.py` 会扫描该目录下所有 `*.md` 和 `*.mdx` 文件并同步为博客文章。草稿请通过 Frontmatter 的 `draft: true` 控制隐藏，说明类文档统一存放在 `blog/docs/`。

---

## 2. 文章创建与 Frontmatter 规范

### 2.1 文件命名

`sync_kb.py` 在同步时会**强制使用源文件文件名（不含扩展名）作为最终 Frontmatter 的 `title`**，确保：

> **知识库文件名 == 博客文章文件名 == 页面展示标题**

因此请在创建 `knowledge-bank/raw/out-blogs/<文章标题>.md` 时直接确定规范的中文/英文标题，尽量避免频繁改名导致线上 URL Slug 与历史评论（giscus 按 `pathname` 映射）断链。

### 2.2 Frontmatter 模板与字段说明

在 `knowledge-bank/raw/out-blogs/` 中编写新文章时，建议使用如下 Frontmatter：

```yaml
---
title: 文章标题（与文件名保持一致）
author:
- '[[Hugo Yang]]'
published: 2026-12-01
updated: 2026-12-01
created: 2026-12-01
draft: false
description: 一句话概括文章核心内容与技术看点（用于卡片简介与页面 Meta 描述）
tags:
- 决策模型
category: 技术深度
---
```

字段约束（对应 `src/content/config.ts` 的 Zod Schema 与 `scripts/sync_kb.py`）：

| 字段 | 必填 | 说明 |
| :--- | :--- | :--- |
| `title` | 是 | 同步时会被强制覆盖为源文件 `stem` |
| `published` / `created` | 是 | 格式 `YYYY-MM-DD`；未提供时自动回退为文件修改时间 |
| `updated` | 否 | 修改文章正文或补充交互图解后建议更新为当天日期 `YYYY-MM-DD` |
| `description` | 推荐 | 文章列表页卡片摘要与 SEO 描述 |
| `tags` | 推荐 | **严禁与 `knowledge-bank/tags.json` 中的任何标签重合**（见 §2.3） |
| `category` | 否 | 分类名称（如 `技术深度`） |
| `draft` | 否 | 默认 `false`；设为 `true` 时 Astro 生产构建与 `sync_cnblogs.py` 均会跳过 |
| `image` / `lang` | 否 | 可选文章封面图或语言标识 |

### 2.3 标签白名单纪律（重要）

根据 `blog/AGENTS.md` 规定，博客站点标签与个人知识库标签严格隔离：

- `sync_kb.py` 会读取 `/Users/ZHao/WorkSpace/knowledge-bank/tags.json`，**自动过滤所有与知识库重合的标签**（例如 `LLM/inference`、`AI-Agent/tool-calling`、`MachineLearning`、`CaseStudy` 等）。
- **当前博客标签白名单**：`["决策模型", "知识库治理"]`。
- 若源文件同时写了知识库标签和博客白名单标签（如示例中的 `决策模型`），同步后仅保留白名单标签；若源文未写白名单标签，则保留博客侧既有合规标签或置为 `tags: []`。
- 如需启用新博客标签，需先在 `blog/AGENTS.md` 中更新白名单。

---

## 3. 正文编写规范

### 3.1 写作与排版规则

1. **标题去重**：源文正文开头可以保留 `# 文章标题` 以便在 Obsidian 中阅读；`sync_kb.py` 会自动移除首个与 `title` 一致或相互包含的一级标题（H1），避免网页端出现双标题。
2. **首段摘要（Excerpt）**：站内插件 `src/plugins/remark-excerpt.js` 会提取正文**第一个普通段落（`paragraph`）**作为首页文章预览摘要。请把开篇导语写成凝练的普通段落，不要把图片、引用块或纯链接放在首段之前冒充正文开头。
3. **参考实体超链接**：参考来源中出现的项目、论文、模型、工具或作者/团队，在正文**第一次出现时**附上超链接（参见 `blog/AGENTS.md`）。
4. **专业术语**：常见 AI 领域英文专有名词（如 `LoRA`、`Softmax`、`KV Cache`、`WebGPU` 等）直接使用英文原文即可，无需强行翻译。
5. **数学公式与代码**：支持 KaTeX 行内（`$...$`）与块级（`$$...$$`）公式，以及 Expressive Code 代码块；`sync_kb.py` 与 `sync_cnblogs.py` 均会跳过代码区域处理链接和图片。

### 3.2 图片与链接规范

- **本地配图**：
  - 将图片统一存入 `/Users/ZHao/WorkSpace/knowledge-bank/assets/`。
  - 在文章中使用相对路径 `![图注](../../assets/example.png)` 或 Obsidian 语法 `![[example.png|图注]]`。
  - `sync_kb.py` 会自动把图片复制到 `blog/public/posts/assets/` 并重写为 `/posts/assets/example.png`；运行 `pnpm sync:cnblogs` 时也会自动上传图床。
- **外部图床图片**：直接使用 `![图注](https://...)`；注意部分第三方平台图片存在防盗链风险，关键架构图优先存本地 `assets/`。
- **WikiLinks 处理**：正文中残留的 `[[页面|别名]]` 或 `[[页面]]` 会在同步时自动解链为纯文本，但对外部读者而言建议直接写成标准的 Markdown 文本或外链。
- **站内文章互链**：使用站内根相对路径 `[文章标题](/posts/<slug>/)`（`slug` 为 Astro 构建时按标题生成的路径，如不确定可在 `pnpm build` 后查看 `dist/posts/`）。`sync_cnblogs.py` 分发时会自动将 `/...` 前缀改写为 `https://hugoyg-dev.github.io/...`。
- **提示块兼容**：若使用引用块提示（如配套图解导读），建议使用通用 Markdown 语法 `> **提示标题**：正文...`，避免使用 `> [!TIP]` 在博客园渲染时退化为原始方括号文本。

---

## 4. 配套交互式可视化页面（Archify HTML）发布流程

对于通过 `.archify` 等工具生成的**单文件自包含离线 HTML**（样式、脚本和矢量图全部内联），采用**同仓库静态托管**方式随博客一起发布至 GitHub Pages，不额外拆分仓库或托管平台。

### 4.1 目录与路由约定

- **源工作目录**：`blog/.archify/` 仅作为本地生成工作区，已列入 `blog/.gitignore`，**不提交中间 JSON 与草稿文件**。
- **线上静态目录**：`blog/public/explainers/<slug>/index.html`
  - 对应线上 URL：`https://hugoyg-dev.github.io/explainers/<slug>/`
  - 采用目录 + `index.html` 形式，天然契合 `astro.config.mjs` 的 `trailingSlash: "always"`。
  - 由于文章正文容器声明了 `data-pagefind-body`，未声明该属性的独立 HTML 页面会自动被 Pagefind 搜索索引忽略，不会污染站内搜索结果。
- **Swup 路由豁免**：`astro.config.mjs` 的 `swup` 配置已设置 `ignore: ["/explainers/"]`，所有 `/explainers/` 下的链接都会由浏览器原生完整加载，不会被无刷新路由拦截。

### 4.2 新增可视化页面 SOP（3 步完成）

1. **放置定稿 HTML**：将最终交付的 `.html` 复制到 `blog/public/explainers/<slug>/index.html`。
2. **文章正文贴入链接**：在 `knowledge-bank/raw/out-blogs/` 对应文章的导读末尾（第一个 `---` 分隔线前）添加引用块：

   ```markdown
   > **配套交互式图解**：本文涉及的……已整理为独立可视化页面，可点击打开 [《可视化页面标题》](/explainers/<slug>/)。
   ```

   同时更新 Frontmatter 的 `updated: YYYY-MM-DD`。
3. **同步并发布**：按第 5 节执行同步、构建检查与双仓推送。

---

## 5. 同步、构建与发布 Checklist

每次撰写或更新文章后，按以下顺序执行：

```bash
# 1. （可选）knowledge-bank 健康检查
cd /Users/ZHao/WorkSpace/knowledge-bank
uv run scripts/vault_lint.py lint

# 2. 从 knowledge-bank 增量同步到 blog（可先加 --dry-run 预览）
cd /Users/ZHao/WorkSpace/blog
pnpm sync:kb

# 3. 类型检查与静态构建（含 Pagefind 索引生成）
pnpm check
pnpm build

# 4. （可选）本地预览构建产物，验证文章排版、搜索与 /explainers/ 跳转
pnpm preview

# 5. （可选）预演或同步至博客园
uv run scripts/sync_cnblogs.py --dry-run
# pnpm sync:cnblogs
```

### 提交与线上验收

1. **分别提交并推送双仓库**：
   - `knowledge-bank`：提交 `raw/out-blogs/`（及新增 `assets/`）变更并 `git push origin main`。
   - `blog`：提交 `src/content/posts/`、`.sync_state.json`、`public/posts/assets/`、`public/explainers/` 等变更并 `git push origin main`。
2. **等待 GitHub Actions 完成**：推送 `blog` 的 `main` 分支后会自动触发 `.github/workflows/deploy.yml`（可通过 `gh run list --limit 3` 查看状态）。
3. **线上验收**：访问 `https://hugoyg-dev.github.io/` 确认新文章展示、图片加载、站内搜索及交互式图解页（`https://hugoyg-dev.github.io/explainers/<slug>/`）均可正常访问（HTTP 200）。
