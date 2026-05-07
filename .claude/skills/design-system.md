# Skill: Design System (executive summary)

> Load this when working on any UI: web, admin dashboard, components, video overlays.
> For deep details, see `design-system/*.md`.

## Color tokens (memorize these)

```ts
// Tailwind classes already mapped:
//   carbon = #0A0A0B (primary background)
//   offwhite = #F5F5F3 (primary text)
//   cyan = #6EE7FF (accent, links, highlights)
//   alert = #FF3D5A (urgent, breaking, error)
//   gray = #2A2A2E (borders, dividers, secondary surfaces)
```

Rules:
- Carbon for backgrounds. Off-white for text. Cyan for accents only (max 5% of any view). Alert red for breaking/urgent. Cool gray for borders.
- AAA contrast: off-white on carbon = 17.8:1. Always default text.
- NEVER add a 6th color. If you think you need one, you don't.

## Typography

```ts
font-display = Satoshi (titles, headlines, brand) — weights: 300, 400, 700, 900
font-sans    = Inter (UI, body micro, video subtitles) — weights: 300, 400, 700
```

Rules:
- Headlines = `font-display font-black` (Satoshi 900). Tight tracking.
- Body articles = `font-display font-normal` (Satoshi 400). Normal tracking.
- UI buttons / nav = `font-sans font-bold` (Inter 700).
- Video subtitles = Inter Bold 64-72px, off-white with carbon outline.

NEVER use a third typeface. NEVER mix Satoshi and Inter at the same hierarchy level.

## Logo usage

- Files: `design-system/logos/*.svg`
- Primary: horizontal lockup white-on-carbon for the web header
- Watermark: isotype only, 64×64, 70% opacity
- Favicon / app icon: isotype only

NEVER recreate the logo manually. Always use the SVG files.

## Iconography

- Custom SVG icons in `design-system/icons/`
- 24×24 viewBox, 1.5px stroke, round caps/joins, currentColor
- NEVER import from `lucide-react`, `react-icons`, `@heroicons/react`
- If you need a new icon, stop and ask — we draw it consistent with the system

## Spacing system

Use Tailwind's default 4px grid:
- Tight UI: `gap-2` (8px), `gap-3` (12px)
- Default UI: `gap-4` (16px)
- Section padding: `py-8` (32px) to `py-16` (64px)
- Hero sections: `py-24` to `py-32` (96-128px)

## Border radius

- Cards: `rounded-md` (6px) maximum
- Buttons: `rounded-md` (6px)
- Pills / badges: `rounded-full`
- NEVER `rounded-2xl` or larger — too soft, off-brand

## Component patterns

### Card

```tsx
<div className="bg-carbon border border-gray rounded-md p-6">
  {/* content */}
</div>
```

### Primary button

```tsx
<button className="bg-cyan text-carbon font-sans font-bold text-sm px-4 py-2 rounded-md hover:bg-cyan-300 transition-colors">
  Action
</button>
```

### Secondary button

```tsx
<button className="bg-transparent border border-gray text-offwhite font-sans font-bold text-sm px-4 py-2 rounded-md hover:bg-gray-800 transition-colors">
  Action
</button>
```

### Badge (BREAKING, LIVE, etc.)

```tsx
<span className="bg-alert text-offwhite font-sans font-bold text-xs uppercase tracking-wider px-2 py-1 rounded">
  Breaking
</span>
```

### Link

```tsx
<a href="..." className="text-cyan hover:underline">link text</a>
```

## Forbidden patterns

- ❌ Gradients on text or backgrounds (except subtle atmospheric gradients in hero, defined by design)
- ❌ Drop shadows on text
- ❌ Rounded corners larger than 8px
- ❌ Emojis in UI
- ❌ Animations longer than 300ms
- ❌ Bouncy / spring animations (we're editorial, not playful)
- ❌ Glass morphism effects (used to look modern in 2022, looks dated now)
- ❌ Neon glow effects
- ❌ Multi-color icons
- ❌ Stock-photo backgrounds for AI-themed content (use Pantheria-generated visuals)

## Mobile vs desktop

- Mobile-first by default
- Breakpoints: `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px
- Headlines scale: `text-4xl md:text-5xl lg:text-6xl`
- Body: `text-base md:text-lg`
- Padding scales: `px-4 md:px-8 lg:px-16`

## Admin dashboard specifics

- Sidebar nav: 240px wide, dark surface with gray borders
- Realtime indicators: pulsing alert dots (LIVE badge style)
- Status colors:
  - `success` = cyan (job completed)
  - `running` = cyan + pulse animation
  - `failed` = alert red
  - `pending` = gray
- Tables: alternating row backgrounds (carbon and `gray-900`)
- Forms: inputs with `bg-gray-900 border-gray text-offwhite`
