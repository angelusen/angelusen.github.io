# 安家豪 · 剪辑作品集

纯静态单页作品集：一个 index.html + 一个 assets 文件夹，零构建、零依赖。

## 上传到 GitHub Pages（3 步）

1. 新建仓库：<https://github.com/new>。仓库名可以叫 `portfolio`，或者叫 `<你的用户名>.github.io`。
2. 把本文件夹里的所有文件（`index.html`、`assets`、`.nojekyll`、`README.md`）上传到仓库根目录：
   - 打开仓库 → `Add file` → `Upload files` → 把文件拖进去 → Commit changes；
   - 或者在本地：`git init` → `git add .` → `git commit -m "portfolio"` → 推到 main 分支。
3. 仓库 `Settings` → `Pages` → `Build and deployment` → `Source: Deploy from a branch` → `Branch: main` + `/ (root)` → Save。

等 1–2 分钟，打开：

- 仓库叫 `portfolio`：`https://<用户名>.github.io/portfolio/`
- 仓库叫 `<用户名>.github.io`：`https://<用户名>.github.io/`

## 修改方法

- 改文字：直接改 `index.html`（单个文件，CSS/JS 都在里面）。
- 换视频：替换 `assets/video/` 里的同名 mp4 即可。
- 换封面：替换 `assets/img/` 里同名 jpg 即可。
- 加作品：复制 `index.html` 里的一个 `<article class="work">…</article>` 块，改标题、data-video、图片和文字。

## 说明

- 页面素材路径全部是相对路径，直接从仓库根目录托管即可。
- 课程练习素材来自影视飓风《剪辑全能必修课》，仅作能力展示。
