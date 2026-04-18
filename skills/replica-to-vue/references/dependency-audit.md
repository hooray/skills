# Dependency Audit

Run this audit before implementation whenever the source depends on external packages.
If the source lives in a monorepo, treat internal workspace packages as first-class dependencies too.

## Goal

Decide whether each dependency should be kept, replaced, locally reimplemented, or treated as a blocker.

## Audit steps

1. Inspect `package.json`, lockfiles, direct imports, and helper wrappers.
2. Expand internal workspace packages or local shared layers that the package imports.
3. Separate runtime dependencies from dev-only tooling.
4. Mark each runtime dependency with one action:
   - keep
   - replace
   - local subset reimplementation
   - blocker
5. Record why that action was chosen.

## Keep

Keep a dependency when all of these are true:

- it is framework-agnostic
- it solves a real problem not worth reimplementing
- it does not drag in React runtime assumptions
- its license and browser/runtime constraints fit the target project

Typical keep candidates:

- date, math, string, color, schema, utility, positioning, or parsing libraries
- browser API wrappers that do not depend on React render lifecycle

## Replace

Replace a dependency when the source package is tied to React component or hook patterns.

Typical replace candidates:

- React headless UI libraries
- React animation wrappers
- CSS-in-JS libraries coupled to React runtime
- packages exporting React elements, hooks, providers, or ref helpers
- framework-specific bindings when the same engine also ships a Vue entry point or sibling package

Prefer replacements in this order:

1. existing dependency already used by the target project
2. Vue-native alternative
3. framework-agnostic primitive

## Local subset reimplementation

Reimplement a dependency locally when:

- the source only uses a small fragment of it
- the replacement would add disproportionate weight
- the logic is straightforward enough to own

Examples:

- tiny class merging helpers
- simple keyboard maps
- small geometry or range helpers

## Blocker

Treat a dependency as a blocker when:

- the feature depends on React reconciliation or context behavior in a deep way
- the package is tightly bound to Next.js, React Server Components, or React DOM internals
- the dependency carries license risk that must be reviewed first
- there is no safe replacement and no realistic minimal rewrite
- a workspace-internal shared layer is broad enough that porting one package really implies porting a whole React utility stack

## Report format

Summarize the audit in a compact table or bullet list containing:

- dependency name
- role in the source plugin
- chosen action
- replacement or fallback plan
- risk note

## License and runtime checks

Always mention:

- license type or missing license
- required browser APIs
- SSR or hydration constraints
- CSS or asset pipeline assumptions
