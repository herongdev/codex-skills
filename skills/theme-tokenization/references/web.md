# Web Theme Tokenization

Read this when the project is React, Next.js, Nuxt, Vue, Vite, Tailwind, Ant Design, CSS modules, Sass, or plain CSS.

## Discovery

Check global CSS first: `app/globals.css`, `src/styles.css`, `assets/css/main.css`, `styles/tokens/*.css`, `tailwind.config.*`, `postcss.config.*`, theme providers, and component-library providers. Then search page/component code for `#[0-9A-Fa-f]`, `rgba(`, `text-gray`, `bg-`, `dark:`, `var(--`, and inline style objects.

## Recommended Structure

- `styles/tokens/colors.css`: CSS variables for semantic colors and shadows.
- `styles/tokens/spacing.css`, `typography.css`, `fonts.css`: non-color foundations.
- `styles/tokens/index.css`: imports all token CSS.
- `design-tokens/colors.mjs` or `tokens.ts`: JS source for component libraries that require real values.
- `theme.ts` or `antDesignTheme.ts`: maps app tokens into Ant Design, MUI, Nuxt UI, etc.

Use the repo's existing naming. If none exists, prefer `--app-*` for app tokens and reserve raw palette steps for token files only.

If the repo must publish tokens to several platforms, use or add a generator only when justified. A Style Dictionary-style setup is appropriate when one JSON/YAML token source needs to emit CSS variables, TS constants, Android/iOS resources, or Flutter code; direct platform token files are simpler for one app.

## CSS Variable Pattern

Use class/data selectors when manual switching is needed. Use `@media (prefers-color-scheme)` only when the app will always follow system theme.

```css
:root {
  color-scheme: light;
  --app-bg-page: #f7faf8;
  --app-surface: #ffffff;
  --app-text: #17211c;
  --app-text-muted: #496056;
  --app-border: #d8eadf;
  --app-primary: #00b96b;
  --app-primary-soft: #ecfff5;
  --app-radius-md: 6px;
  --app-space-4: 16px;
}

:root.dark,
:root[data-theme="dark"],
[data-theme="dark"] {
  color-scheme: dark;
  --app-bg-page: #101513;
  --app-surface: #1c2721;
  --app-text: #eef7f2;
  --app-text-muted: #9aaea5;
  --app-border: rgba(218, 238, 228, 0.14);
  --app-primary: #43d497;
  --app-primary-soft: rgba(67, 212, 151, 0.18);
}
```

Set the app shell:

```css
html,
body {
  background: var(--app-bg-page);
  color: var(--app-text);
  font-family: var(--app-font-sans);
}
```

## Tailwind

For Tailwind v3, map utilities to CSS variables in `tailwind.config.*`:

```ts
extend: {
  colors: {
    surface: "var(--app-surface)",
    text: "var(--app-text)",
    muted: "var(--app-text-muted)",
    primary: "var(--app-primary)",
    border: "var(--app-border)",
  },
  spacing: {
    "app-4": "var(--app-space-4)",
  },
}
```

For Tailwind v4 or Nuxt UI, use `@theme` to map token variables into utilities. Keep `base.css` loaded before theme mappings.

## Component Libraries

Map library tokens once at the provider boundary. For Ant Design:

```ts
export function createAntDesignTheme() {
  return {
    cssVar: { prefix: "app-ant" },
    token: {
      colorPrimary: colors.primary,
      colorText: colors.text,
      colorTextSecondary: colors.textSecondary,
      colorBorder: colors.border,
      colorBgContainer: colors.surface,
      colorBgLayout: colors.surfacePage,
      fontFamily: appFontSans,
      borderRadius: 6,
    },
  };
}
```

If the library supports CSS variables, prefer binding it to app variables. If it needs runtime JS values, keep the JS token object synchronized with CSS token names.

## Theme Providers

For Next.js, `next-themes` with `attribute="class"` and `defaultTheme="system"` works well. Avoid hydration mismatch by rendering a fixed-size placeholder until mounted. Update `meta[name="theme-color"]` after changes when mobile browser chrome matters.

For Nuxt, use `colorMode` with `preference: "system"` and selectors matching your CSS, such as `.dark` or `[data-theme="dark"]`.

## Migration

- Replace `text-gray-*`, `bg-white`, `border-gray-*`, inline hex, and repeated spacing constants with semantic utilities or `var(--app-*)`.
- Convert component variants to consume tokens: buttons, chips, tabs, cards, drawers, forms, tables, alerts, modals, skeletons, and empty states.
- Keep raw color ramps inside `tokens/colors.*`; components should read semantic aliases.

## Verification

Run the web project's build/typecheck/lint. Then inspect light and dark in a browser. Use grep patterns like:

```sh
rg -n "#[0-9A-Fa-f]{3,8}|rgba?\\(|text-gray-|bg-white|dark:" src app components styles
```

Remaining matches are acceptable only for token files, third-party resets, media-specific overlays, or explicitly intentional exceptions.
