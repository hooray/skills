# React to Vue Mapping

Use this file when the source implementation is React-heavy and you need a reliable Vue interpretation.

## State and derivation

- Convert `useState` into `ref` or `reactive`.
- Convert derived state into `computed` instead of copying values into extra refs.
- Avoid recreating React-style setter chains when Vue derivation is simpler.

## Effects and lifecycle

- Convert `useEffect` into `watch`, `watchEffect`, `onMounted`, and `onUnmounted` based on intent.
- Use `watch` for side effects driven by specific reactive inputs.
- Use `onMounted` plus `nextTick` for DOM-dependent setup.
- Treat `useLayoutEffect` as a sign that measurement, sync DOM reads, or focus timing need extra care.

## Props, events, and two-way state

- Keep data flowing through typed props.
- Convert callback props into `defineEmits` when they represent component events.
- Use `v-model` only for genuine two-way contracts such as open state or form value.
- Prefer explicit `modelValue` and `update:modelValue` when compatibility matters more than syntactic sugar.

## Children and composition

- Convert `children` into default or named slots.
- Convert render props into scoped slots unless a normal prop API is cleaner.
- Convert compound component patterns into slots, shared composables, or `provide/inject`.

## Headless and compound component families

- Preserve the public composition model when the source exports a family such as `Root`, `Input`, `Content`, `Item`, `Portal`, or `Label`.
- Do not collapse a headless multi-part API into one monolithic Vue component unless the source contract is clearly internal-only.
- Convert React slotting or `asChild` patterns into Vue slots or explicit `as`/dynamic-component APIs only when consumers truly need them.
- Preserve controlled and uncontrolled state contracts across the component family.

## Refs and imperative APIs

- Convert DOM refs into template refs.
- Convert `forwardRef` and `useImperativeHandle` into `defineExpose` only when an imperative surface is truly required.
- Do not expose internal methods just because the React source forwarded a ref mechanically.

## Context and hooks

- Convert React context into `provide/inject` when the data is tree-scoped.
- Convert custom hooks into composables.
- Collapse tiny hook wrappers back into the component if extraction adds no value in Vue.

## Module singletons and imperative APIs

- Convert module-level stores, listeners, or event emitters into an explicit module singleton or composable-backed store.
- Preserve imperative helper APIs such as `toast.show()` only when they are part of the public contract, not merely an implementation shortcut.
- Do not bury shared cross-instance behavior inside one mounted component if the source library exposes global behavior.

## Rendering differences

- Convert `className` to `class`.
- Convert `htmlFor` to `for`.
- Keep `aria-*` and `data-*` attributes intact unless the template structure changes.
- Replace JSX-only branching patterns with declarative template structure.

## Portals and layering

- Convert React portals into `Teleport`.
- Re-check stacking context, scroll locking, and outside click behavior after the conversion.

## Lists and identity

- Preserve stable keys.
- Re-check transitions and list reorder behavior because Vue and React patch differently.

## Styling

- Preserve the visual contract, not the original styling tool.
- Replace React-bound CSS-in-JS with the target project's preferred styling approach.
- Inline only tiny style logic; move the rest into maintainable CSS.

## Accessibility

- Preserve role, aria state, labeling, and keyboard behavior.
- Re-check focus management after converting refs, portals, or conditional rendering.
- Preserve the intended interaction model, but fix invalid interactive nesting or broken semantics from the source implementation.

## Package boundaries

- Preserve published exports that users actually import.
- Preserve side-effect CSS imports or provide an explicit Vue-friendly replacement entry.
- Treat `"use client"` markers or browser-only entry modules as compatibility requirements, not incidental source noise.
- Preserve label, form, and hidden-input integration when the source package participates in native form submission.
