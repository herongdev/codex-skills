# Mini Program Theme Tokenization

Read this for WeChat mini programs, TDesign mini program, uni-app targeting mini programs, `.wxss`, `app.json`, `theme.json`, custom tab bars, and global style variables.

## WeChat App Shell

Enable dark mode in `app.json` and point shell values to `theme.json`:

```json
{
  "darkmode": true,
  "themeLocation": "theme.json",
  "window": {
    "navigationBarTextStyle": "@navTxtStyle"
  }
}
```

Use `theme.json` for values the native shell reads:

```json
{
  "light": {
    "navTxtStyle": "black"
  },
  "dark": {
    "navTxtStyle": "white"
  }
}
```

## Global Token Files

Create or extend:

- `styles/app.vars.wxss`: app semantic variables and light/dark values.
- `styles/td.wxss`: TDesign variable mapping to app tokens.
- `styles/td.tabbar.wxss`: custom tab bar variables when needed.
- `app.wxss`: imports these files in order.

```css
@import "./styles/app.vars.wxss";
@import "./styles/td.wxss";
@import "./styles/td.tabbar.wxss";
```

## App Variables

Scope variables to `page`, `:host`, `.page`, and custom root classes so both pages and components inherit them.

```css
page,
:host,
.page,
.app-tab-bar {
  --app-color-primary: #008858;
  --app-color-primary-soft: #e3f9e9;
  --app-page-x: 24rpx;
  --app-card-radius: 18rpx;
  --app-space-md: 12rpx;
  --app-safe-area-bottom: constant(safe-area-inset-bottom);
  --app-safe-area-bottom: env(safe-area-inset-bottom);
}

@media (prefers-color-scheme: light) {
  page,
  :host,
  .page,
  .app-tab-bar {
    --app-bg-page: #f3f5f4;
    --app-bg-container: #ffffff;
    --app-text-primary: rgba(0, 0, 0, 0.9);
    --app-text-secondary: rgba(0, 0, 0, 0.62);
    --app-border-subtle: rgba(0, 0, 0, 0.06);
  }
}

@media (prefers-color-scheme: dark) {
  page,
  :host,
  .page,
  .app-tab-bar {
    --app-bg-page: #181818;
    --app-bg-container: #242424;
    --app-text-primary: rgba(255, 255, 255, 0.9);
    --app-text-secondary: rgba(255, 255, 255, 0.62);
    --app-border-subtle: rgba(255, 255, 255, 0.08);
  }
}
```

Use `rpx` for spacing, radii, and sizes. Include safe-area aliases when pages use custom navigation or tab bars.

## TDesign Mapping

Bind TDesign variables to app tokens in one file instead of patching each component:

```css
page,
.page {
  --td-brand-color: var(--app-color-primary);
  --td-text-color-brand: var(--app-color-primary);
  --td-text-color-link: var(--app-color-primary);
  --td-brand-color-active: var(--app-color-primary-strong);
  --td-brand-color-light: var(--app-color-primary-soft);

  --td-bg-color-page: var(--app-bg-page);
  --td-bg-color-container: var(--app-bg-container);
  --td-text-color-primary: var(--app-text-primary);
  --td-text-color-secondary: var(--app-text-secondary);
  --td-border-level-1-color: var(--app-border-subtle);

  --td-radius-small: 6rpx;
  --td-radius-default: 12rpx;
  --td-spacer: 16rpx;
}
```

For custom tab bars, pass a class to the TDesign component if supported, then define:

```css
.app-tab-bar {
  --td-tab-bar-bg-color: var(--app-tabbar-bg, var(--td-bg-color-container));
  --td-tab-bar-color: var(--app-tabbar-color, var(--td-text-color-secondary));
  --td-tab-bar-active-color: var(--app-tabbar-active-color, var(--app-color-primary));
  --td-tab-bar-active-bg: var(--app-tabbar-selected-bg, var(--app-color-primary-soft));
}
```

## Page Migration

- Replace page-level `#fff`, `#000`, `rgba(...)`, repeated `24rpx`, and shadow values with `var(--app-*)`.
- Put recurring chips, cards, filters, badges, search bars, buttons, panels, and empty states on tokenized classes.
- Keep component-local layout values only when they are truly unique to that component's geometry.
- For image overlays and map markers, use tokens for the overlay/scrim but keep asset colors if they are part of the asset.

## uni-app Notes

For uni-app, place global variables in `App.vue` or imported global styles. Use the same semantic names and `@media (prefers-color-scheme)` when the target platform supports it. Keep mini-program-specific shell settings in the platform app config.

## Verification

Check WeChat DevTools in light and dark. Inspect navigation text, custom navbar, tab bar, TDesign controls, popups, sheets, form inputs, skeletons, empty states, and pages inside subpackages/skills. Grep:

```sh
rg -n "#[0-9A-Fa-f]{3,8}|rgba?\\(|background:|color:" app.wxss pages components styles
```

Token files can contain raw values; page/component files should mostly consume variables.
