# ManaReel · Design System

从 `manareel-mockup.html` 抽取并整理出来的设计系统文档项目。包含 design tokens、组件样式与三屏页面示例，无构建步骤，纯静态站点。

## 快速使用

- **本地预览**：直接双击或在浏览器里打开 [`index.html`](./index.html) 即可看到文档主页。所有页面均为静态 HTML，无任何构建依赖。
- **导入到 Claude Design 与团队共享**：见 [`IMPORT.md`](./IMPORT.md)，并使用同级目录下打包好的 `manareel-design.zip` 作为上下文上传。

## 目录结构

```
manareel-design/
├── index.html              # 文档主页（Storybook 风格落地页）
├── tokens/
│   ├── tokens.css          # 所有 CSS 变量（颜色 / 边框 / 文字 / 阴影 / 圆角 / 字体）
│   ├── colors.html         # 色板预览
│   ├── typography.html     # 字体与字阶
│   └── effects.html        # 阴影 · 霓虹 · 圆角 · 背景渐晕
├── components/
│   ├── components.css      # 所有组件样式（依赖 tokens.css）
│   ├── buttons.html        # btn / send-btn / ghost-add
│   ├── pills.html          # pill / chip-btn / system-chip / avatar
│   ├── forms.html          # field-input / field-textarea / select / ratio-card
│   ├── nav.html            # appbar / stepper / rail / promo-strip
│   ├── cards.html          # project-card / character-card / episode-card / wcard
│   ├── chat.html           # msg / chat-input / config-block
│   ├── inspector.html      # wallet / summary / role-chip
│   └── canvas.html         # node 四种氛围 + canvas 网格背景
├── pages/
│   ├── home.html           # 首页（hero · composer · 项目网格）
│   ├── wizard.html         # 向导（stepper · wcard）
│   ├── editor.html         # 剧集编辑器（rail · chat · canvas · inspector）
│   └── full-mockup.html    # 原始单文件 mockup（保留备份）
├── assets/
│   └── docs.css            # 文档站点专属外壳样式
└── docs/
    ├── README.md           # 本文件
    ├── tokens.md           # 设计 token 速查表
    └── components.md       # 组件清单
```

## 在新页面里使用

任何想继承 ManaReel 主题的页面，只需要先引入 token 与组件样式：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">

<link rel="stylesheet" href="./tokens/tokens.css">
<link rel="stylesheet" href="./components/components.css">
```

之后在 `<body>` 中按 BEM 类名（`.btn`、`.pill`、`.project-card` 等）拼装即可，所有颜色与阴影都通过 `var(--xxx)` 接到 tokens。

## 设计语言摘要

- 调性：黑底 + 冷色淡紫白边框 + 青/紫霓虹强调
- 字体：Quicksand 担当 UI / 正文，JetBrains Mono 担当元数据 / 编号
- 卡片：半透明 `rgba(0,0,0,.55)` + `backdrop-filter: blur(20-24px)`
- 强调色：`--cyan-bright` 用于 active 状态，`--cyan-50` + `--neon-text-glow` 用于霓虹文字

## 来源

本项目直接从 `../manareel-mockup.html` 拆分整理而来。原始单文件在 `pages/full-mockup.html` 中保留了完整的备份。
