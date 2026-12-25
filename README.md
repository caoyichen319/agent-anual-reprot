# agent-anual-reprot

把和 AI agent 一起过的一年，做成「年度报告」分享页。一个版本一个目录，页面都是零外链、无 CDN 的单页。

## 版本

| 版本 | 页面 | 单文件 | 说明 |
|---|---|---|---|
| 网易云音乐 · A 版 | [`netease-a/index.html`](netease-a/index.html) | [`netease-a/single.html`](netease-a/single.html) | 2026 年度听歌报告 · 13 屏 · 守夜人 |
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
    ├── single.html         # 单文件版（含头像和海报）
    ├── preview.jpg         # 13 屏总览
    └── assets/
        ├── avatar.jpg
        └── og.jpg
```

## 打开报告

- 电脑离线阅读时，下载对应版本的 `single.html`，双击用桌面浏览器打开。头像、插画、纸纹和海报随文件提供。分享版无需安装依赖，也不读取浏览器草稿。
- 用滚轮、方向键或页码刻度翻页。Home 回到封面，End 直达提示词。末页可复制完整提示词。
- A 版第 12 页、B 版第 11 页可以点击海报放大，按 Esc 关闭。点击「保存海报 PNG」可下载 1080 × 1350 的原图。
- 手机分享时，请在静态站点上按原目录部署并发送网页链接。微信附件和系统文件预览可能禁用脚本，电脑版单文件仅面向正常浏览器。

## 添加版本

为新版本建立独立目录，包含网页入口 `index.html`、电脑离线版 `single.html` 和所需素材。在根目录的 `index.html` 增加入口，保留其他版本的目录和链接。

## A 版本地编辑（仅本地可见）

用本地文件路径或 localhost 打开 `netease-a/index.html`，点击左下角「编辑文案」即可修改文字和数字，完成后保存。线上页面和电脑分享版隐藏编辑入口。

各版本均为非官方同人制作，与所借用的品牌无关。
