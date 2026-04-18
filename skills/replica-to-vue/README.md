# replica-to-vue

**English** | [中文](./README_CN.md)

`replica-to-vue` is a reusable skill for AI coding agents that recreate existing React components, small frontend plugins, and headless component families as idiomatic Vue 3 implementations. The goal is not to translate React syntax line by line. The goal is to rebuild the behavior, API intent, and integration surface in a way that fits Vue 3.

## Good Fit

This skill is a strong fit when you need to:

- port a component or package from a GitHub repository
- port a package inside a monorepo, not just a top-level app
- convert a pasted React snippet into a Vue 3 implementation
- audit third-party dependencies before porting
- preserve a compound API such as `Root`, `Content`, `Item`, `Portal`, or `Label`
- retain package-level exports, helper APIs, and parity notes

## What It Does

By default, this skill will:

- collect the real behavior spec from source, README, demos, tests, and exports
- audit `dependencies`, `peerDependencies`, `workspace:*`, and internal shared layers
- determine whether the source is a single component, a component family, or a package-level library
- map React-specific patterns to Vue 3 conventions
- verify behavior, styling, accessibility, form semantics, and export-surface parity before handoff

## Default Priorities

This skill prefers:

- user-visible behavior over implementation similarity
- visual intent over tool-by-tool fidelity
- Vue-native patterns over React leftovers
- minimal dependencies over large framework-bound replacements

This skill does not try to preserve:

- React runtime dependencies in the final Vue result
- React-only implementation details with no value in Vue
- meaningless line-by-line translations

## Install This Skill

Install this specific skill with:

```bash
pnpx skills add hooray/skills --skill='replica-to-vue' -g
```

## How to Use

If your agent runtime supports explicit skill invocation, call the skill with `$replica-to-vue`, then provide a repository URL, package path, or code snippet. Otherwise, reference the skill by name or path using your platform's normal skill-loading mechanism.

Example 1: port from a GitHub repository

```text
Use $replica-to-vue to recreate the component at https://github.com/owner/repo as an idiomatic Vue 3 implementation.
```

Example 2: port from a monorepo package

```text
Use $replica-to-vue to port https://github.com/owner/repo/tree/main/packages/mention to Vue 3 and keep the compound API structure.
```

Example 3: port from a code snippet

```text
Use $replica-to-vue to convert this React component to Vue 3, audit its dependencies, and note any parity gaps.
```

## Recommended Inputs

The output is much better when you provide some of the following:

- a GitHub repository URL or a direct subdirectory URL
- `package.json`, entry exports, and style files
- README, demos, Storybook, screenshots, or recordings
- tests
- any API shape you want to preserve

## Default Migration Strategy

This skill usually follows these rules:

- preserve behavior and visual outcome first
- use Vue 3 Composition API and `<script setup lang="ts">` by default
- replace React-specific patterns with Vue-native equivalents
- reduce dependency count where possible
- report license, SSR, browser API, semantic, and high-risk migration issues explicitly

Common pattern mappings:

- `children` -> slots
- render props -> scoped slots
- hooks -> composables
- context -> `provide/inject`
- imperative refs -> template refs + `defineExpose`
- callback props -> `emits`

## Files in This Skill

- [SKILL.md](./SKILL.md): the machine-facing workflow used by the skill runtime or agent
- [references/react-to-vue-mapping.md](./references/react-to-vue-mapping.md): React-to-Vue pattern mapping guidance
- [references/dependency-audit.md](./references/dependency-audit.md): dependency review and replacement rules
- [references/parity-checklist.md](./references/parity-checklist.md): final parity checklist before delivery
- [agents/openai.yaml](./agents/openai.yaml): UI metadata and default prompt

## Boundaries

This skill is a good fit for:

- small to medium UI components
- toast, popover, menu, mention, autocomplete, and similar interactive primitives
- plugins with moderate animation, positioning, or utility dependencies

This skill treats the following as high-risk and may reduce scope or request more input:

- editors, drag and drop, canvas, webgl, or virtualization
- packages deeply tied to React internals or a broad React-only shared layer
- incomplete source material that does not define behavior reliably

## Expected Output

A successful run should usually produce:

- a Vue 3 component or component-family implementation plan
- dependency decisions and replacement notes
- intentional API differences
- a clear list of verified, approximated, and unverified behavior
