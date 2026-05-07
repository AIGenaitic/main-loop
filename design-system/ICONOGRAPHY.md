# Iconography

Main Loop uses a custom monoline icon system. No external icon libraries (no Lucide, no Heroicons, no Font Awesome) — every icon is a hand-drawn SVG that lives in `design-system/icons/`.

## Why custom

External icon libraries are recognizable on sight. Designers spot a Lucide icon instantly. Using them makes Main Loop look like one more generic React app. Custom monoline icons drawn to a consistent system make the brand feel intentional.

## Icon system rules

### Geometry

- Canvas: `24×24` viewBox
- Stroke: `1.5px` (uniform)
- Stroke linecap: `round`
- Stroke linejoin: `round`
- No fills (stroke-only icons), with rare exceptions for filled badges (LIVE indicator)
- Padding from canvas edge: minimum 2px on all sides

### Color

Icons inherit `currentColor` so they adapt to text color. NEVER hardcode colors in the SVG.

```svg
<!-- correct -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
  <path d="M..."/>
</svg>

<!-- wrong -->
<svg viewBox="0 0 24 24" fill="none" stroke="#FFFFFF" stroke-width="1.5">
  <path d="M..."/>
</svg>
```

### Size in UI

| Context | Size |
|---------|------|
| Inline with body text | 16px |
| Button icon | 18-20px |
| Nav icon | 20-24px |
| Card header icon | 24-28px |
| Hero / feature illustration | 48-64px |

## Forbidden

- ❌ Importing from `lucide-react`, `react-icons`, `@heroicons/react`, or any other icon library
- ❌ Mixing stroke widths (everything is 1.5px)
- ❌ Filled icons unless explicitly approved (only LIVE badge currently)
- ❌ Multi-color icons
- ❌ Emojis as icons
- ❌ Icons larger than 64px (use illustrations or photography for hero visuals)

## Existing icons

Located in `design-system/icons/`:

| File | Use |
|------|-----|
| `lightning.svg` | Speed, breaking news, fast updates |
| `trending-up.svg` | Stock-style trend, growth, market |
| `chip.svg` | Hardware, GPUs, NVIDIA-related stories |
| `robot.svg` | AI agents, autonomous systems |
| `rocket.svg` | Launches, releases, ship |
| `globe.svg` | Global news, international stories |
| `play.svg` | Video play button, watch CTA |
| `arrow-up-right.svg` | External link, "see more" |
| `target.svg` | Goal, objective, top story |
| `dots-menu.svg` | Menu, more options |
| `live-badge.svg` | LIVE indicator (filled, uses Alert Red) |
| `brackets.svg` | Frame focus, "in scope", code-related |

## How to add a new icon

1. Draw the icon at 24×24 in Figma or any vector tool
2. Stroke 1.5px, round caps, round joins, no fills
3. Export as SVG, optimize with SVGOMG (https://jakearchibald.github.io/svgomg/) — keep viewBox, remove width/height attributes
4. Verify the SVG uses `stroke="currentColor"` — replace any hardcoded color
5. Save in `design-system/icons/{kebab-case-name}.svg`
6. Add the entry to the table above with the use case
7. Use it in code via a thin React wrapper

## React component pattern

To make the icons easy to use, create a single component that loads them:

```tsx
// components/icon/Icon.tsx
import { ReactNode } from 'react';

const icons: Record<string, ReactNode> = {
  lightning: <path d="..."/>,
  'trending-up': <path d="..."/>,
  // ...
};

interface IconProps {
  name: keyof typeof icons;
  size?: number;
  className?: string;
}

export function Icon({ name, size = 24, className = '' }: IconProps) {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      strokeWidth={1.5}
      strokeLinecap="round"
      strokeLinejoin="round"
      className={className}
      aria-hidden="true"
    >
      {icons[name]}
    </svg>
  );
}
```

Usage:

```tsx
<Icon name="lightning" size={20} className="text-cyan" />
```

Or build it as separate file imports if you prefer:

```tsx
import LightningIcon from '@/design-system/icons/lightning.svg';
```

(The Next.js setup with `@svgr/webpack` lets you import SVG as components directly.)

## LIVE badge (the only filled icon)

Special case: the LIVE indicator is a filled red dot inside a "LIVE" pill. It's the only filled icon allowed.

```svg
<svg viewBox="0 0 48 24">
  <rect x="0" y="0" width="48" height="24" rx="4" fill="#FF3D5A"/>
  <text x="24" y="17" text-anchor="middle" fill="#F5F5F3" font-family="Inter" font-weight="700" font-size="11">LIVE</text>
  <circle cx="8" cy="12" r="3" fill="#F5F5F3"/>
</svg>
```

Animated version: pulsing circle, 1.5s cycle. Only used in real-time contexts (admin runs panel showing a live cron job).
