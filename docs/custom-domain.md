# 把 labdrop.top 接到本站（Cloudflare DNS + GitHub Pages）

本站默认地址是 <https://hcllvhm.github.io/>，正式地址 <https://www.labdrop.top/>（2026-12-14 已上线，Let's Encrypt 证书生效）。本文记录用自有域名 **labdrop.top** 指向它的完整流程、验证方法和排错表。
每一步都写了「在哪操作 / 填什么 / 怎么确认成功」，照着做即可。

---

## 0. 先选一个域名形态

| 形态 | 举例 | DNS 记录 | 说明 |
| --- | --- | --- | --- |
| 子域名（推荐） | `www.labdrop.top` 或 `me.labdrop.top` | 一条 **CNAME** → `hcllvhm.github.io` | 最简单，不会和现有 Cloudflare Tunnel 冲突 |
| 裸域 / apex | `labdrop.top` | 四条 **A** + 四条 **AAAA** | 只能用 A/AAAA，不能用 CNAME（部分 DNS 商支持 ALIAS/ANAME） |

**当前实际情况：** `labdrop.top` 的 apex 已被 Cloudflare 代理接管（解析到 104.21.14.230 / 172.67.160.190，直接访问返回 403），
且 `lablink / labcenter / remote / bridgelinge` 四个子域已用于 Cloudflare Tunnel。
所以 **最省事、最不容易搞坏现有服务的选择是新增一个子域**，例如 `www.labdrop.top` 或 `me.labdrop.top`，不要去动 apex。

下文以 **`www.labdrop.top`** 为例；如果你要用 `me.labdrop.top`，把名字整体替换即可。

---

## 1. Cloudflare 里加一条 DNS 记录

1. 打开 <https://dash.cloudflare.com/> → 选 **labdrop.top** → 左侧 **DNS → Records**。
2. 点 **Add record**，填写：

   | 字段 | 值 |
   | --- | --- |
   | Type | `CNAME` |
   | Name | `www`（只要前缀，Cloudflare 会自动补 `.labdrop.top`） |
   | Target | `hcllvhm.github.io` |
   | Proxy status | **DNS only（灰云，必须）** |
   | TTL | Auto |

3. **保存前确认代理开关是灰色的「DNS only」。** 橙色云（Proxied）会让 GitHub 无法验证域名、也签不下证书，
   表现为 Pages 设置页一直提示 `Domain's DNS record could not be retrieved` 或证书一直 `Pending`。

> 为什么必须灰云：GitHub Pages 需要在 80/443 上直接访问你的域名来完成域名验证与 Let's Encrypt 签发。
> Cloudflare 代理会把它挡在自己的边缘节点后面，验证就过不去。等证书签发、站点跑通之后**再考虑**开橙云
> （开橙云要额外把 SSL/TLS 模式设为 Full，并注意 GitHub 的 301 跳转可能被改变），首次配置不建议开。

验证（本机终端，任意目录）：

```bash
nslookup www.labdrop.top 1.1.1.1
```

期望看到 `hcllvhm.github.io` 及其后面的 `185.199.108.153` 等地址，**而不是** `104.21.x.x` / `172.67.x.x`（那是 Cloudflare 代理 IP）。
如果还是 Cloudflare 的 IP，说明记录仍是橙云，回去改成 DNS only。

---

## 2. 在 GitHub 仓库里填自定义域名

1. 打开 <https://github.com/HCLLVHM/HCLLVHM.github.io/settings/pages>。
2. **Custom domain** 输入 `www.labdrop.top` → **Save**。
3. 等 1–10 分钟，刷新页面：
   - 出现绿色 `DNS check successful` 表示域名验证通过；
   - 出现 `Certificate is being provisioned` 属正常，通常几分钟到 24 小时内自动签好。
4. 证书就绪后，把 **Enforce HTTPS** 勾上（此时复选框才可点）。

保存后 GitHub 会在仓库根目录自动生成一个 **`CNAME` 文件**，内容就是 `www.labdrop.top`。
**这个文件不能删、不能改**，删了自定义域名就会掉。本站仓库里目前没有它，是正常的——它在你保存域名后自动出现。

验证：

```bash
curl -I https://www.labdrop.top/
```

期望：`HTTP/2 200`（或 301 跳到 https 后 200），且 `server: GitHub.com`。

---

## 3. 改完之后必须同步的几处（很容易忘）

站点上线后，页面里还写着老地址的地方要一起改，否则搜索引擎和分享卡片仍指向 `hcllvhm.github.io`：

