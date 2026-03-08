# Semantic Colour Tokens — Design Proposal

## Problem

The Flagsmith frontend has ~420 lines of SCSS variables in `_variables.scss` with 40+ duplicated `-dark` suffixed pairs. Colours are referenced inconsistently — sometimes via SCSS variables, sometimes raw hex. There's no semantic layer that communicates **intent** (e.g. "this is body text" vs "this is `#1a2634`").

## Approach

Add a thin semantic alias layer **using SCSS variables only** — no CSS custom properties, no TS exports. This keeps things within the existing Bootstrap 5.2 tooling and avoids a third abstraction layer.

If Tailwind is adopted later, these aliases migrate directly to `tailwind.config.ts`.

> **Note:** A previous draft on `chore/design-system-audit-6606` used CSS custom properties (`_tokens.scss` + `tokens.ts`). That draft is being replaced by this simpler approach.

## Token Categories

### Text

| Token | Points to | Value | Purpose |
|-------|-----------|-------|---------|
| `$text-standard` | `$body-color` | `#1a2634` | Primary body text |
| `$text-standard-dark` | `$body-color-dark` | `white` | Primary body text (dark mode) |
| `$text-secondary` | `$text-icon-grey` | `#656d7b` | Muted/secondary text |
| `$text-tertiary` | `$text-icon-light-grey` | `rgba(157,164,174,1)` | Placeholder text |
| `$text-inverse` | — | `#ffffff` | Text on dark/branded surfaces |
| `$text-heading` | `$header-color` | `#1e0d26` | Headings and labels |
| `$text-heading-dark` | `$header-color-dark` | `white` | Headings (dark mode) |

### Surface (backgrounds)

| Token | Points to | Value | Purpose |
|-------|-----------|-------|---------|
| `$surface-standard` | `$bg-light100` | `#ffffff` | Primary background |
| `$surface-standard-dark` | `$bg-dark500` | `#101628` | Primary background (dark) |
| `$surface-secondary` | `$bg-light200` | `#fafafb` | Subtle raised surface |
| `$surface-secondary-dark` | `$bg-dark400` | `#15192b` | Subtle raised (dark) |
| `$surface-tertiary` | `$bg-light300` | `#eff1f4` | Stronger contrast surface |
| `$surface-tertiary-dark` | `$bg-dark300` | `#161d30` | Stronger contrast (dark) |
| `$surface-muted` | `$bg-light500` | `#e0e3e9` | Muted/faint surface |
| `$surface-muted-dark` | `$bg-dark200` | `#202839` | Muted (dark) |
| `$surface-panel` | `$panel-bg` | `white` | Panel/card background |
| `$surface-panel-dark` | `$panel-bg-dark` | `#15192b` | Panel (dark) |
| `$surface-input` | `$input-bg` | `#fff` | Input background |
| `$surface-input-dark` | `$input-bg-dark` | `#161d30` | Input (dark) |
| `$surface-modal` | — | `#ffffff` | Modal background |
| `$surface-modal-dark` | `$modal-bg-dark` | `#15192b` | Modal (dark) |

### Icon

| Token | Points to | Value | Purpose |
|-------|-----------|-------|---------|
| `$icon-standard` | `$body-color` | `#1a2634` | Default icon fill |
| `$icon-standard-dark` | `$text-icon-light` | `#ffffff` | Default icon (dark) |
| `$icon-secondary` | `$text-icon-grey` | `#656d7b` | Muted icon |
| `$icon-tertiary` | `$text-icon-light-grey` | `rgba(157,164,174,1)` | Faint icon |
| `$icon-inverse` | — | `#ffffff` | Icon on dark surfaces |

### Stroke (borders)

| Token | Points to | Value | Purpose |
|-------|-----------|-------|---------|
| `$stroke-standard` | `$basic-alpha-16` | `rgba(101,109,123,0.16)` | Default border |
| `$stroke-standard-dark` | `$white-alpha-16` | `rgba(255,255,255,0.16)` | Default border (dark) |
| `$stroke-secondary` | `$basic-alpha-24` | `rgba(101,109,123,0.24)` | Stronger border |
| `$stroke-secondary-dark` | `$white-alpha-24` | `rgba(255,255,255,0.24)` | Stronger border (dark) |
| `$stroke-focus` | `$primary` | `#6837fc` | Focus ring |
| `$stroke-input` | `$input-border-color` | `rgba(101,109,123,0.16)` | Input border |
| `$stroke-input-dark` | `$input-border-color-dark` | `#15192b` | Input border (dark) |

### Feedback

| Token | Points to | Value | Purpose |
|-------|-----------|-------|---------|
| `$feedback-success` | `$success` | `#27ab95` | Success colour |
| `$feedback-success-surface` | `$success-solid-alert` | `rgba(238,248,247)` | Success background |
| `$feedback-success-surface-dark` | `$success-solid-dark-alert` | `rgba(17,32,46)` | Success bg (dark) |
| `$feedback-danger` | `$danger` | `#ef4d56` | Danger colour |
| `$feedback-danger-surface` | `$danger-solid-alert` | `rgba(254,239,241)` | Danger background |
| `$feedback-danger-surface-dark` | `$danger-solid-dark-alert` | `rgba(34,23,40)` | Danger bg (dark) |
| `$feedback-warning` | `$warning` | `#ff9f43` | Warning colour |
| `$feedback-warning-surface` | `$warning-solid-alert` | `rgba(255,248,240)` | Warning background |
| `$feedback-warning-surface-dark` | `$warning-solid-dark-alert` | `rgba(34,31,39)` | Warning bg (dark) |
| `$feedback-info` | `$info` | `#0aaddf` | Info colour |
| `$feedback-info-surface` | `$info-solid-alert` | `rgba(236,249,252)` | Info background |
| `$feedback-info-surface-dark` | `$info-solid-dark-alert` | `rgba(15,32,52)` | Info bg (dark) |

## Implementation

### File: `web/styles/_semantic-tokens.scss` (new)

All aliases above as SCSS variables, with a migration guide comment at the top.

### File: `web/styles/styles.scss`

Add `@import "semantic-tokens";` after `@import "variables";`.

### POC migration: `web/styles/project/_alert.scss`

Replace primitive variables with semantic tokens to demonstrate the pattern:
- `$success-solid-alert` → `$feedback-success-surface`
- `$danger-solid-alert` → `$feedback-danger-surface`
- `$success-solid-dark-alert` → `$feedback-success-surface-dark`
- `$text-icon-grey` → `$text-secondary`
- etc.

## Migration strategy

1. **New code** should use semantic tokens from day one
2. **Existing code** gets migrated when a file is touched for other reasons
3. Once a primitive is fully replaced across the codebase, it can be deprecated in `_variables.scss`
4. The `-dark` suffix convention matches the existing codebase pattern

## What this does NOT do

- No CSS custom properties or TS exports (parked for now)
- No visual changes (pure refactor — aliases resolve to identical values)
- No full codebase migration (just `_alert.scss` as proof of concept)
- No removal of existing variables (backwards compatible)

## Future: Tailwind migration path

If Tailwind is adopted, these semantic names map directly to `theme.extend.colors`:

```js
// tailwind.config.ts
theme: {
  extend: {
    colors: {
      'text-standard': 'var(--text-standard, #1a2634)',
      'surface-standard': 'var(--surface-standard, #ffffff)',
      // ...
    }
  }
}
```

At that point, CSS custom properties would be reintroduced as the bridge between SCSS and Tailwind.
