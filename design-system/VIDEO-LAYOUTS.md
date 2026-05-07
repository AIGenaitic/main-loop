# Video Layouts

Main Loop publishes 3 video formats. One of each per day = 3 videos daily, distributed to TikTok + YT Shorts + IG Reels + Web.

All videos are **9:16 vertical, 1080×1920 pixels**, MP4, H.264, audio AAC 128kbps stereo, normalized to -14 LUFS.

## Format 1 — Split Horizontal (Breaking news)

**Use for**: Breaking news. The viewer sees what's happening AND the presenter explaining it.

### Layout

```
┌────────────────────────┐  y=0
│                        │
│                        │
│   B-roll 1:1 (Veo)     │  Upper half: 1080×960
│   scaled 1.06× to fill │  Source: 1080×1080 image-to-video, scaled
│                        │
│                        │
│                        │
├════════════════════════┤  y=960  (central band, brand mark + subtitles area)
│                        │
│                        │
│   Presenter 1:1 (Veo)  │  Lower half: 1080×960
│   audio-native talking │  Source: 1080×1080 talking-head, scaled
│                        │
│                        │
│                        │
└────────────────────────┘  y=1920
```

### Generation requests

1. **Upper b-roll**: `POST /api/internal/v1/broll-video` with `aspect_ratio: "1:1"`, prompt describes the news visuals (e.g., "OpenAI office, tech employees, dimly lit conference room, cinematic")
2. **Lower presenter**: `POST /api/internal/v1/talking-head` with `aspect_ratio: "1:1"`, avatar reference image, master prompt + script, `generate_audio: true`

### Composition (Pantheria merge / Creatomate)

- Upper layer: b-roll video positioned at `y=0`, scaled to `1.06×` to fill 1080×960 with minor vertical crop
- Lower layer: presenter video positioned at `y=960`, scaled `1.06×` same way
- Center band at `y=940-980` (40px tall): solid Carbon `#0A0A0B` with the **isotype watermark** centered (24×24 white, 70% opacity)
- Subtitles: positioned over the boundary area, see Subtitles section below

### Watermark

Isotype `64×64`, white, 70% opacity, top-left of upper half: position `x=60, y=60`.

---

## Format 2 — Presenter in Corner (Hot take)

**Use for**: Hot takes, opinion pieces, contrarian analysis. The presenter's face gives personality while the b-roll shows what they're discussing.

### Layout

```
┌────────────────────────┐  y=0
│                        │
│                        │
│                        │
│   B-roll 9:16 (Veo)    │  Full screen: 1080×1920
│   pantalla completa    │
│                        │
│                        │
│                        │
│                        │
│                ┌─────┐ │  y=1280
│                │PRES │ │  Presenter chroma-keyed
│                │     │ │  Position: bottom-right corner
│                │     │ │  Size: ~270×360 (25% height)
│                │     │ │  Margin from edges: 60px
│                └─────┘ │  y=1640
└────────────────────────┘  y=1920
```

### Generation requests

1. **B-roll background**: `POST /api/internal/v1/broll-video` with `aspect_ratio: "9:16"`, prompt describes scene
2. **Presenter (chroma key)**: `POST /api/internal/v1/talking-head` with **forced green background**:
   - Master prompt explicitly includes: *"Avatar standing in front of a flat solid green chroma key background, even studio lighting, no shadows, the green background fills the entire frame behind the person."*
   - `aspect_ratio: "1:1"`, `generate_audio: true`
   - Pantheria returns video with green background

### Composition (Pantheria merge)

- Background layer: b-roll video at full canvas (1080×1920)
- Foreground layer: presenter video with **chroma key applied** in Creatomate (key out green channel)
- Position presenter cutout at: `x=750, y=1280` (bottom-right)
- Scale presenter to: `~270×360 px` (~25% screen height)

### Watermark

Top-right of canvas: position `x=956, y=60` (since presenter is bottom-right, watermark is top-right).

### Fallback if chroma key gives artifacts

After 20 test videos, evaluate quality. If hair/edges show green spillage:
- Migrate to dedicated background-removal flow (to be added to Pantheria: `POST /api/internal/v1/remove-bg`)
- Implementation: Bria RMBG or Robust Video Matting via fal.ai

For v1, accept slight imperfections at this small size.

---

## Format 3 — Voiceover, No Avatar (Top 3 / Versus / Analysis)

**Use for**: Top 3 of the day, Versus comparisons, deep analysis. Focus on data and visuals, not on a presenter.

### Layout

```
┌────────────────────────┐  y=0
│                        │
│                        │
│                        │
│                        │
│   Mixed b-roll         │  Full screen: 1080×1920
│   (videos + images)    │  Each scene 4-6 seconds
│   sequenced            │
│                        │
│                        │
│                        │
│                        │
│                        │
│                        │
│                        │
└────────────────────────┘  y=1920
```

