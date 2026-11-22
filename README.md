# y3u1 的博客

使用 Hugo Extended 0.169.0 和 Blowfish v3.10.0。Blowfish 通过 Git 子模块管理。

## 本地预览

```powershell
git submodule update --init --recursive
hugo server -D
```

打开 <http://localhost:1313/>。`-D` 会显示草稿。修改站点标题和描述时，编辑 `config/_default/languages.zh-cn.toml`。

## 撰写和发布文章

```powershell
hugo new content posts/my-post.md
```

新文章在 `content/posts/`。编辑完成后将 `draft` 设为 `false`，提交并推送到 `main`。GitHub Actions 会构建并发布站点。

首次部署时，在仓库的 **Settings → Pages → Source** 选择 **GitHub Actions**。如果首次推送早于这项设置，可以在 Actions 中重新运行 **Deploy Hugo to GitHub Pages**。
