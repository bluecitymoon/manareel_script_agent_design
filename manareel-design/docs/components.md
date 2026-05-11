# 组件清单 / Components

所有组件样式在 [`../components/components.css`](../components/components.css)。命名采用 BEM 风格，按 原子 → 表单 → 导航 → 卡片 → 业务模块 顺序排列。

## 原子 / Atoms

| 组件 | 类名 | 修饰符 | 预览 |
| --- | --- | --- | --- |
| 按钮 | `.btn` | `--primary` `--ghost` `--text` `--sm` `:disabled` | [buttons.html](../components/buttons.html) |
| 圆形发送 | `.send-btn` | `:disabled` | [buttons.html](../components/buttons.html) |
| 虚线添加 | `.ghost-add` | — | [buttons.html](../components/buttons.html) |
| 胶囊 | `.pill` | `--cyan` `--success` `--ink` | [pills.html](../components/pills.html) |
| 可点击胶囊 | `.chip-btn` | — | [pills.html](../components/pills.html) |
| 系统消息 | `.system-chip` | — | [pills.html](../components/pills.html) |
| 头像 | `.avatar` | — | [pills.html](../components/pills.html) |

## 表单 / Forms

| 组件 | 类名 | 备注 |
| --- | --- | --- |
| 单行 | `.field-input` | 默认深色磨砂底 + 青色 focus 环 |
| 多行 | `.field-textarea` | 同上，min-height 92px，可纵向 resize |
| 下拉 | `.select` | 内嵌 SVG 箭头（青色） |
| 表单行 | `.field-row` `.field-label` | 左侧 160px 标签 + 右侧填充 |
| 画幅卡 | `.ratio-card` | `is-active` `is-landscape` |
| 配置块 | `.config-block` | 多组表单堆叠到一张磨砂卡 |

预览：[forms.html](../components/forms.html)

## 导航 / Navigation

| 组件 | 类名 | 备注 |
| --- | --- | --- |
| 顶栏 | `.appbar` | `__brand` `__brand-mark` `__nav` `__right` |
| 切换 tab | `.appbar__nav a.is-active` | 青色 tint 背景 + 内描边 |
| 步骤条 | `.stepper` | `__item` 支持 `is-done` `is-active` |
| 工具轨 | `.editor__rail` `.rail-btn` | 56px 宽 · 38px 圆角按钮 |
| 营销条 | `.promo-strip` | 紫青横向渐变 |

预览：[nav.html](../components/nav.html)

## 卡片 / Cards

| 组件 | 类名 | 备注 |
| --- | --- | --- |
| 项目卡 | `.project-card` | `--new` 虚线 · 封面 `__cover` 支持 `--alt` `--ink` |
| 角色卡 | `.character-card` | `__title em` 显示标签胶囊 |
| 剧集卡 | `.episode-card` | mono 字体的剧本块 + 虚线边 |
| 向导大卡 | `.wcard` | head + body + foot |

预览：[cards.html](../components/cards.html)

## 业务模块 / Modules

| 组件 | 类名 | 备注 |
| --- | --- | --- |
| 消息气泡 | `.msg` | `--ai`（青紫）`--user`（白）`--editor`（紫） |
| 输入条 | `.chat-input` | `:focus-within` 触发青色 focus 环 |
| 余额块 | `.wallet` | 渐变 + glow，强调金额 |
| 摘要 | `.summary` | 通用半透明卡 |
| 角色短条 | `.role-chip` | 头像支持 `--alt`（绿）`--ink`（红）|
| 分镜节点 | `.node` | `--cyber` `--warm` `--ink` `--neutral` `--placeholder` |

预览：[chat.html](../components/chat.html) · [inspector.html](../components/inspector.html) · [canvas.html](../components/canvas.html)

## 页面级布局

| 页面 | 文件 | 关键栅格 |
| --- | --- | --- |
| 首页 | [pages/home.html](../pages/home.html) | `.home` 1180px max-width，`.project-grid` auto-fill 248px |
| 向导 | [pages/wizard.html](../pages/wizard.html) | `.wizard` 920px，`.field-row` 160px label + 1fr |
| 编辑器 | [pages/editor.html](../pages/editor.html) | `.editor` 56 / 360 / 1fr / 320 四栏，1100px 起降级 |

## 响应式断点

```css
@media (max-width: 1100px) {
  .editor      { grid-template-columns: 56px 320px 1fr 280px; }
  .field-row   { grid-template-columns: 130px 1fr; gap: 1rem; }
}
@media (max-width: 900px) {
  .editor      { grid-template-columns: 56px 1fr; }
  .canvas, .insp { display: none; }
}
```
