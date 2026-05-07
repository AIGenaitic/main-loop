# Typography

Main Loop uses two typefaces. No more.

## Primary: Satoshi

Used for: all titles, headlines, hero text, the wordmark, large display copy.

- **Designer**: Deni Anggara, Indian Type Foundry
- **License**: Free for commercial use via Fontshare (no fees)
- **Download**: https://fontshare.com/fonts/satoshi
- **Weights used**: Black (900), Bold (700), Regular (400), Light (300)

### Use cases

| Element | Weight | Size (web) | Size (video) |
|---------|--------|------------|---------------|
| H1 / Hero headline | Black | 64-96px | 96-128px |
| H2 / Article title | Bold | 40-56px | 72-96px |
| H3 / Section header | Bold | 28-36px | 48-64px |
| Quote / Subtitle | Regular | 20-24px | 36-48px |
| Brand wordmark | Black | (vector logo, scales freely) | — |
| Article body | Regular | 17-18px | — |
| Caption | Light | 14-15px | — |

### Tracking (letter-spacing)

- Black weight, headlines: `tracking-tight` (-0.02em)
- Bold weight, subheads: `tracking-normal` (0em)
- Regular weight, body: `tracking-normal` (0em)
- Light weight, captions: `tracking-wide` (0.025em)

## Secondary: Inter

Used for: UI elements, buttons, navigation, forms, microcopy, video subtitles.

- **Designer**: Rasmus Andersson
- **License**: SIL Open Font License (free, open source)
- **Download**: https://fonts.google.com/specimen/Inter
- **Weights used**: Bold (700), Regular (400), Light (300)

### Use cases

| Element | Weight | Size (web) | Size (video) |
|---------|--------|------------|---------------|
| Button label | Bold | 14-16px | — |
| Nav item | Bold | 14-16px | — |
| UI text | Regular | 14-16px | — |
| Form input | Regular | 14-16px | — |
| Form label | Bold | 12-13px | — |
| Tooltip / metadata | Regular | 12-13px | — |
| Video subtitles | Bold | — | 64-72px (1080×1920 canvas) |
| Video on-screen labels | Bold | — | 36-48px |

### Tracking

- Bold weights: `tracking-normal` (0em)
- Regular weights: `tracking-normal` (0em)
- All-caps labels (badges like "LIVE", "BREAKING"): `tracking-wider` (0.05em)

## When to use which

The rule is simple:
- **Satoshi** = anything the reader is supposed to look at and remember (headlines, brand)
- **Inter** = anything the reader interacts with or skims (UI, body micro-text, subtitles)

## Forbidden

- ❌ Mixing Satoshi and Inter at the same hierarchy level
- ❌ Using Satoshi for UI buttons (too display-focused)
- ❌ Using Inter for hero headlines (lacks the editorial weight)
- ❌ Italic Satoshi (we don't use italics in headlines, period)
- ❌ Light Inter for body text on dark backgrounds (legibility drops)
- ❌ Adding any third typeface
- ❌ Using web-safe fallbacks (Arial, Helvetica) as primary — only as last-resort fallback in CSS

## CSS imports

### Web (Next.js with `next/font`)

```typescript
// app/fonts.ts
import localFont from 'next/font/local';
import { Inter } from 'next/font/google';

export const satoshi = localFont({
  src: [
    { path: './fonts/Satoshi-Light.otf',   weight: '300', style: 'normal' },
    { path: './fonts/Satoshi-Regular.otf', weight: '400', style: 'normal' },
    { path: './fonts/Satoshi-Bold.otf',    weight: '700', style: 'normal' },
    { path: './fonts/Satoshi-Black.otf',   weight: '900', style: 'normal' },
  ],
  variable: '--font-satoshi',
  display: 'swap',
});

export const inter = Inter({
  subsets: ['latin'],
  weight: ['300', '400', '700'],
  variable: '--font-inter',
  display: 'swap',
});
```

### Tailwind config

```javascript
// tailwind.config.ts
fontFamily: {
  display: ['var(--font-satoshi)', 'system-ui', 'sans-serif'],
  sans: ['var(--font-inter)', 'system-ui', 'sans-serif'],
}
```

### Usage in components

```tsx
<h1 className="font-display font-black text-6xl tracking-tight">
  AI just got weirder.
</h1>

<button className="font-sans font-bold text-sm">
  Read more
</button>
```

## Video subtitles (Pantheria merge config)

Subtitles use Inter Bold via Creatomate's font system:

- Font family: `Inter`
- Weight: `700`
- Size: `64-72px` (relative to 1080×1920 canvas)
- Color: `#F5F5F3`
- Outline: `4px #0A0A0B` (carbon black)
- No drop shadow
- Letter-spacing: 0
- Max 2 lines, ~30 characters per line
- Position: vertical center of the safe zone (y=900-1150 on 1080×1920)

Detailed subtitle specs in `VIDEO-LAYOUTS.md`.
