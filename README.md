# HCLLVHM.github.io

HCLStudio 项目与技术文档站点源码（纯静态，无构建步骤）。

| 文件 | 作用 |
| --- | --- |
| `index.html` | 中文首页结构与文案、SEO 元信息（canonical / hreflang / Open Graph / Twitter Card / JSON-LD） |
| `lanshare.html` | LanShare 项目详情页（能力、快速开始、下载与仓库链接） |
| `lanshare-guide.html` | LanShare 使用说明页（安装、共享目录、成员、WebDAV、分享、HTTPS、配置与排错） |
| `image-batch-processor.html` | 图片批处理器项目详情页（能力、快速开始、文档链接） |
| `en/` | 英文版站点：`index.html`、`lanshare.html`、`lanshare-guide.html`、`image-batch-processor.html` |
| `style.css` | 全部样式（深色主题，CSS 变量在 `:root`） |
| `script.js` | 滚动进度条、导航高亮、回到顶部、footer 年份 |
| `404.html` | 自定义 404 页（GitHub Pages 自动使用根目录的 404.html） |
| `robots.txt` | 允许抓取并声明 sitemap 地址 |
| `sitemap.xml` | 站点地图（中英文首页、详情页与使用说明页） |
| `assets/` | 横幅、项目截图、社交分享图 `og.png` |
| `docs/custom-domain.md` | 用自有域名（labdrop.top）指向本站的完整步骤与排错表 |
| `.nojekyll` | 关掉 Jekyll，静态文件原样发布 |

## 本地预览

在该目录执行：

```bash
py -3 -m http.server 8766
```

浏览器打开 <http://127.0.0.1:8766/>，英文版打开 <http://127.0.0.1:8766/en/>。

## 部署

推到 `HCLLVHM/HCLLVHM.github.io` 的 `main` 分支，GitHub Pages 自动发布。正式域名 <https://www.labdrop.top/>（由仓库根 `CNAME` 文件声明），默认域名 <https://hcllvhm.github.io/> 仍可访问。

> 改了 `style.css` / `script.js` 记得同步改页面里的 `?v=...` 版本号，否则访客会命中旧缓存。
