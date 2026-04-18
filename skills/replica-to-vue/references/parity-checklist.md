# Parity Checklist

Use this list before claiming the Vue port is complete.

## Behavior

- Match the source component's visible states.
- Match default values and uncontrolled behavior.
- Match controlled behavior and external state synchronization when the source supports it.
- Match edge cases documented in README, demos, or tests.

## Interaction

- Verify pointer interactions such as click, hover, drag, or outside click.
- Verify keyboard interactions such as tab order, escape, arrows, enter, and space where relevant.
- Verify focus entry, focus trap, focus restore, and blur handling where relevant.

## Structure and API

- Verify props and defaults.
- Verify emitted events and payload shape.
- Verify slots or composition surface replacing `children` or render props.
- Verify any exposed imperative API only includes what is still needed.
- Verify exported helpers, types, and stylesheet entry points when the source is a library rather than a single component.
- Verify multi-part exports such as `Root`, `Input`, `Content`, `Item`, `Portal`, or `Label` still compose coherently.
- Verify controlled and uncontrolled state flows still behave the same.

## Visual parity

- Verify layout, spacing, and sizing.
- Verify transitions and reduced-motion behavior if present.
- Verify layering, stacking, and portal behavior.
- Verify icons, assets, and tokens are present or intentionally substituted.

## Accessibility

- Verify roles, labels, and aria state.
- Verify disabled and loading semantics.
- Verify screen-reader-relevant text or hidden labels if the source uses them.
- Preserve the intended UX while correcting invalid interactive markup from the source when needed.
- Verify label association, described-by relationships, and form participation when the source integrates with forms.

## Runtime and integration

- Verify browser-only code is guarded when SSR is relevant.
- Verify measurements, observers, and cleanup logic.
- Verify the dependency replacement decisions did not change behavior unexpectedly.
- Verify client-only entry boundaries and side-effect style loading behavior.
- Verify internal shared-layer replacements did not silently drop behavior inherited from workspace packages.

## Evidence

Base the review on actual source evidence:

- README usage
- demos or stories
- tests
- screenshots or videos when code evidence is incomplete

Mark each important area as one of:

- verified
- approximated
- unverified

Do not collapse these labels into a vague overall statement.
