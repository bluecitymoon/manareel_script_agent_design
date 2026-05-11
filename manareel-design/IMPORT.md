# 把 manareel-design 导入到 Claude Design 并和团队共享

Claude Design（claude.ai/design）目前是 Anthropic Labs 的研究预览功能，可以让你和团队通过和 Claude 对话来生成、迭代、分享设计。它没有「一键导入成画布」的入口，但可以把整个 manareel-design 项目作为**上下文**附进去，让 Claude 直接基于你已有的 tokens / 组件 / 三屏页面来生成画布上的设计。

下面是从导入到分享的完整步骤。

---

## 0 · 前置条件

| 计划 | 是否可用 | 备注 |
| --- | --- | --- |
| Pro / Max | ✅ 默认开启 | 直接访问 [claude.ai/design](https://claude.ai/design) |
| Team | ✅ 默认开启 | 同上 |
| Enterprise | ⚠️ 默认关闭 | 管理员需到 *Organization settings → Capabilities → Anthropic Labs* 把 *Claude Design* 开关打开 |
| Free | ❌ 暂不可用 | — |

如果是 Team / Enterprise 想全员使用，先让管理员确认开关已经开启，再继续下一步。

---

## 1 · 创建新项目

1. 打开 [claude.ai/design](https://claude.ai/design)
2. 点 *New project*，给项目起个名字，例如 `ManaReel · 漫剧工作台`
3. 进入项目后会看到左侧 chat、右侧 canvas 的双栏布局

> 提示：Claude Design 的项目会自动继承你所在组织的 design system；如果团队还没有设过组织级 design system，那 Claude 会以你给的素材为准。

---

## 2 · 把现有项目作为上下文上传

把上下文交给 Claude，结果会更贴近你已有的视觉。两个推荐方式（任选其一即可）：

### A · 上传 zip（推荐，最简单）

1. 在 chat 输入框旁找到 *Attach* / 回形针图标
2. 上传 [`../manareel-design.zip`](../manareel-design.zip) — 已经打包好放在 `claudecode/manareel-design.zip`
3. 等 Claude 提示「已读取 N 个文件」即可

zip 包内含完整的 `tokens/`、`components/`、`pages/`、`docs/`，外加文档主页 `index.html` 与原始 `pages/full-mockup.html`。

### B · 单独附几张「样例图 + 关键文件」

如果不想传整个 zip，可以挑这几个最具代表性的文件单独上传：

- `pages/full-mockup.html` — 一键看到三屏完整效果（强烈建议带上）
- `tokens/tokens.css` — 让 Claude 拿到所有 CSS 变量
- `components/components.css` — 让 Claude 知道现有组件命名

加上一两张三屏的截图（首页 / 向导 / 编辑器各一张）作为「视觉锚」，效果会非常稳。

---

## 3 · 让 Claude 把它「画」到画布上

把下面这段 prompt 直接粘到 chat（自由调整）：

```
我已经把一个名为 manareel-design 的设计系统作为上下文上传给你，请：

1. 读取 tokens/tokens.css，把里面的 CSS 变量当作我们项目的 design tokens（暗色 + 青/紫霓虹）。
2. 读取 components/components.css，把 .btn / .pill / .project-card / .wcard / .msg / .node 等
   当作我们已有组件，命名保持一致。
3. 在画布上分别还原这三屏：
   - pages/home.html  → 首页（hero + composer + 项目网格）
   - pages/wizard.html → 生成与核对向导
   - pages/editor.html → 剧集编辑器（rail / chat / canvas / inspector 四栏）

按从左到右、从上到下的顺序铺成一个 design overview 看板。每屏作为一个独立 frame。
保持原项目的字体（Quicksand + JetBrains Mono）和颜色变量。
```

Claude 会在 canvas 上生成对应的 frame，之后用 chat / inline comment 继续微调。

---

## 4 · 和团队共享

设计差不多定型后，点画布右上角的 **Share** 按钮，可以选三档权限：

| 权限 | 适合场景 |
| --- | --- |
| **View only** | 给跨部门同事 / 老板看效果 |
| **Comment** | 让设计/产品/工程一起在画布上贴评论 |
| **Edit** | 让另外几位同事和 Claude 一起在同一项目里迭代 |

链接默认作用域是「组织内部」，方便对齐到公司账号体系。

---

## 5 · 导出 / 交付

如果还需要导出给团队外的人，画布右上角 **Export** 提供：

- `.zip` 全套打包
- `PDF` / `PPTX`
- 发送到 Canva
- Standalone HTML（单文件）
- *Handoff to Claude Code* — 一键交给 Claude Code 去做工程化

工程交付场景推荐 *Standalone HTML* 或 *Handoff to Claude Code*。

---

## 常见问题

**Q：Claude Design 里能不能直接「打开」我现有的 HTML 文件？**
A：不能。Claude Design 的画布是 Claude 生成出来的，不接收外部 HTML 当画布。但可以把 HTML 作为上下文交给它，让它在画布上重建。

**Q：上传 zip 时报错或解析慢？**
A：官方建议链接 codebase 时只挂载子目录而不是整个 monorepo；这里的 zip 才 60+KB，正常应该秒读。如果一直 loading，新开一个 chat tab 重试。

**Q：分享出去的链接会不会暴露给组织外？**
A：默认仅组织内可见。如果需要给组织外的人看，使用「Export → Standalone HTML / PDF」更稳。

---

## 速查清单

- [ ] 确认计划可用 / Enterprise 开关已开
- [ ] 在 claude.ai/design 新建项目 *ManaReel · 漫剧工作台*
- [ ] 上传 `claudecode/manareel-design.zip`
- [ ] 粘贴第 3 节的初始 prompt
- [ ] 用 chat / inline comment 微调
- [ ] Share → 选权限 → 发给团队
