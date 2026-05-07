# Logos

This folder holds the SVG logo files for Main Loop.

## ⚠️ Placeholder isotype

The current `isotype-white.svg` is a programmatic approximation of the infinity loop shown in the brand sheet. It is **NOT pixel-perfect** to the original ChatGPT-generated design.

For production-grade assets, you have three options:

### Option A — Use Figma to trace the brand sheet (recommended, 30 minutes)

1. Import `design-system/reference/branding-sheet-final.png` into Figma
2. Use the Pen tool to trace the isotype precisely
3. Export as SVG at 200×100 viewBox
4. Replace the placeholder files in this folder

### Option B — Ask Claude Code to redraw it from the reference

After the project is bootstrapped, prompt Claude Code:

```
Read design-system/reference/branding-sheet-final.png. Redraw the isotype
(infinity loop) as a clean SVG at viewBox 200×100, stroke 14, currentColor.
Refine the curves to match the original exactly. Output to
design-system/logos/isotype-white.svg, replacing the placeholder.
Then create black, cyan, and color variants.
```

### Option C — Hire a designer (1 hour, ~50€)

Send them the brand sheet PNG and ask for the SVG vectorial. Fastest path to perfection.

## Files in this folder

| File | Status | Use |
|------|--------|-----|
| `isotype-white.svg` | ⚠️ placeholder | White on dark backgrounds |
| `isotype-black.svg` | TODO | Black on light backgrounds |
| `isotype-cyan.svg` | TODO | Accent variant on cyan block |
| `lockup-horizontal-white.svg` | TODO | Primary brand mark, white |
| `lockup-horizontal-black.svg` | TODO | Primary brand mark, black |
| `lockup-vertical-white.svg` | TODO | Secondary stacked mark |
| `wordmark-white.svg` | TODO | Wordmark only, white |
| `wordmark-black.svg` | TODO | Wordmark only, black |

## Wordmark generation

Wordmarks ("MAIN LOOP" in Satoshi Black uppercase) can be generated programmatically once Satoshi is downloaded into `design-system/fonts/`.

The horizontal lockup is the **primary brand mark** for all uses except square avatars and very narrow vertical spaces. Vertical lockup is secondary use only.

## Watermark variant for video

For burned-in video watermarks, export the isotype at:
- 64×64 px (PNG, transparent background)
- White stroke
- 70% opacity baked in (or apply opacity in Creatomate)

Save as `design-system/logos/isotype-watermark.png` once generated.
