# Codex Skills

[简体中文](./README.zh-CN.md)

Practical Codex skills for building and refactoring real cross-platform products.

This repository starts with `theme-tokenization`, a Codex skill for turning scattered UI styling into design tokens with light/dark theme support across web apps, WeChat mini programs, HarmonyOS ArkTS, Flutter, and similar app surfaces.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [`theme-tokenization`](./skills/theme-tokenization/SKILL.md) | Adds or refactors light/dark themes and design-token based styling for Web, Mini Program, HarmonyOS ArkTS, Flutter, and native app projects. | Ready |

## Why This Exists

Many projects implement dark mode and design tokens in one stack only. Real products are messier: a Next.js website, a WeChat mini program, a HarmonyOS app, and maybe a Flutter client all need to feel like the same product.

`theme-tokenization` gives Codex a repeatable workflow for:

- discovering existing theme and style conventions before editing;
- defining semantic tokens for color, type, spacing, radius, and shadows;
- wiring light/dark theme support into platform-specific shells;
- mapping Tailwind, Ant Design, TDesign, ArkTS resources, and Flutter `ThemeData` to app tokens;
- migrating hard-coded styles out of page and component code.

## Install

Copy a skill into your Codex skills directory:

```sh
cp -R skills/theme-tokenization "${CODEX_HOME:-$HOME/.codex}/skills/"
```

For local development, you can symlink it instead:

```sh
ln -s "$PWD/skills/theme-tokenization" "${CODEX_HOME:-$HOME/.codex}/skills/theme-tokenization"
```

Restart Codex or start a new thread if the skill does not appear immediately.

## Example Prompts

```txt
Use $theme-tokenization to add design tokens and light/dark theme support to this Next.js app.
```

```txt
Use $theme-tokenization to make this WeChat mini program support dark mode with app.json, theme.json, app.wxss, and TDesign variables.
```

```txt
Use $theme-tokenization to move the hard-coded ArkTS colors into HarmonyOS base/dark resource tokens.
```

More examples live in [`examples/theme-tokenization/prompts.md`](./examples/theme-tokenization/prompts.md).

## Repository Layout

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

Each folder under `skills/` is intended to be copied directly into `~/.codex/skills/`.

## Roadmap

- Add more production-tested Codex skills.
- Add screenshots or short clips showing before/after theme migrations.
- Add small fixture projects for smoke-testing skills.
- Add companion Claude Code skills in a separate sibling repository or directory.

## Contributing

Contributions are welcome. Keep skills concise, focused, and easy for another agent to use. See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

MIT
