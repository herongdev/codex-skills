# App Theme Tokenization

Read this for HarmonyOS ArkTS, Flutter, native app projects, app status/navigation bars, resource colors, or mobile UI code with scattered style constants.

## HarmonyOS ArkTS

Use resources as the theme source of truth:

- `entry/src/main/resources/base/element/color.json`: light/default color token values.
- `entry/src/main/resources/dark/element/color.json`: dark values with exactly the same token names.
- `entry/src/main/resources/base/element/float.json`: font sizes, spacing, radii, and other dimensions.
- Optional helper files such as `ColorUtils.ets`, `AppTokens.ets`, or `styles/*.ets` can provide readable aliases, but they should point to resources.

Color token example:

```json
{
  "color": [
    { "name": "page_bg", "value": "#F6F6F6" },
    { "name": "surface", "value": "#FFFFFF" },
    { "name": "primary", "value": "#FF6A00" },
    { "name": "primary_bg", "value": "#FFF2E8" },
    { "name": "text", "value": "#1F2329" },
    { "name": "text2", "value": "#5B616E" },
    { "name": "text3", "value": "#8A9099" },
    { "name": "border", "value": "#D0D5DD" }
  ]
}
```

Dark file must repeat the same `name` values with dark-appropriate contrast.

Dimension token example:

```json
{
  "float": [
    { "name": "font_size_sm", "value": "14fp" },
    { "name": "font_size_md", "value": "16fp" },
    { "name": "space_xs", "value": "8vp" },
    { "name": "space_md", "value": "16vp" },
    { "name": "radius_md", "value": "12vp" },
    { "name": "radius_full", "value": "999" }
  ]
}
```

Consume resources in ArkTS:

```ts
Text(title)
  .fontSize($r('app.float.font_size_md'))
  .fontColor($r('app.color.text'));

Column()
  .backgroundColor($r('app.color.surface'))
  .border({ width: 1, color: $r('app.color.border') })
  .borderRadius($r('app.float.radius_md'));
```

Use `ResourceColor` for color props:

```ts
@Component
export struct AppIcon {
  color: ResourceColor = $r('app.color.text3');
}
```

For SVG icons with `currentColor`, render as templates:

```ts
Image($r('app.media.icon_search'))
  .renderMode(ImageRenderMode.Template)
  .fillColor($r('app.color.text3'));
```

If system bars are customized in `EntryAbility.ets`, keep them transparent or synchronize them with theme tokens where the API allows. Avoid hard-coded black/white bars unless the screen is intentionally immersive.

### ArkTS Migration

- Replace repeated `Color.White`, `Color.Black`, `Color.Grey`, hex strings, and `0xFF...` colors with `$r('app.color.*')`.
- Replace repeated font sizes, gaps, and radii with `$r('app.float.*')`.
- Keep raw constants only for one-off geometry or media overlays; move recurring overlay/scrim/shadow colors into resources.
- Ensure `base` and `dark` resource files contain the same color names.

Verification grep:

```sh
rg -n "#[0-9A-Fa-f]{6,8}|0x[0-9A-Fa-f]{6,8}|Color\\.(White|Black|Grey|Gray)|fontSize\\([0-9]|borderRadius\\([0-9]" entry/src/main/ets
```

## Flutter

If a Flutter app only has inline `ThemeData` or many `const Color(...)` values, add a theme layer:

- `lib/theme/app_colors.dart`: light/dark semantic color sets.
- `lib/theme/app_tokens.dart`: spacing, radius, durations, typography constants.
- `lib/theme/app_theme.dart`: `ThemeData` for light and dark, plus optional `ThemeExtension`.

Minimal pattern:

```dart
class AppSpacing {
  static const xs = 8.0;
  static const md = 16.0;
}

@immutable
class AppColors extends ThemeExtension<AppColors> {
  const AppColors({
    required this.surfaceSoft,
    required this.textMuted,
  });

  final Color surfaceSoft;
  final Color textMuted;

  static const light = AppColors(
    surfaceSoft: Color(0xFFFAFAFA),
    textMuted: Color(0xFF667085),
  );

  static const dark = AppColors(
    surfaceSoft: Color(0xFF15171C),
    textMuted: Color(0xFFC0C4CC),
  );
}
```

Wire it:

```dart
MaterialApp.router(
  theme: AppTheme.light,
  darkTheme: AppTheme.dark,
  themeMode: ThemeMode.system,
)
```

Consume it:

```dart
final colors = Theme.of(context).extension<AppColors>()!;

Container(
  color: colors.surfaceSoft,
  padding: const EdgeInsets.all(AppSpacing.md),
)
```

Avoid keeping `const Color(...)` in widgets except for media-specific colors or temporary third-party constraints.

## Native iOS and Android

For Android, prefer `res/values/colors.xml`, `res/values-night/colors.xml`, dimensions, styles, and Material theme attributes. For iOS/SwiftUI, prefer asset catalog named colors with Any/Dark appearances and semantic `Color("...")` wrappers or theme environment values.

## Cross-Platform Alignment

Keep semantic token names close across platforms even when values differ:

- `primary`, `primary_bg` or `primary-soft`
- `page_bg`, `surface`, `surface2`
- `text`, `text2`, `text3`
- `border`, `divider`
- `success`, `warn`, `danger`, `info`
- `space_xs/md/lg`, `radius_sm/md/lg`, `font_size_sm/md/lg`

This makes web, mini program, and app implementations feel like one product without forcing identical file formats.
