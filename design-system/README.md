# Main Loop — Design System

This folder is the visual identity source of truth. Everything Main Loop publishes (web, app, video overlays, social posts) draws from here.

## Index

- **`DESIGN-PRINCIPLES.md`** — the philosophy: what we are, what we are NOT
- **`BRAND-GUIDELINES.md`** — hard rules: logo usage, clearspace, what is forbidden
- **`COLOR-TOKENS.md`** — the 5-color palette with hex codes and use cases
- **`TYPOGRAPHY.md`** — Satoshi (primary) + Inter (UI) with weights and sizes
- **`ICONOGRAPHY.md`** — custom monoline icon system rules
- **`VIDEO-LAYOUTS.md`** — the 3 video formats spec (split, corner, voiceover) + safe areas

## Folder structure

```
design-system/
├── README.md (this file)
├── DESIGN-PRINCIPLES.md
├── BRAND-GUIDELINES.md
├── COLOR-TOKENS.md
├── TYPOGRAPHY.md
├── ICONOGRAPHY.md
├── VIDEO-LAYOUTS.md
├── logos/
│   ├── isotype-white.svg          # primary isotype, white on dark
│   ├── isotype-black.svg          # for light backgrounds
│   ├── isotype-cyan.svg           # accent variant
│   ├── lockup-horizontal-white.svg # isotype + wordmark, horizontal
│   ├── lockup-horizontal-black.svg
│   ├── lockup-vertical-white.svg   # secondary use only
│   ├── wordmark-white.svg
│   └── README.md
├── reference/
│   ├── branding-sheet-final.png    # the 10/10 brand sheet
│   └── README.md
├── fonts/
│   ├── README.md                   # how to download Satoshi (free, Fontshare) + Inter (Google Fonts)
│   └── (font files added by Gonzalo)
└── icons/
    ├── lightning.svg
    ├── trending-up.svg
    ├── chip.svg
    ├── robot.svg
    ├── rocket.svg
    ├── globe.svg
    ├── play.svg
    ├── arrow-up-right.svg
    ├── target.svg
    ├── dots-menu.svg
    ├── live-badge.svg
    ├── brackets.svg
    └── README.md
```

## How Claude Code uses this

When working on:
- **Web frontend** → reads `DESIGN-PRINCIPLES.md` + `COLOR-TOKENS.md` + `TYPOGRAPHY.md` + `ICONOGRAPHY.md`
- **Admin dashboard UI** → same as above
- **Video composition (Pantheria merge requests)** → reads `VIDEO-LAYOUTS.md`
- **Logo/branding placement** → reads `BRAND-GUIDELINES.md`

The corresponding `.claude/skills/design-system.md` is the executive summary that Claude loads automatically.

## Maintenance

Any visual change to the brand goes here first. If a new color is added, it goes in `COLOR-TOKENS.md` before any code uses it. If a new icon is needed, it goes in `icons/` as SVG before any component uses it.
