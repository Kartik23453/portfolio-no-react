```markdown
# DESIGN.md

> Design system for **KARTIK** — a personal portfolio for a builder / CS student / team leader.
> Dark-first. Editorial. Terminal-inspired. High contrast. Restrained accent use.

---

## 1. Design Principles

1. **Dark by default.** The interface lives on near-black surfaces. White text, one or two accent colors, nothing decorative.
2. **Editorial typography.** Oversized uppercase headlines with tight tracking. Body copy stays quiet and readable.
3. **Terminal as a motif.** Monospace labels, `$` prompts, status dots, blinking cursors, and metric readouts recur across sections.
4. **Numbered sections.** Every major section is prefixed with a monospace label like `01 // PRODUCTION REPERTORY`. This creates rhythm and implies a system.
5. **Restraint with color.** Only two accent colors exist: cyan (informational) and signal green (live / status). Everything else is grayscale.
6. **Motion is subtle.** Hover lifts, arrow nudges, and pulse dots only. No flashy transitions.

---

## 2. Color System

### Surface scale (darkest → brightest)

| Token | Hex | Usage |
|---|---|---|
| `surface` | `#0A0A0A` | Page background (main) |
| `background` | `#131313` | Fallback body background |
| `surface-dim` | `#131313` | Same as background |
| `surface-container-lowest` | `#0E0E0E` | Terminal inner panels, quote cards |
| `surface-elevated` | `#101010` | Cards sitting on `surface` |
| `surface-container-low` | `#1C1B1B` | Terminal title bar |
| `surface-container` | `#201F1F` | Tag chips, pipeline steps |
| `surface-container-high` | `#2A2A2A` | Small elevated chips |
| `surface-container-highest` | `#353534` | Highest elevation |
| `surface-variant` | `#353534` | Muted bars |
| `surface-bright` | `#3A3939` | Rarely used |
| `header-bg` | `#050505` | Fixed header / footer (with 90% opacity) |
| `terminal-bg` | `#080808` | Terminal window body |

### Text / on-surface

| Token                | Hex        | Usage                                |
|---                   |---         |---                                   |
| `on-surface`         | #E5E2E1  | Primary body text                    |
| `on-surface-variant` | #C4C7C8` | Secondary body text                  |
| `secondary`          | #C7C6C6` | Descriptions, less prominent text    |
| `text-muted`         | #666666` | Meta labels, small captions          |
| `primary`            | #FFFFFF` | Headlines, key labels, active states |

### Borders

| Token             | Hex        | Usage                         |
|---                |---         |---                            |
| `border`          | #1C1C1C` | Default card & divider border |
| `border-hover`    | #2A2A2A` | Border on hover               |
| `outline`         | #8E9192` | Rare, higher-contrast outline |
| `outline-variant` | #444748` | Rare, decorative dividers     |

### Accents

| Token | Hex | Usage |
|---|---|---|
| `accent-cyan` | `#00E5FF` | Info labels, terminal commands, links on hover, sparkline |
| `accent-signal` | `#00FF85` | Live status, success, `$` prompt, active dot, "REPEAT" |

**Rule:** Cyan = information. Signal green = state/live. Never use them interchangeably.

### Semantic

| Token | Hex |
|---|---|
| `error` | `#FFB4AB` |
| `on-error` | `#690005` |
| `error-container` | `#93000A` |
| `on-error-container` | `#FFDAD6` |

---

## 3. Typography

### Font families

| Role | Family | Fallbacks |
|---|---|---|
| Headlines | **Geist** | `ui-sans-serif`, `system-ui` |
| Body | **Inter** | `ui-sans-serif`, `system-ui` |
| Code / labels / meta | **JetBrains Mono** | `ui-monospace`, `SF Mono`, `Menlo` |

Loaded via Google Fonts with `display=swap` and `preconnect`.

### Type scale

| Token | Size | Line height | Tracking | Weight | Use |
|---|---|---|---|---|---|
| `headline-hero` | 96px | 96px | -0.04em | 800 | Hero H1, final CTA |
| `headline-hero-mobile` | 52px | 54px | -0.03em | 800 | Hero H1 on mobile |
| `headline-lg` | 48px | 52px | -0.03em | 700 | Section titles |
| `headline-lg-mobile` | 32px | 38px | -0.02em | 700 | Section titles on mobile |
| `headline-md` | 28px | 34px | -0.02em | 600 | Project names, pillar titles |
| `headline-sm` | 20px | 26px | -0.01em | 600 | Sub-headings, card titles |
| `body-lg` | 18px | 28px | 0 | 400 | Lead paragraphs |
| `body-md` | 16px | 24px | 0 | 400 | Default body |
| `body-sm` | 14px | 20px | 0 | 400 | Nav links, small body |
| `label-code` | 13px | 18px | +0.02em | 500 | Terminal text, meta |
| `label-meta` | 12px | 16px | +0.05em | 500 | Uppercase eyebrows |