| 位置 | 改成 |
| --- | --- |
| `index.html` 的 `<link rel="canonical">` | `https://www.labdrop.top/` |
| `index.html` 的 `og:url` | `https://www.labdrop.top/` |
| `index.html` 的 `og:image` / `twitter:image` | `https://www.labdrop.top/assets/og.png` |
| `index.html` 的 JSON-LD `Person.url` / `image` | 同上域名 |
| `robots.txt` 的 `Sitemap:` | `https://www.labdrop.top/sitemap.xml` |
| `sitemap.xml` 的 `<loc>` | `https://www.labdrop.top/` |
| 个人主页 README（HCLLVHM/HCLLVHM）里的 Website 徽章 | 指向新域名 |

改完提交推送即可，Pages 会自动重建。**注意浏览器缓存**：`style.css` / `script.js` 在 `index.html` 里带了 `?v=...` 版本号，
改样式时要把版本号一起改，否则访客看到的还是旧样式。

---

## 4. 排错表

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| Pages 提示 `Domain's DNS record could not be retrieved` | 记录仍是橙云，或 CNAME 写错 | 改 DNS only；确认 Target 是 `hcllvhm.github.io`（不带 `https://`、不带路径） |
| 证书一直 `Pending` 超过 24 小时 | 之前解析错过、GitHub 缓存了失败状态 | 把 Custom domain 清空保存 → 等 10 分钟 → 重新填一次；仍不行就删掉 DNS 记录重加 |
| 访问出现 `ERR_TOO_MANY_REDIRECTS` | Cloudflare SSL/TLS 模式是 Flexible，而 GitHub 已强制 HTTPS | SSL/TLS 改成 **Full**（不要 Flexible） |
| 访问显示 Cloudflare 的 403 / 1020 | 该主机名仍走 Cloudflare 代理或被 WAF 拦 | 确认灰云；或临时关掉该主机的 Cloudflare 安全规则 |
| 打开是别的站点 | 该子域已被 Cloudflare Tunnel 占用（lablink/labcenter/remote/bridgelinge 就是） | 换一个没被占用的子域，如 `www` 或 `me` |
| `nslookup` 正常但浏览器打不开 | 本机 DNS 缓存 | `ipconfig /flushdns`，或用手机 4G 验证 |
| 自定义域名生效后老地址仍可访问 | GitHub Pages 默认两个地址都能开 | 正常行为；canonical 已指向新域名，搜索引擎会以新域名为准 |

---

## 5. 如果一定要用裸域 labdrop.top

裸域不能 CNAME（严格来说不符合 RFC），只能指 A/AAAA 记录：

```
A     @   185.199.108.153
A     @   185.199.109.153
A     @   185.199.110.153
A     @   185.199.111.153
AAAA  @   2606:50c0:8000::153
AAAA  @   2606:50c0:8001::153
AAAA  @   2606:50c0:8002::153
AAAA  @   2606:50c0:8003::153
```

**但这套做法与你现在的情况冲突**：apex 已指向 Cloudflare（104.21.x / 172.67.x），
很可能挂着 Tunnel 或页面规则；把这 8 条记录覆盖上去，现有挂在 apex 上的服务会一起断。
除非你确认 apex 上没有别的东西，否则建议还是用子域。

---

## 6. 一句话清单

1. Cloudflare DNS：`CNAME www → hcllvhm.github.io`，**灰云**。
2. `nslookup` 确认解析到 185.199.x.x。
3. GitHub Pages：Custom domain 填 `www.labdrop.top` → Save。
4. 等证书 → 勾 **Enforce HTTPS**。
5. 改 canonical / og:url / og:image / sitemap / robots / README 徽章。
6. `curl -I https://www.labdrop.top/` 看到 `HTTP/2 200` 就完成了。

---

## 7. 本次实测记录（2026-12-14）

DNS 解析生效后、GitHub Pages 里还没填 Custom domain 时：

- `http://www.labdrop.top/` → **404**
- `https://www.labdrop.top/` → `SSL: CERTIFICATE_VERIFY_FAILED / Hostname mismatch`

随后**只往仓库根推了一个 `CNAME` 文件**（内容就一行 `www.labdrop.top`），没有登录网页设置：

```bash
printf 'www.labdrop.top\n' > CNAME
git add CNAME && git commit -m 'chore: claim custom domain' && git push origin main
```

约 30 秒后 `http://www.labdrop.top/` 返回 200；再约 20 秒 `https://www.labdrop.top/` 的证书也签发完成（Let's Encrypt，SAN 仅 `www.labdrop.top`），带证书校验访问 200。

结论：**分支发布模式下，`CNAME` 文件本身就能完成域名绑定**，Settings 里的 Custom domain 输入框只是同一件事的图形入口。想改回默认域名，删掉这个文件再推一次即可。

域名绑定后已把 `index.html` 的 canonical / og:url / og:image / twitter:image / JSON-LD、`robots.txt`、`sitemap.xml`、个人主页 README 徽章全部切到 `https://www.labdrop.top/`，默认域名 `hcllvhm.github.io` 仍可访问。
