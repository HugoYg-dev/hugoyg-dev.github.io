# 博客同步、构建与运维部署指南

本仓库（`blog`）作为**纯构建与发布层**，负责从个人知识库（`knowledge-bank`）单向拉取文章与静态资产、生成 Astro 静态站点，并发布到 GitHub Pages 与博客园。

> **职责边界**：所有文章撰写、审校、配图及 Archify 可视化 HTML 生成均在上游知识库完成，规范详见 `knowledge-bank/docs/blog-authoring-guide.md`。

---

## 1. 知识库单向同步机制（`sync_kb.py`）

执行 `pnpm sync:kb`（[`scripts/sync_kb.py`](../scripts/sync_kb.py)）会自动完成三类资产的增量同步，并把状态记录到 `.sync_state.json`：

| 上游来源（`knowledge-bank`） | 同步产物（`blog`） | 处理规则 |
| :--- | :--- | :--- |
| `raw/out-blogs/*.md(x)` | `src/content/posts/<同名>.md` | 强制 `title == 文件名`、过滤知识库重合标签、剥离重复首行 H1、解链 WikiLinks |
| `assets/*`（文章引用的图片） | `public/posts/assets/<文件名>` | 安全校验路径后复制，并把正文路径重写为 `/posts/assets/<文件名>` |
| `assets/explainers/<slug>.html` | `public/explainers/<slug>/index.html` | 按 SHA-256 增量复制到 `public/explainers/`，契合 `trailingSlash: "always"` |

常用命令：

```bash
pnpm sync:kb --dry-run   # 演练预览（不修改目标文件）
pnpm sync:kb             # 增量同步文章、配图与可视化页面
pnpm sync:kb --force     # 忽略 Hash 强制全量重同步
pnpm sync:kb:watch       # 监听上游改动自动同步
```

---

## 2. 独立可视化页面（`/explainers/`）托管机制

1. **Swup 路由豁免**：[`astro.config.mjs`](../astro.config.mjs) 的 `swup` 配置中设置了 `ignore: ["/explainers/"]`，所有指向 `/explainers/...` 的链接会绕过无刷新局部替换，直接由浏览器完整打开独立 HTML。
2. **Pagefind 索引隔离**：博客文章正文容器标记了 `data-pagefind-body`（见 `src/components/misc/Markdown.astro`），未声明该属性的 `/explainers/*/index.html` 会自动被 Pagefind 跳过，不会污染站内搜索。
3. **跨站链接重写**：若在文章中使用根相对路径 `[...](/explainers/<slug>/)`，同步至博客园时 `scripts/sync_cnblogs.py` 的 `rewrite_internal_links` 会自动补全为 `https://hugoyg-dev.github.io/explainers/<slug>/`。

---

## 3. 标签防线与文章 Schema

- **Schema 校验**：`src/content/config.ts` 定义了 `title`、`published`、`updated`、`draft`、`description`、`image`、`tags`、`category`、`lang` 字段。
- **标签白名单**：见 [AGENTS.md](file:///Users/ZHao/WorkSpace/blog/AGENTS.md)（当前仅允许 `决策模型`、`知识库治理`）。`sync_kb.py` 会读取 `knowledge-bank/tags.json` 并自动过滤任何与知识库重合的标签。

---

## 4. 构建、分发与上线 Checklist

```bash
cd /Users/ZHao/WorkSpace/blog

# 1. 拉取知识库最新文章、配图与可视化页面
pnpm sync:kb

# 2. 类型诊断与全站构建（含 Pagefind 索引）
pnpm check
pnpm build

# 3. （可选）本地预览验证
pnpm preview

# 4. （可选）博客园增量同步
uv run scripts/sync_cnblogs.py --dry-run
# pnpm sync:cnblogs
```

确认无误后提交并推送 `main` 分支，GitHub Actions（[`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)）会自动编译并部署至 <https://hugoyg-dev.github.io/>。
