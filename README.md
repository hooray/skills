# Skills

**English** | [中文](./README_CN.md)

This repository contains reusable agent skills for AI coding workflows. Skills live under [skills](./skills), with each skill stored in its own folder. The machine-facing workflow lives in `SKILL.md`, while the human-facing introduction and usage notes live in `README.md`.

## Available Skills

| Skill | Summary | Directory |
| --- | --- | --- |
| `replica-to-vue` | Recreate React components, small frontend plugins, and headless component families as idiomatic Vue 3 implementations with dependency auditing and parity review. | [skills/replica-to-vue](./skills/replica-to-vue) |

## Repository Layout

```text
.
├── README.md
├── README_CN.md
└── skills/
    └── replica-to-vue/
        ├── README.md
        ├── README_CN.md
        ├── SKILL.md
        ├── agents/
        └── references/
```

## Install All Skills

Use the `skills` CLI to install every skill from this repository:

```bash
pnpx skills add hooray/skills --skill='*' -g
```

## Usage

If you want details for a specific skill, open that skill's `README.md`.

For example, the documentation for `replica-to-vue` is here: [skills/replica-to-vue/README.md](./skills/replica-to-vue/README.md).

## Notes

- This repository currently contains one skill.
- Each skill may also provide a Chinese companion document named `README_CN.md`.
