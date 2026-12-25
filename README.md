# agent-anual-reprot

把和 AI agent 一起过的一年，做成「年度报告」分享页。一个版本一个目录，页面都是零外链、无 CDN 的单页。

## 版本

| 版本 | 页面 | 单文件 | 说明 |
|---|---|---|---|
| 网易云音乐 · A 版 | [`netease-a/index.html`](netease-a/index.html) | [`netease-a/single.html`](netease-a/single.html) | 2026 年度听歌报告 · 13 屏 · 手机优先 |

## 目录约定

```
.
├── index.html              # 合集入口（卡片列表）
└── netease-a/              # 网易云音乐 · A 版
    ├── index.html          # 正式页（引用 assets/）
    ├── single.html         # 单文件版（头像已内嵌，直接发人也能打开）
    ├── preview.jpg         # 13 屏总览
    └── assets/
        ├── avatar.jpg
        └── og.jpg
```

手机上看：`single.html` 可以直接在浏览器里打开（例如用 htmlpreview：`https://htmlpreview.github.io/?https://github.com/caoyichen319/agent-anual-reprot/blob/main/netease-a/single.html`）。注意 iPhone「文件」或微信的 HTML 预览会禁用脚本，动画和翻页不会生效（内容仍可读）。

新增版本：在根目录建 `<slug>/`（例如 `netease-b/`、`spotify/`），放好 `index.html`、`single.html`、`assets/`，再到根 `index.html` 的卡片列表加一条。

## 本地编辑（仅本地可见）

用 `file://` 或 `localhost` 打开 `index.html` 时，页面左下角会出现「编辑文案」：点文字直接改，数字块也能改，能保存回文件；部署上线后这个入口不会出现。

各版本均为非官方同人制作，与所借用的品牌无关。
