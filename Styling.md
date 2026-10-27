> Tailwind v4 configured in CSS, design tokens, the `ui/new` primitives, and the conventions the
> codebase follows. **Status: current.**

## Setup

There is **no `tailwind.config.js`**. Tailwind v4 is configured in CSS:

```
src/app.css                 @import 'tailwindcss'; @theme tokens; custom utilities
postcss.config.js           @tailwindcss/postcss
src/styles/*.css            @reference "../app.css" + @apply for complex components
components.json             shadcn metadata (stale alias — see below)
```

`app.css` is imported once in `App.tsx`. `schedule.css` and `exchange.css` are imported by the
components that need them and use `@reference` so `@apply` can see the theme.

## Design tokens

Tokens live in the `@theme` block. The important ones:

| Token | Value / role |
| --- | --- |
| `--color-primary` | `#b33636` — NIAEFEUP red |
| `--color-secondary` | `#0c4a6e` |
| `--color-tertiary` | `#357672` |
| `--color-background`, `--color-foreground`, `--color-border`, `--color-ring` | theme-aware via `light-dark()` |
| `--color-error`, `--color-warning`, `--color-success`, `--color-info` | semantic states |
| `--color-schedule-t`, `-tp`, `-pl`, `-ot`, `-s`, `-p`, `-tc`, `-o`, `-lunch` | lesson-type colors |
| `--radius-*` | radius scale derived from `--radius` |
| `--font-prose`, `--font-headings`, `--font-mono` | Inter, Montserrat, Fira Code |

Other details:

- **Radius is a dial.** `--radius` (default `0.125rem`) feeds every `--radius-*` token; in browsers
  that support `corner-shape`, `--radius-bump` compensates so squircles look rounder.
- **Corner shape** is `squircle` by default, with `.rounded-full` forced back to `round`.
- **Shadows** are redefined in `@theme`, with `--shadow-*: initial` clearing Tailwind's defaults.
- **Easings** (`--ease-emphasized-accelerate/decelerate`) and keyframes (`wiggle`, `shine`,
  `spinner-dot`, `spinner-bar`) are tokens too.

Use the token classes (`bg-primary`, `text-foreground`, `border-border`, `bg-schedule-tp`) rather than
raw hex values, so theming and opacity variants keep working.

## Dark mode

The variant is wired in CSS:

```css
@variant dark {
  &:where([data-theme='dark'], [data-theme='dark'] *) { @slot; }
}
```

Components still carry `dark:` classes, but **dark mode is currently disabled**:
`useDarkMode` always removes `data-theme`, and the header toggle is commented out. Treat dark styles as
dormant, not active.

## `cn()` and variants

`src/lib/utils.ts`:

```ts
import { defineConfig } from 'cva'
import { twMerge } from 'tailwind-merge'

export const { cva, cx: cn, compose } = defineConfig({
  hooks: { onComplete: (className) => twMerge(className) },
})
```

- **`cn(...)`** merges conditional classes and resolves Tailwind conflicts (last wins). Use it for
  conditionals and for accepting a `className` prop.
- **`cva({...})`** defines variants (`variant`, `size`, `square`, …). `Button` is the reference.
- **`classnames`** is still used in older components (`Layout`, `Schedule`). It does **not** merge
  Tailwind conflicts; prefer `cn` in new code.
- **Never hand-merge** Tailwind classes (`'p-2 ' + (big ? 'p-4' : '')`); pass both to `cn`.

## UI primitives

| Directory | Status |
| --- | --- |
| `components/ui/new/` | **Current** primitives: `button`, `dialog`, `popover`, `tabs`, `tooltip`, `checkbox`, `toast`, … |
| `components/ui/` | Older shadcn-style set, still imported in places |
| `components/svgs/` | Inline illustrations/icons |

The primitives wrap **Radix UI** (dialog, popover, tabs, checkbox, tooltip, toast, …) and
**Headless UI** (`Popover`, `Transition`, `Menu` in the header). They are local components, not a
runtime dependency on a component library's styling.

