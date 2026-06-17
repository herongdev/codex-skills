# Contributing

Thanks for improving this skill collection.

## Skill Guidelines

- Keep each skill focused on one repeatable job.
- Put trigger wording in `SKILL.md` frontmatter `description`, because that is what Codex uses before loading the skill body.
- Keep `SKILL.md` short enough to load comfortably. Move platform-specific or long details into `references/`.
- Do not add README files inside individual skill folders. The skill folder should contain only files the agent needs.
- Prefer examples, workflows, and verification checklists over broad theory.
- Preserve existing naming and style conventions when updating a skill.

## Validation

Before opening a pull request, validate changed skills with the Codex skill validator if available:

```sh
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/theme-tokenization
```

If you do not have that validator, at minimum check that every changed skill has:

- a `SKILL.md` file;
- YAML frontmatter with only `name` and `description`;
- a folder name that matches the skill name;
- working relative links to any reference files.

## Style

- Write skill instructions in imperative form.
- Prefer plain English for broad reuse.
- Add Chinese examples only when the skill targets Chinese platform ecosystems such as WeChat mini programs or HarmonyOS.
- Avoid project-private names, secrets, screenshots, or business data.

## New Skills

Add new Codex skills under `skills/<skill-name>/`. Use lowercase letters, digits, and hyphens in skill names.

Add example prompts under `examples/<skill-name>/` when they help users understand when to use the skill.
