# 小岛经济史 · Economic History of an Island（多语言纯静态网站）

这是一个纯静态、零外部依赖、支持 9 种世界主要语言的单页图文经济史网站，去掉序言直接从第 01 节开始，完整连贯收录全部 37 节内容、38 张 16:9 插画（含封面）和 7 张全语言本土化机制图。

## 支持语言（浏览器自动识别 + 右上角手动切换）

访问页面时会自动检测浏览器语言（`navigator.languages` / `navigator.language`），也支持在右上角语言下拉菜单（或手机端 `Aa` 设置面板）手动切换，或通过 `?lang=xx` 链接直接分享指定语言版本：

- `zh-CN` — 简体中文
- `zh-TW` — 繁體中文
- `en` — English（不支持语种默认回退语言）
- `ja` — 日本語
- `ko` — 한국어
- `es` — Español
- `fr` — Français
- `de` — Deutsch
- `pt` — Português

## 目录结构

```text
website/
├── index.html          # 主页面（支持自动语种识别、深浅护眼三主题、手机端底部导航）
├── assets/
│   ├── favicon.svg     # 网站图标
│   ├── i18n/           # 9 种语言按需加载数据包（兼容在线部署与本地双击打开）
│   │   ├── zh-CN.js
│   │   ├── zh-TW.js
│   │   ├── en.js
│   │   ├── ja.js
│   │   ├── ko.js
│   │   ├── es.js
│   │   ├── fr.js
│   │   ├── de.js
│   │   └── pt.js
│   └── img/
│       ├── cover.jpg   # 封面全景图
│       └── site/       # 37 章配图（p01.webp – p37.webp）
└── README.md
```

> 后续如需修改某一种语言的文字，直接编辑上级目录 `i18n/<语言代码>.json`，再双击 `双击更新网页.bat` 即可重新生成 `website/`。

## 快速上线方式（任选其一，均免费）

1. **Cloudflare Pages（国内访问较稳定，推荐）**
   - 登录 Cloudflare 控制台 → Workers & Pages → 创建 Pages → 选择「直接上传（Direct Upload）」。
   - 直接把整个 `website` 文件夹拖进去，10 秒即可生成可访问网址，也可一键绑定自己的域名。
2. **Vercel / Netlify Drop**
   - 打开 https://app.netlify.com/drop 或 Vercel 控制台，将 `website` 文件夹直接拖入即可上线。
3. **GitHub Pages**
   - 将 `website` 文件夹内的所有文件推到 GitHub 仓库根目录，在 `Settings → Pages` 中启用即可。
4. **自有服务器 / 宝塔面板**
   - 把 `website` 目录内文件上传到站点根目录（默认首页为 `index.html`）即可直接访问。
