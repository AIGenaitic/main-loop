# Color Tokens

Main Loop uses a 5-color palette. No exceptions. If a designer or Claude Code wants a sixth color, the answer is no — find a way to express the need within these five.

## The 5 colors

| Token | Hex | RGB | Use |
|-------|-----|-----|-----|
| **Carbon** | `#0A0A0B` | `10, 10, 11` | Primary background, dark surfaces |
| **Off-white** | `#F5F5F3` | `245, 245, 243` | Primary text, headings, light surfaces |
| **Electric Cyan** | `#6EE7FF` | `110, 231, 255` | Accents, links, highlights, key data |
| **Alert Red** | `#FF3D5A` | `255, 61, 90` | Breaking news, urgency badges, live indicators, errors |
| **Cool Gray** | `#2A2A2E` | `42, 42, 46` | Borders, dividers, secondary surfaces, muted UI |

## Tailwind config

```javascript
// tailwind.config.ts
const colors = {
  carbon: '#0A0A0B',
  offwhite: '#F5F5F3',
  cyan: {
    DEFAULT: '#6EE7FF',
    50:  '#EBFBFF',
    100: '#D7F7FF',
    200: '#B0EFFF',
    300: '#8AE9FF',
    400: '#6EE7FF', // primary
    500: '#3DD0F0',
    600: '#1FB3D6',
    700: '#0E8DAB',
    800: '#0A6680',
    900: '#073C4D',
  },
  alert: {
    DEFAULT: '#FF3D5A',
    50:  '#FFEBEE',
    100: '#FFD0D7',
    200: '#FFA1AF',
    300: '#FF7387',
    400: '#FF5570',
    500: '#FF3D5A', // primary
    600: '#E0223F',
    700: '#B0152C',
    800: '#7A0F1F',
    900: '#4A0913',
  },
  gray: {
    DEFAULT: '#2A2A2E',
    50:  '#F5F5F5',
    100: '#E0E0E2',
    200: '#B8B8BD',
    300: '#909096',
    400: '#71717A',
    500: '#52525B',
    600: '#3F3F46',
    700: '#2A2A2E', // primary border/divider
    800: '#1C1C1F',
    900: '#0F0F11',
  },
};
```

## CSS variables (when needed)

```css
:root {
  --color-bg: #0A0A0B;
  --color-text: #F5F5F3;
  --color-accent: #6EE7FF;
  --color-alert: #FF3D5A;
  --color-border: #2A2A2E;
  --color-text-muted: #B8B8BD;
}
```

## Usage rules

### Carbon (`#0A0A0B`)
- ✅ Default background of admin dashboard, web hero sections, video subtitles area
- ✅ Card backgrounds (with subtle border)
- ❌ Never on text — too dark even for body text on white (use `#1C1C1F` or `#0F0F11` for that)

### Off-white (`#F5F5F3`)
- ✅ All body text and headings on dark backgrounds
- ✅ Surfaces in "light mode" if we ever add one (we won't initially — dark only)
- ❌ Never on cyan (low contrast, inaccessible)

### Electric Cyan (`#6EE7FF`)
- ✅ Hyperlinks (`a` tags)
- ✅ Highlighted data points in articles ("up 47%", names of new models)
- ✅ Hover states for buttons
- ✅ Tagline emphasis ("The main loop of AI news.")
- ✅ Active state of nav items
- ✅ The isotype color block (app icon variant)
- ❌ Never as text on `Off-white` (low contrast)
- ❌ Never as background of large blocks of text (eye fatigue)
- ❌ Never on more than 5% of any given page (it's an accent, not a background)

### Alert Red (`#FF3D5A`)
- ✅ "BREAKING" badges on articles and videos
- ✅ "LIVE" indicator dot (pulsing, subtle)
- ✅ Urgency labels: "1H AGO", "JUST POSTED"
- ✅ Error states in admin dashboard (failed jobs, rate limits)
- ✅ Critical alerts in `/admin/dashboard`
- ❌ Never as a default state — only for genuine urgency
- ❌ Never combined with Cyan in the same UI element (visual clash)

### Cool Gray (`#2A2A2E`)
- ✅ Borders between cards, panels, sections
- ✅ Dividers
- ✅ Secondary surfaces (panels nested inside Carbon backgrounds)
- ✅ Disabled UI states
- ✅ Subtle hover backgrounds
- ❌ Never as text (too low contrast)

## Accessibility notes

- Off-white on Carbon: contrast ratio 17.8:1 — excellent (AAA)
- Cyan on Carbon: contrast ratio 12.4:1 — excellent (AAA for normal text)
- Alert Red on Carbon: contrast ratio 4.6:1 — passes AA for normal text
- Cool Gray on Carbon: contrast ratio 1.4:1 — INSUFFICIENT for text. Cool Gray is for borders only.

## Adding new shades

If a UI component needs a new shade (e.g., a hover state slightly lighter than the carbon background), use the Tailwind scales above (`gray-700`, `cyan-300`, etc.). NEVER add a custom hex outside this system without updating this file first.
