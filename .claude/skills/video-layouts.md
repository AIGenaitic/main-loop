# Skill: Video Layouts (executive summary)

> Load this when implementing the `produce.ts` job, designing Pantheria merge requests, or working on video composition logic.
> For full specs, see `design-system/VIDEO-LAYOUTS.md`.

## Three formats, one daily

Every day Main Loop produces 3 videos, one of each format. The script writer assigns format based on story type:

| Story type | Format | Avatar |
|------------|--------|--------|
| Breaking | Format 1 (Split Horizontal) | Avatar A "The Anchor" |
| Hot take | Format 2 (Presenter in Corner) | Avatar B "The Analyst" |
| Top 3 / Versus / Analysis | Format 3 (Voiceover, no avatar) | None — uses ElevenLabs cloned voice |

Default if uncertain: Format 1.

## Universal output spec

- Resolution: **1080×1920** (9:16)
- Codec: H.264 MP4
- Audio: AAC 128kbps stereo, normalized to **-14 LUFS**
- Duration: 30-95 seconds (TikTok/Shorts optimal)
- Subtitles: burned in, mandatory

## Format 1 — Split Horizontal

**Composition**:
- Upper half (y=0 to y=960): b-roll 1:1 video, scaled 1.06×
- Central band (y=940 to y=980): isotype watermark + brand mark
- Lower half (y=960 to y=1920): presenter 1:1 video, scaled 1.06×

**Pantheria calls (in order)**:
1. `POST /talking-head` → presenter (1:1, audio-native, master prompt + script)
2. `POST /broll-video` → upper b-roll (1:1, no audio, scene description)
3. `POST /merge` → compose with subtitles, watermark, central band

## Format 2 — Presenter in Corner

**Composition**:
- Background: b-roll 9:16 full screen
- Foreground: presenter, chroma-keyed, ~270×360 px, position x=750 y=1280
- Watermark: top-right (presenter is bottom-right)

**Pantheria calls**:
1. `POST /talking-head` with **forced green background** in master prompt: *"Avatar standing in front of a flat solid green chroma key background, even studio lighting, no shadows."*
2. `POST /broll-video` (9:16 full screen)
3. `POST /merge` with `chroma_key: { source: "presenter", color: "green" }`

## Format 3 — Voiceover, No Avatar

**Composition**:
- Audio: ElevenLabs brand-cloned voice over the entire duration
- Visual: alternating b-roll videos (4-6s each) + animated still images (3-4s with Ken Burns), full screen 9:16
- No avatar visible at any point

**Pantheria calls**:
1. `POST /voice` → full voiceover audio (ElevenLabs cloned voice)
2. `POST /broll-video` × 2-3 (9:16, no audio, varied scenes)
3. `POST /broll-image` × 3-4 (9:16, varied prompts)
4. `POST /merge` with sequence definition + audio track + subtitles

## Subtitle specs (all formats)

- Font: Inter Bold 66px
- Color: `#F5F5F3` off-white
- Outline: 4px `#0A0A0B` carbon
- Position by format:
  - Format 1: y=950 (center band)
  - Format 2: y=1050 (above presenter)
  - Format 3: y=1025 (vertical center of safe zone)
- Max 2 lines, ~30 chars per line
- New segment every 2-3 seconds
- NO karaoke effect, NO color highlights, NO drop shadow

## Safe zones (memorize)

```
y=0       ──── top edge
          ▼ HAZARD ZONE (TikTok user, follow button) ▼
y=280     ──── start of safe zone
          
          SAFE ZONE for content
          
y=900     ──── ideal subtitle band start
y=1150    ──── ideal subtitle band end
          
          SAFE ZONE continues
          
y=1370    ──── end of safe zone
          ▼ HAZARD ZONE (caption, hashtags, share buttons) ▼
y=1920    ──── bottom edge
```

Anything important (faces, key text, presenter, key data) stays between **y=280 and y=1370**.

## Watermark spec

- Element: isotype only (white SVG)
- Size: 64×64 pixels
- Opacity: 70%
- Position by format:
  - Format 1: x=60, y=60 (top-left of upper half)
  - Format 2: x=956, y=60 (top-right, since presenter is bottom-right)
  - Format 3: x=956, y=60 (top-right)
- Margin from edges: 60px

## Quality gates (enforce in `produce.ts`)

Before a story moves from `producing` to `produced`, check:

```typescript
if (video.width !== 1080 || video.height !== 1920) fail('wrong_resolution');
if (video.duration < 30 || video.duration > 95) fail('wrong_duration');
if (!video.has_burned_subtitles) fail('no_subtitles');
if (!video.audio_normalized) fail('audio_not_normalized');
if (!video.has_watermark) fail('no_watermark');
if (video.fileSize > 287_000_000) fail('too_large_for_tiktok');
```

If any check fails, mark the story `failed` with reason, surface in admin for re-trigger.

## Implementation notes for Claude Code

- The Pantheria `/merge` endpoint accepts a JSON definition of scenes + audio + subtitles. Don't try to reimplement Creatomate logic in Main Loop — Pantheria owns it.
- The Pantheria merge response is async (returns job_id, polled). Wait for `status: completed` before moving on.
- Save the final video URL in `assets` table with `kind = 'final_merged_video'`.
- Update story status: `producing` → `produced` only after successful quality-gate pass.
