# Theme Tokenization Prompts

Use these prompts with the `theme-tokenization` Codex skill.

## Web

```txt
Use $theme-tokenization to add CSS variable design tokens and light/dark theme support to this Next.js app. Map Tailwind and Ant Design to the tokens, then migrate the main pages away from hard-coded colors.
```

```txt
Use $theme-tokenization to refactor this Nuxt/Tailwind site so colors, spacing, radius, shadows, and typography come from semantic tokens. Keep the current visual style, but make dark mode work.
```

## WeChat Mini Program

```txt
Use $theme-tokenization to make this WeChat mini program support dark mode. Add app.json darkmode/themeLocation wiring, theme.json shell values, app.wxss imports, app semantic variables, and TDesign variable mapping.
```

```txt
Use $theme-tokenization to migrate these mini program pages from hard-coded wxss colors and rpx spacing to shared app tokens. Keep custom tab bar and safe-area behavior correct.
```

## HarmonyOS ArkTS

```txt
Use $theme-tokenization to move the hard-coded ArkTS colors into resources/base/element/color.json and resources/dark/element/color.json, then update components to use $r('app.color.*').
```

```txt
Use $theme-tokenization to add font size, spacing, and radius tokens in HarmonyOS float resources, then refactor repeated .fontSize(), padding(), and .borderRadius() values.
```

## Flutter

```txt
Use $theme-tokenization to replace this Flutter app's inline ThemeData and const Color values with AppTheme, ColorScheme, ThemeExtension, AppSpacing, and AppRadius. Support ThemeMode.system.
```

## Multi-Platform

```txt
Use $theme-tokenization to align the Web, WeChat mini program, HarmonyOS ArkTS, and Flutter clients around the same semantic token vocabulary while keeping each platform's native implementation style.
```
