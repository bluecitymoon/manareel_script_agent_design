# Design Tokens 速查表

所有 token 都定义在 [`../tokens/tokens.css`](../tokens/tokens.css) 的 `:root` 中。

## 表面 / Surfaces

| Token | 值 | 用途 |
| --- | --- | --- |
| `--bg` | `#000000` | 页面底色 |
| `--bg-elev` | `#0a0a0a` | 抬升一层 |
| `--bg-mid` | `#121214` | 中间层 |
| `--surface` | `rgba(0,0,0,.55)` | 半透明卡片底（配合 `backdrop-filter: blur(20-24px)`） |
| `--surface-solid` | `#161618` | 不透明卡片 |
| `--surface-soft` | `rgba(255,255,255,.04)` | hover 微亮 |
| `--surface-strong` | `rgba(255,255,255,.08)` | 强调浮层 |

## 边框 / Borders

冷色淡紫白（`rgb(208, 212, 241)`）按不透明度梯度。

| Token | 值 |
| --- | --- |
| `--border-faint` | `rgba(208,212,241,.08)` |
| `--border` | `rgba(208,212,241,.16)` |
| `--border-strong` | `rgba(208,212,241,.28)` |

## 文字 / Text

| Token | 值 |
| --- | --- |
| `--text` | `#ffffff` |
| `--text-soft` | `rgba(255,255,255,.82)` |
| `--text-muted` | `rgba(255,255,255,.6)` |
| `--text-faint` | `rgba(255,255,255,.38)` |

## 强调色

| Token | 值 |
| --- | --- |
| `--cyan` | `#06b6d4` |
| `--cyan-bright` | `#22d3ee` |
| `--cyan-50` | `#ecfeff` |
| `--cyan-tint` | `rgba(6,182,212,.20)` |
| `--cyan-glow-inner` | `rgba(16,185,214,.85)` |
| `--fuchsia` | `#c026d3` |
| `--fuchsia-soft` | `rgba(192,38,211,.22)` |

## 状态

| Token | 值 |
| --- | --- |
| `--success` | `#4ade80` |
| `--warn` | `#fbbf24` |
| `--danger` | `#f87171` |

## 阴影 / Glow

```css
--neon-text-glow:
  rgba(16, 185, 214, 0.85) 0 0 1px,
  rgba(34, 211, 238, 0.45) 0 0 16px,
  rgba(192, 38, 211, 0.28) 0 0 32px;

--shadow-card: 0 8px 32px rgba(0, 0, 0, 0.5);

--shadow-cyan:
  0 0 0 1px rgba(6, 182, 212, 0.45),
  0 0 24px rgba(6, 182, 212, 0.18);
```

## 圆角

| Token | 值 |
| --- | --- |
| `--r-sm` | `10px` |
| `--r-md` | `16px` |
| `--r-lg` | `20px` |
| `--r-pill` | `9999px` |

## 字体

```css
--font-sans: 'Quicksand', -apple-system, BlinkMacSystemFont,
             'PingFang SC', 'Segoe UI', sans-serif;
--font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular,
             Menlo, monospace;
```

## 页面背景渐晕

`body` 使用了顶部紫、底部青的两个 `radial-gradient`：

```css
background-image:
  radial-gradient(ellipse 1200px 600px at 50% -10%,
    rgba(192,38,211,0.12), transparent 60%),
  radial-gradient(ellipse 1000px 500px at 50% 110%,
    rgba(6,182,212,0.10), transparent 60%);
background-attachment: fixed;
```
