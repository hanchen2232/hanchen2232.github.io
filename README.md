# mybolg

使用 Hugo 构建的博客，发布在 [GitHub Pages](https://hanchen2232.github.io/)。文章保存在 `content/posts/`。

## 本地开发

安装 [Hugo](https://gohugo.io/installation/) 后，在项目根目录运行 `hugo server`。运行 `hugo build --gc --minify` 会把站点生成到 `public/`。

## 部署与备份

仓库的 **Settings → Pages → Source** 选择 **GitHub Actions**。推送到 `main` 后，`.github/workflows/pages.yml` 会构建并发布站点。

迁移前的 Hexo 源码保存在 [`codex/hexo-backup-2026-12-07`](https://github.com/hanchen2232/hanchen2232.github.io/tree/codex/hexo-backup-2026-12-07) 分支。
