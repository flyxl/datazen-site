# DataZen 官网

DataZen 官方网站（GitHub Pages）：<https://flyxl.github.io/datazen-site/>

本仓库是纯静态站根目录（英文页在根目录、中文页在 `zh/`，资源在 `assets/`），由 GitHub Actions 的 `pages.yml` 在 push 到 `main` 时整仓发布。

## 本地预览

```bash
python3 -m http.server 8765
# http://127.0.0.1:8765/          英文
# http://127.0.0.1:8765/zh/       中文
```

## 博客页生成

`blog-*.html` 与 `blog.html` 由脚本从主仓库 `datazen` 的 `docs/blogs/seo/*.md` 生成。默认读取同级目录 `../datazen/docs/blogs/seo/`，仓库不在同级时用环境变量指定：

```bash
pnpm install
DATAZEN_BLOG_DIR=/path/to/datazen/docs/blogs/seo pnpm build:blog
```

## 演示视频生成

`assets/screenshots-video/`（gitignore，不提交）是 1920×1080 截图集，由主仓库的归一化脚本生成后放入本仓库，再由本仓库脚本合成视频：

```bash
# 在 datazen 仓库中，依 --out 把 16:9 截图集写到本仓库
node scripts/normalize-screenshots.mjs --target 1920x1080 --out ../datazen-site/assets/screenshots-video
# 回到本仓库（需要 ffmpeg/ffprobe）
pnpm build:video
```

## 校验

```bash
pnpm check:seo   # canonical/hreflang/OG/sitemap/robots 结构检查，CI 同步执行
```
