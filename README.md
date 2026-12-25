# agent-anual-reprot

把和 AI agent 一起过的一年，做成「年度报告」分享页。一个版本一个目录，页面都是零外链、无 CDN 的单页。

## 版本

| 版本 | 页面 | 单文件 | 说明 |
|---|---|---|---|
| 网易云音乐 · A 版 | [`netease-a/index.html`](netease-a/index.html) | [`netease-a/single.html`](netease-a/single.html) | 2026 年度听歌报告 · 13 屏 · 手机优先 |
| 网易云音乐 · B 版 | [`netease-b/index.html`](netease-b/index.html) | [`netease-b/single.html`](netease-b/single.html) | 2026 空空的间奏 · Yichen × Codex · 12 屏 · 海报导出与提示词复制 |

## 目录约定

```
.
├── index.html              # 合集入口（卡片列表）
├── netease-b/              # 网易云音乐 · B 版，两份 HTML 均可独立离线打开
│   ├── index.html
│   └── single.html
└── netease-a/              # 网易云音乐 · A 版
    ├── index.html          # 正式页（引用 assets/）
    ├── single.html         # 单文件版（头像已内嵌，直接发人也能打开）
    ├── preview.jpg         # 13 屏总览
    └── assets/
        ├── avatar.jpg
        └── og.jpg
```

手机分享请发送对应版本的 `single.html`，头像、插画和纸纹均已内嵌。预览器禁用脚本时，上下滑动可按页吸附，也可以点击页底链接。末页点「复制提示词」展开独立文本框，长按框内文字，选「全选」后复制。允许 JavaScript 的浏览器可直接点击复制。

A 版在第 12 屏点「查看与保存海报」，B 版在第 11 屏查看海报。两版均内嵌 1080 × 1350 PNG。点击「保存海报 PNG」下载，预览器限制下载时可尝试长按图片，或在浏览器中打开文件。不要把本机 file:// 路径发给别人。

新增版本：在根目录建 `<slug>/`（例如 `netease-c/`、`spotify/`），放好 `index.html`、`single.html`、`assets/`，再到根 `index.html` 的卡片列表加一条。

## B 版使用说明

下载 `netease-b/single.html` 后双击，用支持 JavaScript 的桌面浏览器打开。第 11 屏可下载海报，第 12 屏可复制提示词。分享文件不含编辑入口，不读取浏览器草稿。

B 版的 12 屏内容直接写在 HTML 中。无脚本时使用原生滚动吸附和页内链接，末页的提示词可展开。

## A 版本地编辑（仅本地可见）

用 `file://` 或 `localhost` 打开 `index.html` 时，页面左下角会出现「编辑文案」：点文字直接改，数字块也能改，能保存回文件；部署上线后这个入口不会出现。

各版本均为非官方同人制作，与所借用的品牌无关。
