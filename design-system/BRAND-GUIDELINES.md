# Brand Guidelines

Hard rules for using the Main Loop logo, name, and identity. These rules are non-negotiable.

## 1. Logo system

Main Loop has three logo elements:

1. **Isotype** — the infinity / Möbius loop symbol alone
2. **Wordmark** — "MAIN LOOP" set in Satoshi Black, all caps
3. **Lockup** — isotype + wordmark combined (horizontal is primary, vertical is secondary)

All three live in `design-system/logos/` as SVG files.

## 2. Logo usage rules

### When to use which

| Use case | Element |
|----------|---------|
| Web header / large brand presence | Horizontal lockup |
| Square avatars (Instagram profile, app icon, video corner watermark) | Isotype only |
| Print, posters, hero panels | Horizontal lockup |
| Tight vertical spaces (mobile nav, very narrow column) | Vertical lockup (apilada) — ONLY here |
| Favicon / app icon at very small sizes | Isotype only |
| Email signatures | Horizontal lockup |

### Clearspace (minimum padding around logo)

The **height of the isotype = 1 unit** of clearspace.

- Around the horizontal lockup: 1 unit on all sides minimum
- Around the isotype alone: 0.5 unit minimum
- Around the vertical lockup: 1 unit on all sides minimum

NO text, image, edge, or other graphic element may enter the clearspace.

### Minimum size

| Element | Minimum size (web) | Minimum size (print) |
|---------|--------------------|-----------------------|
| Horizontal lockup | 120px wide | 30mm wide |
| Vertical lockup | 60px wide | 15mm wide |
| Isotype only | 24px (favicon) | 8mm |

Below these sizes, the logo loses legibility. Use a different variant or skip the logo.

### Color usage

| Background | Logo variant |
|------------|---------------|
| Dark (carbon `#0A0A0B`) | White isotype + white wordmark (`isotype-white.svg`, `lockup-horizontal-white.svg`) |
| Light (off-white `#F5F5F3`) | Black isotype + black wordmark (`isotype-black.svg`, `lockup-horizontal-black.svg`) |
| Cyan accent block (`#6EE7FF`) | Black isotype on cyan (high contrast, app icon use case) |
| Photographic / video | White only, with optional subtle outer glow if contrast is insufficient |

NEVER place the logo on a busy photographic background that compromises legibility. Use a solid panel behind it.

## 3. What is FORBIDDEN

These actions damage the brand. Reject any output that contains them.

- ❌ Stretching, squashing or distorting the logo aspect ratio
- ❌ Rotating the logo (always 0° upright)
- ❌ Adding effects: drop shadow, outer glow (except when needed for legibility on photo), bevel, emboss, gradient
- ❌ Changing the colors to anything outside the 5-color palette
- ❌ Outlining the logo (stroke around it)
- ❌ Combining the logo with other logos in a single graphic without proper spacing
- ❌ Using the logo as a repeating pattern
- ❌ Placing the logo inside a container with corners more rounded than 8px
- ❌ Adding text inside or directly attached to the isotype
- ❌ Recreating the logo manually — always use the SVG files in `design-system/logos/`

## 4. Brand name usage in copy

- Always written as **"Main Loop"** — two words, both capitalized
- Never written as "MainLoop", "Mainloop", "MAIN LOOP" (except in the wordmark itself), "main-loop", or "@mainloopnews" (handle is for redes only)
- In running text: "Main Loop is the AI news source for…"
- In legal: "Main Loop Media" or "Main Loop, a brand operated by KRIEGER GLOBAL SLU"

## 5. Tagline usage

Primary tagline: **"The main loop of AI news."**

Use this as:
- Hero text on the home page
- Bio in social media (under the descriptor)
- Subject line of welcome email
- Final card on weekly recap videos

Secondary descriptor: **"AI, tech and startups. Fast, clear, always one step ahead."**

Use this as:
- Bio descriptor on Instagram, TikTok, YouTube
- About page header
- Press kit summary

## 6. Watermark on videos

Every video published by Main Loop carries a watermark:

- Position: top-left or top-right corner (consistent across format)
- Element: isotype only (white)
- Opacity: 70%
- Size: 64×64 pixels on a 1080×1920 canvas
- Margin from edge: 60 pixels

In Format 1 (split horizontal), the watermark goes in the top-left of the upper half.
In Format 2 (presenter in corner), the watermark goes top-right (away from the presenter who is bottom-right).
In Format 3 (voiceover), top-right.

## 7. Press / brand assets

When external parties (journalists, partners, brand deals) request brand assets:

- Send a curated ZIP including: horizontal lockup (white + black), vertical lockup (white + black), isotype (white + black), color palette PDF, brand one-pager
- Never send raw Figma files or AI files — always exported, locked variants
- Include `BRAND-GUIDELINES.md` (this file) as PDF with the assets

## 8. Trademark notice

`Main Loop™` and the infinity loop isotype are trademarks of KRIEGER GLOBAL SLU. Pending USPTO and EUIPO clearance verification before launch. Any use of the brand by third parties requires written permission.
