# 萍乡中学 宣传页

本项目为萍乡中学单页宣传网站，基于纯 HTML/CSS/JS 构建，支持响应式布局。

## 如何部署至 GitHub Pages

1. 在 GitHub 上新建一个仓库（例如 `pingxiang-zhongxue`）。
2. 将本目录下的所有文件（`index.html`, `assets/`, `.nojekyll`）推送到仓库的 `main` 分支。
3. 在仓库的 `Settings` -> `Pages` 中，将 Source 设置为 `Deploy from a branch`，Branch 选择 `main` 和 `/ (root)`。
4. 等待 1-2 分钟，即可通过 `https://<你的用户名>.github.io/<仓库名>/` 访问。

## 目录结构

- `index.html`：主页面
- `assets/`：包含图片（校徽、两校区、校园风光）等静态资源
- `.nojekyll`：告诉 GitHub Pages 不要用 Jekyll 处理，直接原样输出

## 技术栈

- HTML5
- CSS3 (Flexbox / Grid / 动画)
- Vanilla JavaScript (Intersection Observer)