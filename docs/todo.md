# 待办 · 憩目官网

> 站点（`qimuapp.pages.dev`）自己的待办。**应用侧的待办在 qimu 仓库的 `docs/todo.md`，别混。**
>
> 规矩沿用 qimu：这里只写**拍过板的**和**已知的坑**，不写"可能可以做"的点子；
> 一条做掉就从这儿删，别留"已完成"的尸体。

---

## 🔴 这个站点有一类查不出来的坑：缺文件不报 404

Cloudflare Pages 对**不存在的路径回落到 `index.html` 并返回 200**。已经栽过两次：

- `/privacy` 点进去"有页面"，其实是首页 —— 那两页根本没进过仓库（2026-07-29 才补上）；
- `/favicon.ico` 返回 `200 text/html` —— 浏览器要图标、拿回一坨 HTML，标签页空白。

**验收规矩：查线上资源一律看 `content-type` 和内容，不能只看状态码。**

```bash
curl -sI https://qimuapp.pages.dev/<path> | grep -i content-type
```

凡是新增"应用或商店后台会去点"的地址（法律页、下载页、支持页），部署后都按这条验一遍。

## 📌 Mac 版上架当天要一起改的（现在别改，改了就是撒谎）

macOS 版正在准备提交 App Store。**上架生效后**才改这些，早改就是承诺一个还买不到的东西：

- 首页 Hero 那行「Mac 版开发中」→ 换成 App Store 下载徽章 + 链接
- `src/layouts/Layout.astro` 的 JSON-LD：`operatingSystem` 现在是 `"Windows 10, Windows 11"`，加 macOS
- 同文件默认 `title` / `description` 里的「（Windows）」措辞
- `README.md` 的「安装（Windows 10 / 11）」一节、以及「Mac / Android 版开发中」
- `src/pages/llms.txt.ts` 同步

## 📌 法律页的源文件现在有两份

`public/privacy.html` / `public/terms.html` 与 qimu 仓库的 `site/privacy.html` / `site/terms.html`
**内容一模一样**，改一处必须两处一起改。qimu 那边的 `site/README.md` 还有一张
「政策上的每句话对着哪段代码」的依据表 —— 那张表是真正值钱的东西，改政策前先看它还成不成立。

**建议**（未拍板）：把源文件彻底迁到本仓库，qimu 那边只留依据表并注明源文件已搬走 ——
一份内容两个仓库同时维护，早晚漂。

## 📌 首页素材还全是 Windows 截图

`public/assets/*.png`（general / schedule / rest / smart / stats，浅色深色各一版）都是 Windows 界面。
Mac 上架后首页仍然只展示 Windows 的样子，会显得"Mac 版是凑数的"。
🔴 要补就**用真机截图**，别拿 Windows 图改改凑 —— 标题栏、菜单栏、控件全不一样，一眼假。
（Mac 商店截图那套在 qimu 仓库里做，出来之后可以顺手挑几张放首页。）

---

## 已完成（确认线上无误后可删）

- ✅ **2026-07-29 `/privacy` 与 `/terms` 真正上线**（#6）+ 页脚加「法律」一栏。
  此前站点根本没有这两页，而应用付费页底部链的就是它们，Play / Microsoft Store 填的
  隐私政策地址也是它们，**App Store 对订阅类应用硬性要求这两个链接可用**。
- ✅ **2026-07-29 法律页用上真 logo、品牌可点回官网**（#7）。原先是个 CSS 画的圆角方块占位。
- ✅ **2026-07-29 favicon 三件套 + 图标配色统一 + 邮箱统一**（#9）：
  `/favicon.ico`（16/32/48）、`/apple-touch-icon.png`（180）、`/assets/icon.svg` 三条一起声明；
  三份图都由**应用的图标渲染器**出（qimu `--dump-icon-pngs`），与 Windows `.ico` / MSIX 磁贴 /
  macOS `.icns` 同源；配色统一到应用那版（`#3E8E7E` / `#C98E4C`）；
  联系邮箱统一为 `qimuapp@gmail.com`。
  ⚠️ **商店后台手填的支持邮箱不在本仓库**，要人工去 Partner Center / Play Console /
  App Store Connect 同步 —— 那三处还是旧的 `qimuapp@outlook.com`。
