# HCLLVHM.github.io

个人主页源码（纯静态，无构建步骤）。

- `index.html` — 页面结构与文案
- `style.css` — 全部样式（深色主题，CSS 变量在 :root）
- `script.js` — 只做两件事：footer 年份、导航高亮
- `assets/` — 头像与横幅
- `.nojekyll` — 关掉 Jekyll，静态文件原样发布

本地预览：在该目录执行 `py -3 -m http.server 8766`，浏览器打开 http://127.0.0.1:8766/

部署：推到 `HCLLVHM/HCLLVHM.github.io` 的 `main` 分支，GitHub Pages 自动发布到 https://hcllvhm.github.io/