### Generation requests

1. **Voice (full track)**: `POST /api/internal/v1/voice` with brand-cloned ElevenLabs voice, full script as text, return audio file (~60-90 seconds)
2. **B-roll videos** (2-3 clips): `POST /api/internal/v1/broll-video` with `aspect_ratio: "9:16"`, prompts describe each scene
3. **B-roll images** (3-4 stills): `POST /api/internal/v1/broll-image` with `aspect_ratio: "9:16"`, prompts describe each visual

### Composition (Pantheria merge)

- Audio track: ElevenLabs voiceover, sequenced over the whole video
- Visual sequence: alternates b-roll videos (4-6s each) and animated stills (Ken Burns effect, 3-4s each)
- Total visual duration matches voiceover length exactly
- Smooth crossfades (200ms) between scenes
- No avatar visible at any moment

### Watermark

Top-right: position `x=956, y=60`.

---

## Subtitles (all 3 formats)

Subtitles are **mandatory and burned in**. 85% of TikTok/Reels/Shorts viewers watch with sound off. No subtitles = no retention.

### Style

| Property | Value |
|----------|-------|
| Font family | Inter Bold |
| Font weight | 700 |
| Font size | 66px (relative to 1080×1920) |
| Color | `#F5F5F3` (off-white) |
| Outline | 4px `#0A0A0B` (carbon) |
| Drop shadow | None |
| Line spacing | 1.2× |
| Letter spacing | 0 |
| Text alignment | Center |
| Mixed case | Sentence case (NOT all caps) |
| Animation | Static (no karaoke word-by-word, no fade-in tricks) |
| Max lines visible | 2 |
| Max chars per line | ~30 |
| Frame rate | New segment every 2-3 seconds max |

### Position by format

| Format | X (center) | Y (vertical position on canvas) |
|--------|------------|----------------------------------|
| 1 — Split Horizontal | 540 | 950 (over the central band) |
| 2 — Presenter in Corner | 540 | 1050 (slightly above presenter, in safe zone) |
| 3 — Voiceover | 540 | 1025 (true vertical center of safe zone) |

### Safe zones (universal across formats)

Platform UIs cover certain pixel ranges. Subtitles MUST stay inside the safe zone:

```
y=0 ────────────────────────  ← top edge
       UI HAZARD ZONE           (TikTok user, follow button, IG handle bar)
       0 to 280 pixels
       
y=280 ──────────────────────  ← top of safe zone for content
       
       
       SAFE CONTENT ZONE
       y=280 to y=1370
       
       SUBTITLE BAND
       (positioned within this range based on format)
       y=900 to y=1150 ideal
       
       
y=1370 ─────────────────────  ← bottom of safe zone for content
       
       UI HAZARD ZONE
       y=1370 to y=1920          (TikTok caption, hashtags, share buttons,
                                   IG comment field, YT description)
       550 pixels of overlay
y=1920 ─────────────────────  ← bottom edge
```

**Anything important (faces, key text, presenter, key data) MUST be in the safe zone (y=280 to y=1370).**

The hazard zones can have b-roll visuals (the viewer sees something there), but never anything critical.

### Subtitle generation

Pantheria's `/api/internal/v1/merge` endpoint accepts `subtitles: "auto"` parameter. Internally it uses Whisper to transcribe the audio track, then Creatomate burns the subtitles in with the style above.

For Format 3 (where the voice is ElevenLabs with the script we already wrote), pass `subtitles: { text: <script_text>, sync: "auto" }` to skip transcription and use exact text — better accuracy.

---

## Format selection logic

The script writer (Claude API in The Loop's worker) decides format based on the story type:

```
if story.format === 'breaking':
    → Format 1 (Split Horizontal) + Avatar A "The Anchor"
elif story.format === 'hot_take':
    → Format 2 (Presenter in Corner) + Avatar B "The Analyst"
elif story.format === 'top_3' or 'versus' or 'analysis':
    → Format 3 (Voiceover, no avatar) + ElevenLabs cloned voice
```

If the worker can't determine format from the source, default to Format 1.

---

## Quality gates (enforced before publish)

The video must pass all of these before status becomes `produced`:

- [ ] Resolution exactly 1080×1920
- [ ] Duration 30-95 seconds (TikTok/Shorts optimal range)
- [ ] Subtitles burned in and within safe zone
- [ ] Audio normalized to -14 LUFS
- [ ] Watermark `@mainloopnews` visible (subtle, in correct corner per format)
- [ ] No copyrighted music, no copyrighted footage
- [ ] First 2 seconds: hook + visual punch
- [ ] File size under 287 MB (TikTok upload limit)
- [ ] No black frames, no glitches, no audio dropouts

If any check fails, the video is marked `failed` and shown to admin for re-trigger.
