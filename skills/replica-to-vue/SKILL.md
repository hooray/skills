---
name: replica-to-vue
description: Replicate or port an existing UI component, hook-driven widget, or small frontend plugin into idiomatic Vue 3 from a GitHub repository, package source, demo, or pasted code. Use when Codex needs to rebuild a React-first or framework-specific open-source component in Vue 3, audit upstream dependencies for Vue-compatible replacements, preserve behavior/styles/accessibility, or explain what cannot be ported safely.
---

# Replica to Vue Workflow

Use this skill to rebuild behavior, not to translate syntax line by line.

Default stance:

- Preserve user-visible behavior and styling intent first.
- Keep the public API close when it still feels natural in Vue.
- Prefer Vue-native patterns when React patterns do not map cleanly.
- Warn about licensing, missing inputs, and parity gaps instead of guessing.
- Use Vue 3 Composition API with `<script setup lang="ts">` unless the target project clearly requires something else.

Load these references when needed:

- Use [react-to-vue-mapping](references/react-to-vue-mapping.md) for concept conversion.
- Use [dependency-audit](references/dependency-audit.md) before deciding what to keep, replace, or reimplement.
- Use [parity-checklist](references/parity-checklist.md) before finishing.

If the `vue-best-practices` skill is available, apply it before implementation.

## 1. Collect the real source of truth

Gather the smallest complete set of artifacts that define behavior:

- published exports, entry modules, and side-effect style files
- package entry points and `package.json`
- component source files
- internal workspace packages and shared utilities the package depends on
- styles, tokens, and assets
- demos, stories, examples, or screenshots
- tests that reveal interaction rules
- README usage snippets and prop docs

Treat demos, tests, and docs as behavioral spec. Do not assume the source component file alone is sufficient.

If the input is a repository link:

- Find the actual package or subfolder that contains the component.
- Detect monorepos before reading unrelated packages.
- Identify framework and runtime assumptions early.
- Check for `"use client"` markers, CSS side-effect imports, and package export maps.
- Expand `workspace:*`, local shared packages, and transitive primitives that shape runtime behavior.

If the input is only a snippet:

- Check whether styles, helper utilities, assets, and usage examples are missing.
- Continue only when behavior can be inferred with reasonable confidence.
- Otherwise ask for the missing files or state exactly what will be approximated.

## 2. Triage scope and risk

Classify the port before coding.

Low risk:

- mostly presentational components
- local state only
- simple CSS transitions
- no portals, no DOM measurement, no advanced keyboard support

Medium risk:

- popovers, dialogs, menus, tabs, tooltips
- async state, focus management, outside click handling
- measurements, observers, or layout-driven animation
- component families split across several files
- imperative APIs backed by timers, shared state, or event emitters
- headless compound APIs with `Root`/`Trigger`/`Content`-style subcomponents

High risk:

- editors, drag and drop, canvas/webgl
- virtualization
- deep imperative DOM control
- framework-bound features such as Next.js-only or React Server Component behavior
- source packages built around React-only primitives with no reasonable replacement
- package-level APIs that depend on React rendering semantics across multiple mounted instances
- monorepo packages that rely on a broad internal React-only shared layer

For high-risk ports, prefer a staged plan:

1. define the minimum viable parity target
2. isolate risky dependencies and patterns
3. port behavior in slices instead of promising full parity upfront

## 3. Audit dependencies before implementation

Inspect direct imports, `dependencies`, `peerDependencies`, and helper files.
Audit internal shared packages and transitive dependencies when the source lives in a monorepo or workspace.

For each upstream dependency, decide one of four actions:

- keep it because it is framework-agnostic
- replace it with a Vue-native or framework-agnostic alternative
- reimplement the narrow subset locally
- flag it as a blocker when it is too React-coupled

Default policy:

- prefer fewer dependencies
- prefer Vue or framework-agnostic libraries over React wrappers
- prefer local reimplementation over pulling in a large replacement for a tiny feature
- do not keep React runtime dependencies in the Vue result

Always check and report:

- license or attribution concerns
- SSR and hydration assumptions
- browser APIs and polyfill needs
- styling/runtime requirements that the target project may not have

Use [dependency-audit](references/dependency-audit.md) to classify each dependency.

## 4. Build a Vue-first migration plan

Define the output shape before editing code:

- identify whether the result should be a single SFC, several SFCs, composables, utilities, or style files
- identify whether the source is really a component port or a package/library port
- identify whether the source is a headless compound component family that should stay split into coordinated exports
- list the state model, props, emits, slots, and exposed methods
- list public exports that must exist in the Vue result, including CSS entry points or helper functions
- list controlled and uncontrolled state contracts, form behavior, and hidden-value submission behavior when present
- note which React concepts will become slots, emits, composables, `Teleport`, or `provide/inject`
- record intentional API deviations required to make the result idiomatic in Vue

Use [react-to-vue-mapping](references/react-to-vue-mapping.md) instead of copying React patterns mechanically.

Default conversion rules:

- `children` becomes slots
- render props become scoped slots unless a simpler prop contract is better
- hooks become composables or local reactive logic
- context becomes `provide/inject` or shared composables
- module-level singleton state becomes an explicit Vue store/composable-backed module, not hidden component local state
- imperative refs become template refs plus `defineExpose` only when necessary
- callback props become emitted events unless the target API is intentionally function-driven

## 5. Implement with Vue conventions, not React leftovers

During implementation:

- keep source state minimal and derive the rest with `computed`
- use watchers only for real side effects
- split logic-heavy behavior into composables when it improves clarity
- keep view components focused and avoid one-file mega ports
- preserve package-level entry behavior when the source exports an imperative API in addition to UI
- preserve compound export architecture when consumers compose multiple named subcomponents together
- follow the target project's existing style system; if none exists, choose the lightest stable option instead of introducing CSS-in-JS
- replace React-only class composition, slotting, or ref patterns with plain Vue constructs
- preserve intended UX, but fix invalid DOM nesting, broken aria semantics, or React-only markup workarounds instead of copying them literally

Do not claim one-to-one parity when the source depends on behavior you did not port.

If a source feature cannot be replicated safely, stop and report:

- what is blocked
- why it is blocked
- whether a reduced-scope port is still viable

## 6. Verify parity against behavior, not intuition

Before finishing, compare the Vue result with the source material:

- rendered structure and visual states
- default, hover, active, disabled, loading, and error states
- keyboard and pointer interactions
- focus order, focus trap, dismissal, and restore behavior
- layering, portals, scrolling, and positioning behavior
- emitted events, exposed methods, and slot coverage
- public package surface such as imperative helpers, exported types, and stylesheet entry points
- form semantics such as labels, hidden inputs, submission values, and controlled/uncontrolled behavior
- SSR or client-only assumptions

If the source has demos or tests, use them as the comparison baseline.

If verification is partial, say so explicitly and mark the gaps.

Use [parity-checklist](references/parity-checklist.md) as the final review list.

## 7. Deliver a complete handoff

Finish with a concise migration summary that includes:

- what was ported
- dependency decisions and replacements
- intentional API deviations
- package-surface differences such as renamed exports, style entry changes, or client-only boundaries
- unverified or approximate behavior
- license or usage caveats

If the port is unsafe or underspecified, deliver the blockers and the next missing inputs instead of fabricating the result.
