# 待办 · 憩目官网

> 站点（`qimuapp.pages.dev`）自己的待办。**应用侧的待办在 qimu 仓库的 `docs/todo.md`，别混。**
>
> 规矩沿用 qimu：这里只写**拍过板的**和**已知的坑**，不写"可能可以做"的点子；
> 一条做掉就从这儿删，别留"已完成"的尸体。

---

## 🔴 favicon 只有 SVG 一种，`/favicon.ico` 是坏的

`curl -I https://qimuapp.pages.dev/favicon.ico` 返回 **200 + `text/html`** ——
站点没有这个文件，而 **Cloudflare Pages 对不存在的路径回落到 `index.html` 并返回 200**
（不是 404）。于是任何默认去要 `/favicon.ico` 的地方（Safari 标签与书签、社交卡片抓取、
搜索引擎、部分 RSS/聚合器）拿回来的是一坨 HTML，只能显示空白图标。

现状：`Layout.astro` 与两个法律页都只声明了 `<link rel="icon" href="/assets/icon.svg">`。

要补：
- `public/favicon.ico`（16/32/48 三档，ICO 容器里塞 PNG）
- `public/apple-touch-icon.png`（180×180，iOS 加到主屏 / Safari 书签用）
- 三处 `<head>` 一起声明（`Layout.astro`、`public/privacy.html`、`public/terms.html`）

🔴 **图源必须是应用自己的图标渲染器**（qimu 仓库 `--dump-icon-pngs`），不许手画、不许描图——
和 Windows `.ico`／MSIX 磁贴／macOS `.icns` 同一个来源。手画的那一刻，这里就和应用漂了。

## 🟡 站点 logo 与应用 logo 是两套配色，待统一

| 用处 | 环 / 点 |
|---|---|
| 站点 `public/assets/icon.svg`、页头、法律页品牌处 | `#2F7D6E` / `#CE9C5F` |
| 应用内 logo、任务栏/托盘/`.icns` | `#3E8E7E` / `#C98E4C` |

几何完全一致（300° 开口环 + 眼形弧 + 缺口琥珀点），只有颜色不同。
**要么统一到应用那版（"真正的 icon"），要么明确记下"站点故意用更深的绿"** —— 现在是没人拍板的状态。
favicon 那条一旦按应用渲染器出图，站点上就会同时出现两种绿，所以这条得先定。

## 🟡 联系邮箱三处不一致

| 位置 | 地址 |
|---|---|
| `src/site.ts` `feedbackEmail` | `qimuapp@outlook.com` |
| 应用 `Program.FeedbackEmail` | `qimuapp@outlook.com` |
| **法律页 privacy/terms 正文** | `qimuapp@gmail.com` |

隐私政策上的地址是用户和审核真会写信的那个。**两个地址都在收信吗？** 不在就得统一。

## 📌 Mac 版上架当天要一起改的（现在别改，改了就是撒谎）

macOS 版正在准备提交 App Store。**上架生效后**才改这些，早改就是承诺一个还买不到的东西：

- 首页 Hero 那行「Mac 版开发中」→ 换成 App Store 下载徽章 + 链接
- `src/layouts/Layout.astro` 的 JSON-LD：`operatingSystem` 现在是 `"Windows 10, Windows 11"`，加 macOS
- `<title>` / `description` 里的「（Windows）」措辞
- `README.md` 的「安装（Windows 10 / 11）」一节、以及「Mac / Android 版开发中」
- `src/pages/llms.txt.ts` 同步

## 📌 法律页的源文件现在有两份

`public/privacy.html` / `public/terms.html` 与 qimu 仓库的 `site/privacy.html` / `site/terms.html`
**内容一模一样**，改一处必须两处一起改（qimu 那边的 `site/README.md` 记着这两页的"每句话对着哪段代码"的依据表，
那份依据表是真正值钱的东西）。

**建议**（未拍板）：把源文件彻底迁到本仓库，qimu 那边只留依据表并注明源文件已搬走 ——
一份内容两个仓库同时维护，早晚漂。

---

## 已完成（保留一小段时间，确认线上无误后删）

- ✅ **2026-07-29 `/privacy` 与 `/terms` 真正上线**（#6）。此前**站点根本没有这两页**，
  而 Pages 把不存在的路径**回落到首页并返回 200**——四个地址（含 `.html` 后缀）点进去全是首页，
  不是 404，所以链接检查器和监控都发现不了。而应用付费页底部链的就是它们，
  Play Console / Microsoft Store 填的隐私政策地址也是它们，
  **App Store 对订阅类应用硬性要求这两个链接可用**。顺带在页脚加了「法律」一栏。
- ✅ **2026-07-29 法律页用上真 logo + favicon 声明 + 品牌可点回官网**（#7）。
  原先品牌处是个 CSS 画的圆角方块占位（`<span class="dot">`）。
