# Design Principles

Main Loop's visual identity is built on five non-negotiable principles. Every design decision must serve at least one. Decisions that violate any of them are rejected.

## 1. Editorial authority over decoration

Main Loop is a news brand, not a creator brand. Visual decisions communicate journalistic credibility before personality. Reference: Bloomberg Tech, The Information, Reuters — not Morning Brew, not lifestyle creators.

**Implications**:
- Tight typography with intentional spacing
- High contrast (carbon black + off-white) as the foundational palette
- Cyan as accent, not decoration
- No illustrations, no character mascots, no emojis
- Sharp edges over rounded "friendly" shapes

## 2. Tech-premium minimalism

Closer to Linear, Vercel, OpenAI, Stripe than to legacy news brands. Modern. Confident. Stripped to essentials.

**Implications**:
- Lots of breathing space (8px grid minimum, 16-32px standard, 64-128px for hero sections)
- Limited color palette (5 colors total, period)
- One typeface family for headlines (Satoshi), one for UI (Inter)
- No gradients except subtle atmospheric backgrounds
- No drop shadows on text or logos

## 3. Speed and clarity

The brand is "fast, clear, always one step ahead". Visual hierarchy must respect that.

**Implications**:
- Headlines do the work: large, bold, immediate
- Body text optimized for scanning, not reading linearly
- Icons reinforce, never replace, text labels
- Animations are functional (state changes, loading), never decorative
- Page weights kept low (Core Web Vitals matter for AdSense)

## 4. Cross-platform consistency

Main Loop appears on TikTok, YouTube Shorts, Instagram Reels, web, email, mockups. The brand must be instantly recognizable in all contexts.

**Implications**:
- The isotype (infinity loop) is the signature element — it goes everywhere
- Same color tokens used in video overlays, web, email
- Same typography family used in web and video subtitles
- Watermark `@mainloopnews` on every video (subtle, never intrusive)
- Logo lockups have defined clearspace and minimum sizes

## 5. Cold over warm

Main Loop is not friendly. It is incisive. The visual language reflects that.

**Implications**:
- Backgrounds skew dark (carbon `#0A0A0B`) by default
- Cyan is electric, not pastel; red is alert, not playful
- Imagery (b-roll) tends toward technological, urban, nighttime, compute infrastructure
- No yellows, no warm orange, no soft pinks, no skin-tone backgrounds
- Tone of voice in copy matches: direct, sharp, occasionally contrarian

## Anti-patterns to AVOID

If any of these appear in a Claude Code generation, reject and rewrite:

- ❌ Gradients on text or logo
- ❌ Drop shadows on text
- ❌ Rounded corners >8px on cards
- ❌ Emojis in UI or copy
- ❌ More than 2 typefaces visible at once
- ❌ Color outside the 5-color palette
- ❌ Icons with multiple stroke weights mixed
- ❌ Stock photography of generic "AI brain" or "abstract data"
- ❌ Comic Sans or any handwritten typeface
- ❌ Animated transitions slower than 200ms
