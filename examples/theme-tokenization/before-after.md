# Theme Tokenization Before/After

These examples are intentionally small. They show the kind of transformation the skill should guide Codex to make in real projects.

## Web CSS

Before:

```css
.card {
  background: #ffffff;
  color: #17211c;
  border: 1px solid #d8eadf;
  border-radius: 8px;
  box-shadow: 0 12px 36px rgba(18, 38, 28, 0.055);
}
```

After:

```css
.card {
  background: var(--app-surface);
  color: var(--app-text);
  border: 1px solid var(--app-border);
  border-radius: var(--app-radius-lg);
  box-shadow: var(--app-shadow-card);
}
```

## WeChat Mini Program

Before:

```css
.place-card {
  background: #fff;
  color: rgba(0, 0, 0, 0.9);
  border: 1rpx solid rgba(0, 0, 0, 0.06);
  border-radius: 18rpx;
  padding: 24rpx;
}
```

After:

```css
.place-card {
  background: var(--app-bg-container);
  color: var(--app-text-primary);
  border: 1rpx solid var(--app-border-subtle);
  border-radius: var(--app-card-radius);
  padding: var(--app-space-2xl);
}
```

## HarmonyOS ArkTS

Before:

```ts
Text(title)
  .fontSize(16)
  .fontColor('#1F2329');

Column()
  .backgroundColor('#FFFFFF')
  .borderRadius(12);
```

After:

```ts
Text(title)
  .fontSize($r('app.float.font_size_md'))
  .fontColor($r('app.color.text'));

Column()
  .backgroundColor($r('app.color.surface'))
  .borderRadius($r('app.float.radius_md'));
```

## Flutter

Before:

```dart
Container(
  color: const Color(0xFFFFFFFF),
  padding: const EdgeInsets.all(16),
  child: Text(
    title,
    style: const TextStyle(color: Color(0xFF1F2329), fontSize: 16),
  ),
)
```

After:

```dart
final colors = Theme.of(context).extension<AppColors>()!;

Container(
  color: colors.surface,
  padding: const EdgeInsets.all(AppSpacing.md),
  child: Text(
    title,
    style: Theme.of(context).textTheme.bodyMedium?.copyWith(
      color: colors.text,
    ),
  ),
)
```
