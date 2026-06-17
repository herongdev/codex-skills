# Codex Skills

[English](./README.md)

这是一个面向真实项目开发和重构的 Codex Skills 开源仓库。

当前主打 skill 是 `theme-tokenization`：它能指导 Codex 把散落在项目里的颜色、字体、间距、圆角、阴影等样式，整理成统一的设计 token，并支持明暗主题。它覆盖 Web、微信小程序、HarmonyOS ArkTS、Flutter 等多端项目。

## Skills

| Skill | 作用 | 状态 |
| --- | --- | --- |
| [`theme-tokenization`](./skills/theme-tokenization/SKILL.md) | 为 Web、小程序、HarmonyOS ArkTS、Flutter 等项目添加或重构明暗主题和样式 token 化体系。 | 可用 |

## 这个仓库解决什么问题

很多项目只在单一技术栈里做了 dark mode 或 design tokens。但真实产品往往更复杂：你可能同时有 Next.js 官网、微信小程序、HarmonyOS App、Flutter 客户端。它们都应该像同一个产品，而不是每一端各写一套散乱样式。

`theme-tokenization` 会让 Codex 按一套可复用流程处理：

- 先发现项目里已有的主题、样式、组件库约定；
- 定义语义化 token，比如 `surface`、`text-muted`、`primary-soft`；
- 建立颜色、字体、间距、圆角、阴影等基础 token；
- 把 Tailwind、Ant Design、TDesign、ArkTS resources、Flutter `ThemeData` 映射到统一 token；
- 把页面和组件里的硬编码颜色、间距、字体迁移到 token；
- 同时检查浅色和深色主题下的导航栏、TabBar、弹窗、表单、空状态、加载状态等细节。

## 安装

把 skill 复制到 Codex 的 skills 目录：

```sh
cp -R skills/theme-tokenization "${CODEX_HOME:-$HOME/.codex}/skills/"
```

如果你想本地开发这个 skill，可以用软链接：

```sh
ln -s "$PWD/skills/theme-tokenization" "${CODEX_HOME:-$HOME/.codex}/skills/theme-tokenization"
```

如果 Codex 没有立刻识别，可以重启 Codex 或开一个新线程。

## 示例 Prompt

Web 项目：

```txt
Use $theme-tokenization to add design tokens and light/dark theme support to this Next.js app.
```

微信小程序：

```txt
Use $theme-tokenization to make this WeChat mini program support dark mode with app.json, theme.json, app.wxss, and TDesign variables.
```

HarmonyOS ArkTS：

```txt
Use $theme-tokenization to move the hard-coded ArkTS colors into HarmonyOS base/dark resource tokens.
```

更多示例在 [`examples/theme-tokenization/prompts.md`](./examples/theme-tokenization/prompts.md)。

## 目录结构

```txt
codex-skills/
  skills/
    theme-tokenization/
      SKILL.md
      agents/openai.yaml
      references/
        web.md
        miniprogram.md
        app.md
  examples/
    theme-tokenization/
      prompts.md
      before-after.md
```

`skills/` 下的每个目录都可以直接复制到 `~/.codex/skills/` 使用。

## theme-tokenization 覆盖的平台

### Web

适用于 React、Next.js、Nuxt、Vue、Vite、Tailwind、Ant Design、普通 CSS/CSS Modules/Sass 等项目。

它会优先建立 CSS 变量和语义化 token，然后把 Tailwind 或组件库主题映射到这些 token 上。

### 微信小程序

适用于微信小程序、TDesign 小程序、uni-app 小程序端。

重点处理：

- `app.json` 里的 `darkmode` 和 `themeLocation`；
- `theme.json` 里的系统导航文字颜色；
- `app.wxss` 全局 token 引入；
- `styles/app.vars.wxss` 业务 token；
- `styles/td.wxss` TDesign 变量映射；
- 自定义 TabBar 和 safe-area。

### HarmonyOS ArkTS

适用于 ArkTS 项目和 HarmonyOS App。

重点处理：

- `resources/base/element/color.json`；
- `resources/dark/element/color.json`；
- `resources/base/element/float.json`；
- 组件里的 `$r('app.color.*')` 和 `$r('app.float.*')`；
- 状态栏、导航栏、SVG template 图标的颜色适配。

### Flutter

适用于 Flutter 项目。

重点处理：

- `AppTheme.light` / `AppTheme.dark`；
- `ThemeMode.system`；
- `ColorScheme`；
- `ThemeExtension`；
- `AppSpacing`、`AppRadius`、文字样式常量。

## 以后怎么扩展

这个仓库可以继续放更多 Codex skills，比如：

- UI/UX review skill；
- 小程序审核/上架 skill；
- HarmonyOS ArkTS migration skill；
- GitHub PR review/fix skill；
- 文档、课程、PPT、PDF 等专门 skill。

建议每个 skill 都放在：

```txt
skills/<skill-name>/
```

配套示例放在：

```txt
examples/<skill-name>/
```

这样以后仓库会像一个真正的 skill library，而不是散文件合集。

## 贡献

欢迎贡献。新增或修改 skill 时，尽量保持：

- skill 职责单一；
- `SKILL.md` 简洁；
- 复杂平台细节放进 `references/`；
- 不要把业务项目名、密钥、隐私截图放进仓库；
- 修改后用 Codex skill validator 校验。

更多规则见 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。

## License

MIT
