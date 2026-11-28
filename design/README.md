# Dark instrument — reusable design kit

A self-contained design system extracted from the `web-ui-commentator` extension.
Copy this folder into another extension to reuse the same tokens and rules.

```
design/
  tokens.css   # all design tokens + the bundled face (the source of truth)
  fonts/       # IBM Plex Mono latin subset (400/500/600) + SIL OFL license
  README.md    # this file — the design rules and adoption guide
```

Source of truth: `src/styles/tokens.css` of `web-ui-commentator`, shipped
2026-11-27. Rules below are distilled from its `DESIGN.md` and `docs/REDESIGN.md`.

## 1. Direction

**Dark instrument.** Near-black cool surfaces, one signal colour, precision-tool
feel. The whole system rests on one idea — *a mark is a signal*. Hierarchy comes
from size, weight and colour, not a second typeface or a second accent.

- Near-black neutrals at hue `260`; one signal at hue `88` (amber).
- No second accent, no gradient, no decoration. The signal appears **only** on
  meaningful state: hover outline, active ring, mode-on swipe, focus ring, text
  selection. Never as a background fill or ornament.
- One locally bundled face, IBM Plex Mono, for both UI and data. Offline: no
  remote font, image or script.

## 2. Adopt it

1. Copy this whole `design/` folder into your extension.
2. Import the tokens from every stylesheet that needs them:
   ```css
   @import "tailwindcss";          /* optional — Tailwind v4 only */
   @import "../design/tokens.css";
   ```
3. Set base typography on your document or mount container:
   ```css
   body {
     margin: 0;
     background-color: var(--background);
     color: var(--foreground);
     font-family: var(--font-ui);
     font-size: var(--text-base);
     line-height: 1.6;
   }
   ```
4. Use tokens for every colour and face: `bg-card`, `text-muted-foreground`,
   `border-border`, `font-code`, `rounded-lg`, or plain `var(--token)` in CSS.
   No literal colour or `font-family` outside `tokens.css`.

Tailwind prerequisites: v4.0.1+ (so `@theme` emits `:root, :host`). Without
Tailwind, drop the `@theme inline` and `@custom-variant dark` blocks — the
`:root, :host` token block is all you need.

## 3. Tokens

All values are `oklch(L C H)` unless noted.

### Palette

| Token | Value | Role |
| --- | --- | --- |
| `--background` | `0.17 0.014 260` | canvas |
| `--foreground` | `0.94 0.008 260` | primary text |
| `--card`, `--popover` | `0.21 0.014 260` | raised, opaque surfaces |
| `--card-foreground`, `--popover-foreground` | `0.94 0.008 260` | text on raised surfaces |
| `--primary` | `0.3 0.014 260` | filled buttons, pins |
| `--primary-foreground` | `0.96 0.008 260` | text on filled buttons |
| `--secondary` | `0.27 0.014 260` | quiet fills |
| `--muted` | `0.25 0.012 260` | segmented track |
| `--muted-foreground` | `0.68 0.012 260` | labels, captions |
| `--accent` | `0.32 0.014 260` | selected / active fills |
| `--border` | `0.36 0.014 260` | hairlines |
| `--input` | `0.44 0.014 260` | input border |
| `--ring` | `0.86 0.15 88` | focus ring = the signal |
| `--destructive` | `0.65 0.19 25` | readable red on dark |
| `--marker` | `0.86 0.15 88` | the one signal |
| `--marker-ink` | `0.17 0.02 80` | text on the signal |
| `--paper-2`, `--paper-3` | `0.24`, `0.28` (hue 260) | hover / active fills |
| `--ink-2` | `0.38 0.014 260` | primary-button hover |
| `--shadow-raised` | `0 8px 16px -8px oklch(0 0 0 / 0.6)` | hairline does the work |

Keep hue `260` across neutrals and hue `~88` for the single signal.

### Type

`--font-ui` and `--font-code` both resolve to `"Plex Mono Local"` with a
monospace fallback chain. Files: `fonts/plex-mono-latin-{400,500,600}.woff2`,
latin subset (SIL OFL 1.1, see `fonts/LICENSE.txt`).

Scale, ratio 1.125:

| Token | px | Typical use |
| --- | --- | --- |
| `--text-2xs` | 10 | captions, keycaps |
| `--text-xs` | 11 | selectors, metadata |
| `--text-sm` | 12 | hints, counts, list bodies |
| `--text-base` | 14 | body copy (line-height 1.6) |
| `--text-md` | 15 | emphasized body |
| `--text-lg` | 16 | section titles |
| `--text-xl` | 20 | headings |
| `--text-2xl` | 28 | display |

### Spacing

4 px scale only — do not introduce new spacing values.

`--space-3xs` 2 · `--space-2xs` 4 · `--space-xs` 8 · `--space-sm` 12 ·
`--space-md` 16 · `--space-lg` 24 · `--space-xl` 40 px.

### Radius

One step per nesting level, never a derivation: `--radius-mark` 4 ·
`--radius-inner` 6 · `--radius-control` 8 · `--radius-panel` 10 ·
`--radius-card` 12 px. `--radius-pin` 999 px — circles are the one exception.

### Motion

`--dur-micro` 120 ms, `--dur-short` 160 ms, `--ease-out`
`cubic-bezier(0.2,0,0,1)`. Animate `transform`/`opacity` only. No
`transition: all`; never animate `width`, `height`, `top` or `left`.

## 4. House rules

1. **Token-only styling.** All colours and faces come from tokens; no literal
   colour or `font-family` outside `tokens.css`. No remote assets.
2. **One signal.** The signal colour stays on state only. No second accent, no
   gradient, no decoration.
3. **Opaque surfaces.** Panels are fully opaque with a `--border` hairline so
   they read over any host page. `--shadow-raised` is deliberately subtle — the
   hairline does the work.
4. **4 px spacing only.** No invented spacing values.
5. **Instant focus.** Every interactive element has an instant `:focus-visible`
   ring using `--ring`, a non-colour cue for state (`aria-pressed`, text, icon),
   and a `prefers-reduced-motion: reduce` fallback for every animated surface.
6. **Hit targets.** Icon buttons: 24 px (`icon-xs`) / 32 px (`icon-sm`). A 24 px
   mark sits inside a 32 px hit area.
7. **Styling never changes content behaviour.** No styling pass alters content
   strings, ARIA labels, handlers/props or the data/export schema.
8. **No invented proof.** No fabricated metrics, testimonials or logos.

## 5. Surface rules

### Shadow-root overlay (content script)

- Declare tokens under `:root, :host`. `:root` matches nothing inside a shadow
  root, so a `:root`-only declaration leaves every `var()` undefined.
- `all: initial !important` on the shadow host drops inherited typography — set
  the base face and size on the **mount container**, not on `:host`.
- Chrome ignores `@property` registrations declared in a shadow root and skips
  Tailwind's `@supports` fallback, so var-based utilities (ring, outline,
  translate, border, shadow) collapse. Re-emit Tailwind's fallback defaults in
  an `@layer properties` block for `*, ::before, ::after, ::backdrop`.
- No portal-based UI primitives: a portaled popover escapes the shadow root.
  Use inline pickers and panels.
- The overlay stylesheet is often injected as a `data:text/css` URL. A relative
  `url(...woff2)` will not resolve there — inline the woff2 as a base64 `data:`
  URL in the emitted CSS, or inject a second `@font-face` using
  `chrome.runtime.getURL(...)` with `web_accessible_resources`.
- No `content_scripts[].css` entry in the manifest; inject CSS only through the
  shadow root.

### Normal-document popup

- Same tokens in document scope.
- Fixed width (the source extension uses 320 px) with `html, body {
  overflow-x: clip }` to stop mono text from causing horizontal scroll.

## 6. Retune for another extension

- **Change the signal:** set `--marker` and `--ring` to one hue of your choice
  (keep `--marker-ink` readable on it). Keep the one-signal discipline — the
  colour still only marks state.
- **Change the canvas:** shift the neutral hue in every hue-260 value together;
  keep the lightness ladder so contrast order survives.
- **Change the face:** replace the three woff2 files and the `@font-face`
  declarations, point `--font-ui`/`--font-code` at the new family. Keep one face
  in two roles.
- Keep token **names** when retuning values, so callers and utilities do not
  break.