**Rule:** Headlines get tighter as they grow. Small labels get looser tracking and are always uppercase.

### Uppercase eyebrows

Section eyebrows follow this pattern:

```
01 // PRODUCTION REPERTORY
02 // CAPABILITIES
03 // FIELD EXPERIENCE
04 // CAPABILITY STACK
05 // CHRONOLOGY
06 // BACKGROUND
```

Font: `label-code` · Color: `accent-signal` · Tracking: `widest` · Uppercase.

---

## 4. Spacing Scale

| Token | Value |
|---|---|
| `space-xs` | 0.5rem / 8px |
| `space-sm` | 1rem / 16px |
| `space-md` | 1.5rem / 24px |
| `space-lg` | 2rem / 32px |
| `space-xl` | 3.5rem / 56px |
| `space-2xl` | 6rem / 96px |
| `space-3xl` | 9rem / 144px |
| `gutter` | 1.5rem |
| `gutter-mobile` | 1rem |
| `margin` | 2rem |
| `margin-mobile` | 1.25rem |

---

## 5. Layout

- **Max content width:** `1320px`
- **Horizontal padding:** `margin-mobile` on mobile, `margin` on desktop
- **Grid:** 12-column on `lg`, stacked on mobile
- **Header height:** `64px` (`h-16`)
- **Fixed header:** yes, with `backdrop-blur-md` and `bg-[#050505]/90`
- **Main top padding:** `pt-16` to clear the fixed header
- **Card grid:** 1 column mobile → 2 on `md` → 3 on `lg` for pillars; 7/5 split for project cards

Breakpoints (Tailwind defaults):

| Prefix | Min width |
|---|---|
| `sm` | 640px |
| `md` | 768px |
| `lg` | 1024px |

---

## 6. Border Radius

| Token | Value | Usage |
|---|---|---|
| `default` | 0.125rem (2px) | Tiny chips |
| `lg` | 0.25rem (4px) | Buttons, cards, terminals |
| `xl` | 0.5rem (8px) | Larger surfaces |
| `full` | 0.75rem (12px) | Pills, status badges |

---

## 7. Components

### 7.1 Header (fixed)

- Height 64px, fixed, `z-50`
- Background `#050505` at 90% opacity, `backdrop-blur-md`
- Bottom border `1px solid border`
- Left: wordmark **KARTIK** + `01 // BUILDER` (hidden on mobile)
- Center-right nav: Work / About / Leadership / Skills / Contact
- Right: primary CTA pill **Let's talk ↗** + circular avatar with `person` icon
- Active link is `text-primary font-medium`; inactive is `on-surface-variant`

### 7.2 Buttons

