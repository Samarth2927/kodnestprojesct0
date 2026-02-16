# KodNest Premium Build System

A premium SaaS design system for B2C product companies. Calm, intentional, coherent, confident.

---

## Design Philosophy

- **Calm** — No flash, no noise, no visual anxiety
- **Intentional** — Every choice serves the user's purpose
- **Coherent** — One mind designed it; no drift
- **Confident** — Strong typography, clear hierarchy, generous whitespace

**Not:** Flashy, loud, playful, hackathon-style, gradients, glassmorphism, neon, animation noise.

---

## Color System (4 colors max)

| Token      | Hex       | Usage                    |
|------------|-----------|--------------------------|
| `--kn-bg`  | `#F7F6F3` | Background               |
| `--kn-text`| `#111111` | Primary text             |
| `--kn-accent` | `#8B0000` | CTAs, focus, emphasis |
| `--kn-success` | `#4A5D4A` | Success states       |
| `--kn-warning` | `#8B7A3C` | Warning states       |

Use `--kn-text-muted` and `--kn-border` for subtle variants. No additional colors.

---

## Typography

- **Headings:** Cormorant Garamond (serif), large, generous spacing
- **Body:** DM Sans (sans-serif), 16px base, line-height 1.65, max-width 720px for text blocks

---

## Spacing Scale

Only use: **8px, 16px, 24px, 40px, 64px**

| Token          | Value |
|----------------|-------|
| `--kn-space-xs`| 8px   |
| `--kn-space-sm`| 16px  |
| `--kn-space-md`| 24px  |
| `--kn-space-lg`| 40px  |
| `--kn-space-xl`| 64px  |

Never use random spacing (e.g. 13px, 27px).

---

## Global Layout Structure

Every page follows this structure:

```
[Top Bar] → [Context Header] → [Primary Workspace + Secondary Panel] → [Proof Footer]
```

### Top Bar
- **Left:** Project name
- **Center:** Progress indicator (Step X / Y)
- **Right:** Status badge (Not Started / In Progress / Shipped)

### Context Header
- Large serif headline
- 1-line subtext
- Clear purpose, no hype

### Primary Workspace (70%)
- Main product interaction
- Clean cards, predictable components
- No crowding

### Secondary Panel (30%)
- Step explanation (short)
- Copyable prompt box
- Buttons: Copy, Build in Lovable, It Worked, Error, Add Screenshot

### Proof Footer (persistent)
- Checklist: □ UI Built □ Logic Working □ Test Passed □ Deployed
- Each checkbox requires user proof input

---

## Component Classes

| Component   | Classes                      |
|-------------|------------------------------|
| Primary button | `.kn-btn .kn-btn-primary` |
| Secondary button | `.kn-btn .kn-btn-secondary` |
| Input       | `.kn-input`                  |
| Textarea    | `.kn-textarea`               |
| Card        | `.kn-card`                   |
| Badge       | `.kn-badge`                  |
| Status badge | `.kn-badge-success`, `.kn-badge-warning` |
| Copyable prompt | `.kn-prompt-box`         |
| Error state | `.kn-error`, `.kn-error-title` |
| Empty state | `.kn-empty`, `.kn-empty-title` |

---

## Interaction Rules

- Transitions: **175ms ease-in-out** (no bounce, no parallax)
- Focus states: 2px outline in accent color
- Hover: opacity 0.9 on buttons

---

## Error & Empty States

**Errors:** Explain what went wrong + how to fix. Never blame the user.

**Empty states:** Provide the next action. Never feel dead.

---

## Usage

```html
<link rel="stylesheet" href="design-system/index.css" />
```

Or in your build:

```css
@import "./design-system/index.css";
```

---

## File Structure

```
design-system/
├── index.css      # Main entry
├── tokens.css     # Design tokens (colors, spacing, typography)
├── base.css       # Typography, resets
├── components.css # Buttons, inputs, cards, badges, etc.
├── layout.css     # Top bar, context header, workspace, panel, footer
└── README.md      # This file
```