`components.json` points `utils` at `src/utils`, but `cn` actually lives in `src/lib/utils.ts`. The
shadcn CLI config is stale; edit primitives by hand or update the alias first.

## Layout and responsiveness

- Breakpoints are Tailwind defaults (`sm`, `md`, `lg`, `xl`, `2xl`).
- The page shell uses `min-h-screen flex flex-col`; the planner/exchange panes use the custom
  `min-h-adjusted` utility (`100vh − header − footer`).
- JS-side decisions (desktop vs mobile planner, sidebar) use `useMediaQuery`, but layout is primarily
  CSS.
- `Schedule` renders a desktop grid (`hidden lg:flex`) and a separate mobile layout; both live in the
  same component.

## Schedule and exchange CSS

`styles/schedule.css` and `styles/exchange.css` are the exception to “Tailwind only”:

- they use `@reference "../app.css"` so `@apply` resolves theme tokens;
- the schedule grid is absolutely positioned: six columns at `1/6` width, lesson boxes positioned by
  day/start/duration;
- `styles/safelist.txt` exists but nothing imports it. Dynamic class names should be written as
  complete literal strings in source, or added to the safelist if that changes.

## Icons and media

- **lucide-react** — most UI icons (`Plus`, `Trash`, `Dices`, `ChevronDown`, …).
- **@heroicons/react** — older outline/solid icons (`ShieldExclamationIcon`, `FaceFrownIcon`).
- **Inline SVGs** — `components/svgs/` for custom illustrations.
- **Images/fonts** — logos and mock avatars in `src/images/`; Inter/Montserrat loaded from Google
  Fonts in `index.html`.

## Conventions

| Situation | Do |
| --- | --- |
| Conditional classes | `cn('base', active && 'bg-primary')` |
| Component variants | `cva` + `VariantProps`, as `Button` does |
| Accepting a `className` prop | `cn('defaults', className)` last |
| Theme color | Token class (`bg-primary`, `text-foreground`) |
| One-off size/spacing | Tailwind arbitrary value (`h-[85vh]`) |
| Complex geometry (schedule, animations) | A CSS file with `@reference`/`@apply` |
| Reduced motion | `motion-reduce:transition-none` (see `Dialog`) |

## Adding a style

1. Use an existing token; add a token to `@theme` only if it is genuinely shared.
2. Prefer a utility in the component. Reach for `styles/*.css` only for geometry or keyframes that
   utilities cannot express cleanly.
3. Put conditional classes through `cn`; do not concatenate.
4. If the class name is built dynamically (`bg-schedule-${type}`), write the full class somewhere
   statically or the Tailwind scanner will miss it.
5. Check both light and the (currently dormant) dark styles if you add a surface.
6. Verify mobile: the planner and exchange use different layouts below `lg`.

## Pitfalls

- **Dark mode is off.** Adding `dark:` styles is fine, but they will not render today.
- **No Tailwind config file.** Utilities and variants come from `@theme`/`@utility` in `app.css`.
- **`classnames` does not merge.** Use `cn` when two classes can conflict.
- **`components.json` points at the wrong utils path**; `cn` is in `src/lib/utils.ts`.
- **Dynamic class names are not detected** unless a full literal appears in source.
- **`@apply` in a standalone CSS file needs `@reference`**, or the build fails.
- **`safelist.txt` is unused.** Do not assume it is applied.
- **Squircles change the perceived radius**; use the radius tokens rather than raw `rounded-*`
  values when matching designs.

## See also

- [Frontend architecture](Frontend-Architecture) — where `app.css` is imported
- [Frontend directory tour](Frontend-Diretory-Tour) — component locations
- [Planner](Planner) — the schedule grid and lesson colors
- [Exchange](Exchange) — the exchange-specific styles

---

*Last verified: 2026-10-27*