**Primary**
- Background `primary` (#FFF), text `on-primary`
- Padding `px-6 py-3` (md) or `px-8 py-3.5` (hero CTA)
- Radius `lg`
- Hover: background white, translate arrow right 1px

**Secondary / ghost**
- Transparent, `1px solid border`
- Text `primary`
- Hover: border `border-hover`, background `surface-elevated`

**Pill / status**
- Radius `full`, small padding
- Background `surface-container-lowest`, border `border`

### 7.3 Live Status Pill

```
● CURRENTLY BUILDING & LEARNING
```

- Rounded-full container, `bg-surface-container-lowest`, `border-border`
- Two stacked dots: a `ping`-animated outer green, a solid inner green
- Label: `label-code`, uppercase, `text-secondary`

### 7.4 Terminal Window

The signature component. Reused in the hero.

- Container: `bg-[#080808]`, `border-border`, radius `lg`, shadow-xl
- Title bar: `bg-surface-container-lowest`, bottom border, three grey dots (`#2A2A2A`), title `kartik@system: ~`, and a green `LIVE` chip
- Body: monospace, `label-code` size, `text-secondary`
- Prompt lines: green `$` + white command
- Command output: indented with a left border, `1px solid border`
- Highlight colors: cyan for tech stack lists, primary white for status text
- Pipeline chips: `surface-container` background, rounded, joined by green `➔`
- Ends with a blinking green cursor (a `2×4` green block, `animate-pulse`)

### 7.5 Section Header

```
01 // PRODUCTION REPERTORY      ← label-code, accent-signal, uppercase, widest tracking
SELECTED WORK                    ← headline-lg, primary, bold, tight tracking
                          Some short supporting sentence, muted, max-w-md
```

- Bottom border `1px solid border`, `pb-6`, `mb-12`
- Desktop: title left, description right (`md:flex-row md:items-end md:justify-between`)

### 7.6 Project Card

Layout: `lg:grid-cols-12` with **7/5 split** — narrative left, metrics panel right.

**Left (7 cols):**
- Top row: year · `/` · status chip (e.g. `FLAGSHIP PLATFORM`, `DEV TOOLING`, `HACKATHON WINNER`)
- H3: project name, `headline-md`, hovers to `accent-cyan`
- Body: description, `body-md`, `secondary`
- "Technical Architecture:" label + tag chips
- Links row: primary link (with hover arrow nudge) · `·` · secondary link

**Right (5 cols):**
- Panel: `bg-surface-container-lowest`, border, radius `lg`, `min-h-[220px]`
- Header row inside panel: `label-code`, muted, space-between
- Visualization varies per project:
  - **Modulo Learn** — SVG progress ring (cyan stroke, `stroke-dasharray="82, 100"`) + key/value metrics
  - **DevFlow CLI** — horizontal benchmark bars (grey vs cyan, `~25x WORKFLOW SPEEDUP`)
  - **HackPulse** — SVG sparkline in cyan with a signal-green endpoint dot

**Hover:** border changes from `border` → `border-hover`.

### 7.7 Pillar Card ("What I Do")

Three-column grid on `lg`, stacked on mobile.

- Numbered badge (01 / 02 / 03) top-left: `10×10` box, `bg-surface-container-lowest`, border, radius, bold `label-code`
- Title: `headline-md`, primary
- Description: `body-md`, secondary
- Bullet list separated by a top border:
  - Bullets use `›` colored per pillar: green for BUILD, cyan for EXPLORE, white for LEAD
  - Rows: `body-sm`, muted

### 7.8 Pipeline Diagram (Leadership)

Six equal chips in a row (`grid-cols-2` mobile → `grid-cols-6` desktop):

```
01 Problem · 02 Idea · 03 Research · 04 Prototype · 05 Iteration · 06 Presentation
```

Each chip: `bg-surface-container-lowest`, border, radius, centered, `label-code` number in `accent-signal` above a `body-sm` white title.

### 7.9 Quote Block

- Container: `bg-[#080808]`, border, radius, p-8
- Icon: `format_quote` in `accent-cyan`, 3xl
- Quote: `headline-sm`, primary, relaxed line-height
- Footer row: `KARTIK` / `ON TEAM DYNAMICS`, `label-code`, muted, top border

### 7.10 Timeline Row

`grid-cols-12` on `md+`, stacked on mobile.

- Left 3 cols: year with marker (`●` filled for current, `○` hollow for past), `label-code`, colored `accent-signal` for current / `secondary` for past / `text-muted` for oldest
- Right 9 cols: `headline-sm` title + `body-md` secondary description
- Row wrapper: `bg-surface-elevated`, border, radius, hover border change

### 7.11 Skills Grid

Four columns on `lg`, two on `md`, one on mobile.

- Column header: `label-code`, uppercase, wide tracking, bottom border
- Header color varies per column: green (Languages), cyan (Frontend), white (Backend & DB), muted (CS & Dev Tools)
- Each row: skill name (`primary`, medium) · tag on right (`label-code`, muted)

### 7.12 Attribute Pills

Row of rounded pill chips: `px-4 py-2`, `bg-surface-container-lowest`, border, `label-code`, uppercase, primary text.

Used for: LEADERSHIP · COMMUNICATION · TEAMWORK · PROBLEM SOLVING · DECISION MAKING · PRESENTATION · NETWORKING.

### 7.13 Contact / Final CTA

- Container: `bg-[#050505]`, border, radius, large padding, centered
- Ambient gradient overlay: `from-transparent via-white/[0.02] to-transparent`
- Badge: "LET'S CONNECT" pill with a solid green dot
- Headline: `headline-hero` (responsive), uppercase, extrabold, tracking-tighter
- Subline: `body-lg`, secondary
- Row of 3 actions: primary "Email me →" + two outlined buttons with ↗

### 7.14 Footer

- `bg-[#050505]`, top border, `mt-auto`
- Left: **KARTIK** wordmark + credit line
- Right: GitHub / LinkedIn / Email + "Back to top ↑"
- All links: `label-code`, `on-surface-variant` → `primary` on hover

---

## 8. Iconography

- **Library:** Material Symbols Outlined
- **Optical size:** 24, weight 400, grade 0
- **Sizes used:** 18px (header avatar), base 24 (inline), 3xl (quote icon)
- **Color:** inherits, but the quote icon is explicitly `accent-cyan`

Common icons: `person`, `location_on`, `format_quote`.

---

## 9. Motion

Keep motion minimal and functional.

| Interaction | Effect | Duration |
|---|---|---|
| Link hover | Color → primary | 200ms |
| Arrow in button | `translate-x-1` | 200ms |
| External-link arrow | `translate-x-0.5 -translate-y-0.5` | 200ms |
| Border hover | `border` → `border-hover` | 200ms |
| Project title hover | → `accent-cyan` | 200ms |
| Status dot | `animate-ping` overlay on solid dot | Tailwind default |
| Terminal cursor | `animate-pulse` on 2×4 block | Tailwind default |

**Never:** bounce, spring, or parallax.

---

## 10. Accessibility Notes

- **Contrast:** primary text (`#E5E2E1`) on `#0A0A0A` ≈ 15:1 — AAA. `text-muted` (`#666`) on `#0A0A0A` ≈ 4.0:1 — use only for meta, never for body.
- **Accents on dark:** both cyan and signal green pass AA against the dark surfaces at body size.
- **Focus states:** not defined in the source file — add a visible `outline: 2px solid var(--color-accent-cyan)` on `:focus-visible`.
- **Motion:** respects nothing currently. Consider wrapping ping/pulse in `@media (prefers-reduced-motion: no-preference)`.
- **Semantic HTML:** good (`header`, `main`, `section`, `article`, `footer`, `blockquote` used correctly).

---

## 11. Content Voice

- **First person.** "I'm a Computer Science student, builder, and team leader..."
- **Short sentences.** No marketing fluff.
- **Uppercase for impact only.** Headlines, labels, section numbers. Body copy stays sentence case.
- **Numbers are welcome.** `82% Retained`, `<140ms`, `36H SPRINT`, `~25x` — the metrics panel is a signature of the voice.
- **No emojis.** Terminal glyphs (`$`, `➔`, `↗`, `›`, `·`) do the decoration.

---

## 12. Do / Don't

**Do**
- Keep max width at 1320px.
- Use `01 //`, `02 //` numbered section headers.
- Put accent colors only on state, links, and small labels.
- End interactive elements with `↗` or `→` when they leave the page or move the user.
- Use `surface-elevated` for cards and `surface-container-lowest` for panels *inside* cards.

**Don't**
- Introduce new colors. Two accents is the limit.
- Use cyan and signal green in the same sentence.
- Put shadows on shadows — elevation is expressed by surface steps, not drop shadows (the only shadow is on the terminal).
- Use rounded-full on anything larger than a pill/chip.
- Write lowercase eyebrows — every section label is uppercase.

---

## 13. Reference Tokens (copy-paste block)

```css
:root {
  /* Surface */
  --color-surface: #0A0A0A;
  --color-background: #131313;
  --color-surface-elevated: #101010;
  --color-surface-container-lowest: #0E0E0E;
  --color-surface-container-low: #1C1B1B;
  --color-surface-container: #201F1F;
  --color-surface-container-high: #2A2A2A;
  --color-surface-container-highest: #353534;
  --color-surface-variant: #353534;
  --color-header-bg: #050505;
  --color-terminal-bg: #080808;
  --color-terminal-dot: #2A2A2A;

  /* Text */
  --color-on-surface: #E5E2E1;
  --color-on-surface-variant: #C4C7C8;
  --color-secondary: #C7C6C6;
  --color-text-muted: #666666;
  --color-primary: #FFFFFF;
  --color-on-primary: #2F3131;

  /* Borders */
  --color-border: #1C1C1C;
  --color-border-hover: #2A2A2A;
  --color-outline: #8E9192;
  --color-outline-variant: #444748;

  /* Accents */
  --color-accent-cyan: #00E5FF;
  --color-accent-signal: #00FF85;

  /* Semantic */
  --color-error: #FFB4AB;
  --color-on-error: #690005;
  --color-error-container: #93000A;
  --color-on-error-container: #FFDAD6;

  /* Fonts */
  --font-headline: "Geist", ui-sans-serif, system-ui, sans-serif;
  --font-body: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-code: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace;

  /* Radius */
  --radius-default: 0.125rem;
  --radius-lg: 0.25rem;
  --radius-xl: 0.5rem;
  --radius-full: 0.75rem;

  /* Layout */
  --max-width: 1320px;
  --header-height: 64px;
}
```
```