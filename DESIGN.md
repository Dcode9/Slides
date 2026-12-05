# Design System: D'Slides (D'Verse Presentations)

Single source of truth for **D'Slides** (`https://slides.d-verse.in`), the interactive HTML5 presentation portal and slide deck collection by Dhairya Shah. Synthesized across all 10 design skill frameworks: `frontend-slides`, `hallmark`, `taste-skill`, `ui-ux-pro-max-skill`, `jakubkrehel/skills` (`better-*`), `diagram-design`, `archify`, `scroll-world`, `ai-website-cloner-template`, and Google Stitch `taste-design`.

## 1. Visual Theme and Atmosphere

- **Portal Atmosphere:** Editorial Archival Folio on warm stone paper. Restraint, clear typographic hierarchy, asymmetric grid cadence, and immediate scannability at `1280 x 800` without hiding the catalogue behind a collapsed toggle.
- **Density:** Balanced editorial (portal: `5/10`; speaking decks: `4/10` low-density visual breathing room; reading/study decks: `6/10` structured grids and diagrams).
- **Variance:** Offset asymmetric (`7/10`). Featured lead deck paired with an asymmetric catalogue grid rather than a generic 3-equal-column card row.
- **Motion:** Restrained purposeful transitions (`5/10`). Fast state feedback (`150ms`), smooth slide reveals (`350ms`–`500ms` with `cubic-bezier(0.2, 0, 0, 1)`), press scale (`0.96` on `:not(:disabled):active`), and complete `prefers-reduced-motion: reduce` fallbacks.

## 2. Three-Layer Token Architecture

Every color and font family is declared inside `:root` and referenced via semantic variables. No raw hex/rgb literals or `font-family` strings appear past the token block.

### Portal Palette (Warm Paper Folio)

| Token | Value | Functional Role |
|---|---|---|
| `--bg-canvas` | `#f5f2eb` | Primary warm stone paper background |
| `--bg-surface` | `#fbf9f5` | Elevated deck card and surface fill |
| `--bg-subtle` | `#ebe6dc` | Secondary panel fill and hover wash |
| `--ink-primary` | `#181715` | Primary display and body ink (never pure `#000000`) |
| `--ink-secondary` | `#534f49` | Supporting descriptions and metadata (WCAG AA >= 4.5:1) |
| `--ink-muted` | `#6e6961` | Subtle counters and footer notes |
| `--accent` | `#b8421e` | Single calibrated terracotta-vermilion accent (saturation < 80%) |
| `--accent-hover` | `#9a3517` | Accent hover and active fill |
| `--accent-tint` | `#f4e4de` | Soft accent surface wash for active indicators |
| `--ink-on-accent` | `#fbf9f5` | High-contrast label ink on accent fills |
| `--border-hairline` | `#dcd6ca` | 1px structural borders and dividers |
| `--border-strong` | `#bfb7a8` | Interactive hover/active border |
| `--focus-ring` | `#b8421e` | Instant 2px `:focus-visible` outline (>= 3:1 contrast) |

### Deck-Specific Calibrated Palettes (Anti-Convergence)

Each presentation deck commits to a context-matched palette with zero purple-to-blue gradients and zero pure black (`#000000`) or pure white (`#ffffff`):

- **`/english-x-sigma` (Glimpses of India):** Handcrafted Foxglove Hollow paper-cut diorama (cream `#f3e8d2`, sage `#9bb89b`, moss `#5f7f5b`, teal `#274e52`, terracotta `#c8642d`, with dedicated night diorama mode).
- **`/sciencev2` & `/science` (Improvement in Food Resources):** Dark Botanical Herbarium (`#111512` obsidian-forest canvas, `#19201b` surface, `#f2ede4` parchment ink, `#d49a38` honey-ochre accent, `#6d9e74` botanical sage).
- **`/smvs` (World Cup 2026):** Bold Signal Matchday (`#121518` pitch-night charcoal, `#1a1f24` surface, `#f4f2ec` chalk ink, `#229e68` turf emerald accent, `#d89d2b` trophy gold).
- **`/yoga` (Entrepreneurial Skills):** Vintage Editorial Paper (`#f5f1e8` warm folio paper, `#fbf9f4` card surface, `#191714` espresso ink, `#c24d26` burnt terracotta accent).
- **`/frenchv2` (Nos Loisirs):** Atelier Notebook Tabs (`#23211f` studio desk backdrop, `#f8f5ec` cream notebook sheet, `#1b1917` editorial ink, `#b5333f` crimson-rose accent, muted pastel section tabs).
- **`/french` (Les Temps et La Conjugaison):** Editorial Grammar Blueprint (`#15181c` slate-ink canvas, `#1d2228` card surface, `#f3efe6` warm ivory ink, `#d97736` copper-ochre accent).

