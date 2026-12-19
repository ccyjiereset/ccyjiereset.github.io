# 阅读与沉淀 · Personal Reading Archive

基于 GitHub Pages 托管的极简静态个人博客，用于收录、翻译与沉淀中外文精选文章。

## 结构说明

- `index.html`：博客首页（支持关键词搜索、标签筛选、深浅色切换）
- `styles.css`：全局排版与响应式样式
- `posts.json`：文章元数据索引（作者、来源、发布日期、原文链接、标签、摘要）
- `post-YYYY-MM-DD-<slug>.html`：单篇独立静态文章页（保留原文作者、来源链接与原始图表）

## 启用 GitHub Pages

在仓库 **Settings → Pages** 中，将 **Source** 设为 `Deploy from a branch`，分支选择 `main`，目录选择 `/ (root)`，保存即可发布。