## 3. Typography Rules

- **Display / Headings:** `Fraunces` (editorial optical serif), `Archivo Black` (matchday sports), or `Bodoni Moda` (French atelier). Tight tracking (`-0.02em`), line-height `1.08`–`1.2`, `text-wrap: balance`, `overflow-wrap: break-word`.
- **Body / Interface:** `DM Sans` or `Work Sans`. Minimum `16px` (`1rem`) on portal body, relaxed `1.5`–`1.6` unitless line-height, `65ch` max measure, `text-wrap: pretty`.
- **Monospace / Counters:** `IBM Plex Mono` strictly for slide counters, keyboard hints, and structured numeric tables with `font-variant-numeric: tabular-nums`.
- **Banned Typefaces:** `Inter`, `Roboto`, `Arial`, generic system display stacks, generic serifs (`Times New Roman`, `Georgia`), and blanket `JetBrains Mono`.
- **Label Discipline:** Sentence case, untracked, body face one step smaller. No uppercase tracked eyebrow badges or middle-dot-joined metadata strings.

## 4. Fixed 16:9 Stage Contract (`frontend-slides`)

Every presentation deck enforces the non-negotiable fixed `1920 x 1080` stage architecture from `viewport-base.css`:

1. `.deck-viewport` locks the browser window (`position: fixed; inset: 0; overflow: hidden`).
2. `.deck-stage` is authored at `width: 1920px; height: 1080px; transform-origin: 0 0;` and scaled uniformly via JS (`Math.min(vw / 1920, vh / 1080)`) and centered with `translate(x, y) scale(s)`.
3. `.slide` elements stack inside `.deck-stage` at `1920 x 1080` and switch visibility strictly via `.active` / `.visible` (`visibility`, `opacity`, `pointer-events`) rather than `display: none`.
4. Slides never reflow into vertical phone layouts; they letterbox/pillarbox cleanly at 16:9 across desktop, tablet, and phone viewports with zero overflow or panel overlap.
5. `@media print` outputs one fixed `1920 x 1080` slide per page and hides `.deck-controls`.
6. `.deck-controls` sits outside the stage with `44px` minimum touch targets, keyboard shortcuts (`ArrowLeft`, `ArrowRight`, `Space`, `Home`, `End`, `F` fullscreen), horizontal touch swipe support, and a home link back to `/`.

## 5. Component, Accessibility, and Diagram Standards

- **Native Controls First:** `<button type="button">` for actions, `<a href>` for navigation, never `<div onclick>`.
- **Focus & Keyboard:** Instant `2px solid var(--focus-ring)` `:focus-visible` indicator on every control, skip link on the portal, full keyboard operability for quizzes and interactive toggles.
- **Hover & Touch:** All hover transforms and underlines gated inside `@media (hover: hover)`. Touch targets minimum `44 x 44px`. No `cursor: none` or custom canvas cursors.
- **Diagrams & Visuals:** Inline accessible SVGs (`role="img"`, `<title>`, orthogonal connectors on a 4px grid, opaque label masks, max 1–2 focal accents, `currentColor` icons with `1.5px` stroke). No emojis as UI icons.
- **Motion Safety:** Transition only `transform`, `opacity`, `color`, `background-color`, `border-color`. Never `transition: all`, never animate `width`, `height`, `top`, `left`. Full `@media (prefers-reduced-motion: reduce)` fallback everywhere.

## 6. Anti-Patterns (Strictly Banned)

- No `Inter`, `Roboto`, or generic system display fonts.
- No purple-to-blue neon gradients, glowing blurred background blobs, or gratuitous glassmorphism.
- No pure `#000000` or `#ffffff`.
- No custom cursor overrides (`cursor: none !important`).
- No runtime CDN frameworks (`cdn.tailwindcss.com`, `unpkg.com/react`, `@babel/standalone`) inside static decks.
- No emojis used as icons, no fake metrics, no uppercase tracked eyebrows, no em-dashes in UI copy, no hidden-until-JS page content.
