# INTEGRATION FLOW — End-to-end of one news video

> Reference document for both projects' Claude Code sessions.
> Read this when implementing the `produce.ts` job in Main Loop.

---

## The big picture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         MAIN LOOP                                    │
│                                                                      │
│   06:00 UTC — INGEST                                                 │
│      RSS feeds → raw_items                                           │
│                                                                      │
│   06:15 UTC — SCORE                                                  │
│      Claude API scores raw_items, top 3-5 promoted to stories        │
│                                                                      │
│   06:30 UTC — SCRIPT                                                 │
│      Claude API writes hook + script + article + b-roll prompts      │
│      Script writer assigns format (1, 2 or 3) per story              │
│      Saves to assets table                                           │
│                                                                      │
│   06:45 UTC — PRODUCE (orchestrates Pantheria)                       │
│      Calls Pantheria via HTTP for each generation step               │
│      ↓                                                               │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                       Authorization: Bearer PANTHERIA_SERVICE_TOKEN
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         PANTHERIA                                    │
│                                                                      │
│   /api/internal/v1/talking-head  (Format 1, 2)                       │
│      → Veo 3.1 image-to-video, audio-native, 1080×1920               │
│                                                                      │
│   /api/internal/v1/voice  (Format 3)                                 │
│      → ElevenLabs cloned voice                                       │
│                                                                      │
│   /api/internal/v1/broll-image  ×N                                   │
│      → Flux Pro Ultra                                                │
│                                                                      │
│   /api/internal/v1/broll-video  ×N                                   │
│      → Veo 3.1 silent                                                │
│                                                                      │
│   /api/internal/v1/merge                                             │
│      → Creatomate composes final 1080×1920 MP4 with subs + watermark │
│                                                                      │
│   /api/internal/v1/jobs/{id}                                         │
│      → Status (polled by Main Loop)                                  │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         MAIN LOOP (resumes)                          │
│                                                                      │
│   Story status → produced                                            │
│                                                                      │
│   08:00 UTC — REVIEW (manual, first 4 weeks)                         │
│      Gonzalo approves in /admin/stories/{id}                         │
│                                                                      │
│   12:00 UTC — PUBLISH                                                │
│      → TikTok (manual via TikTok Studio first 4 weeks, then API)     │
│      → YouTube Shorts (Data API)                                     │
│      → Instagram Reels (Graph API)                                   │
│      → Web (NewsArticle schema, AdSense)                             │
│                                                                      │
│   Hourly — METRICS SYNC                                              │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Detailed sequence by format

### Format 1 — Split Horizontal (Breaking news)

```
1. POST /api/internal/v1/talking-head
   Body: { avatar_image_url, script, master_prompt,
           aspect_ratio: "1:1", duration_seconds: 8 }
   → Returns: { job_id: "ph_job_th_...", status: "queued" }

2. POST /api/internal/v1/broll-video  (parallel with #1)
   Body: { prompt, aspect_ratio: "1:1", duration_seconds: 8 }
   → Returns: { job_id: "ph_job_br_...", status: "queued" }

3. Poll both job_ids every 30s until both completed.
   Save asset URLs.

4. POST /api/internal/v1/merge
   Body: {
     scenes: [
       { type: "broll", source_url: <br_url>,
         position: { x:0, y:0, w:1080, h:960 }, scale: 1.06 },
       { type: "talking_head", source_url: <th_url>,
         position: { x:0, y:960, w:1080, h:960 }, scale: 1.06 }
     ],
     subtitles: "auto",
     watermark: { url: <isotype_url>, position: "top-left" },
     output: { width: 1080, height: 1920 }
   }
   → Returns job_id, poll until completed.
```

### Format 2 — Presenter in Corner (Hot take)

```
1. POST /api/internal/v1/talking-head
   Body: {
     avatar_image_url, script,
     master_prompt: "<persona description> Avatar standing in front of a
                     flat solid green chroma key background, even studio
                     lighting, no shadows, the green background fills the
                     entire frame behind the person.",
     aspect_ratio: "1:1", duration_seconds: 8
   }

2. POST /api/internal/v1/broll-video
   Body: { prompt, aspect_ratio: "9:16", duration_seconds: 8 }

3. Poll both, save URLs.

4. POST /api/internal/v1/merge
   Body: {
     scenes: [
       { type: "broll", source_url: <br_url>,
         position: { x:0, y:0, w:1080, h:1920 } },
       { type: "talking_head", source_url: <th_url>,
         position: { x:750, y:1280, w:270, h:360 },
         chroma_key: { color: "green" } }
     ],
     subtitles: "auto",
     watermark: { url: <isotype_url>, position: "top-right" },
     output: { width: 1080, height: 1920 }
   }
```

### Format 3 — Voiceover (Top 3 / Versus / Analysis)

```
1. POST /api/internal/v1/voice
   Body: { text: <full_script>, voice_id: <brand_voice_id>,
           model: "multilingual_v2" }
   → Returns: audio_url (likely sync, fast)

2. POST /api/internal/v1/broll-video  ×2
   Each: { prompt, aspect_ratio: "9:16", duration_seconds: 5 }

3. POST /api/internal/v1/broll-image  ×4
   Each: { prompt, aspect_ratio: "9:16" }

4. Poll all jobs, save URLs.

5. POST /api/internal/v1/merge
   Body: {
     scenes: [
       { type: "broll", source_url: video1, duration_seconds: 5 },
       { type: "image", source_url: img1, duration_seconds: 4 },
       { type: "broll", source_url: video2, duration_seconds: 5 },
       { type: "image", source_url: img2, duration_seconds: 4 },
       { type: "image", source_url: img3, duration_seconds: 4 },
       { type: "image", source_url: img4, duration_seconds: 4 }
     ],
     audio_url: <voice_url>,        // override scene audio
     subtitles: { text: <full_script>, sync: "auto" },
     watermark: { url: <isotype_url>, position: "top-right" },
     output: { width: 1080, height: 1920 }
   }
```

---

## Cost reference (per video)

Based on Pantheria's `flow-costs.ts` (1 credit ≈ $0.05 at Scale plan):

| Format | Composition | Credits | Approx $ |
|--------|-------------|---------|----------|
| Format 1 | 1× talking-head + 1× broll-video + 1× merge | ~21 | ~$1.05 |
| Format 2 | 1× talking-head + 1× broll-video + 1× merge | ~21 | ~$1.05 |
| Format 3 | 1× voice + 2× broll-video + 4× broll-image + 1× merge | ~25 | ~$1.25 |

**Total monthly** (3 videos/day × 30 days): ~2,000 credits = **~$100/month** in Pantheria credits.

---

## Failure modes and Main Loop handles

| Failure | Detection | Response |
|---------|-----------|----------|
| Pantheria returns 401 | bearer invalid | Alert Gonzalo, halt new jobs |
| 5xx on submit | call fails | Retry exponential backoff (max 3) |
| Job stuck >10min in `processing` | poll loop timeout | Mark `failed`, surface in admin |
| Returns `failed` status | poll | Surface in admin, allow manual re-trigger |
| All retries exhausted | counter | Mark story `failed`, alert Gonzalo, do NOT block other stories |
| 402 Pantheria credits exhausted | response code | Pause production, daily alert until topped up |

---

## Data flow inside Main Loop

```
raw_items
    ↓ (score.ts)
scored_items
    ↓ (top promoted)
stories (status='draft')
    ↓ (script.ts)
stories (status='script_ready')
    ↓ + assets (kind='script', 'hook', 'article')
    ↓ (produce.ts)
stories (status='producing')
    ↓ + pantheria_jobs (one per Pantheria call)
    ↓ (poll.ts every 30s)
    ↓ + assets (kind='broll_image', 'broll_video', 'talking_head_video')
    ↓ (when all done, trigger merge)
    ↓ + pantheria_jobs (kind='final_merged_video')
stories (status='produced')
    ↓ (manual review first 4 weeks)
stories (status='approved')
    ↓ (publish.ts)
stories (status='published')
    ↓ + publications (per platform)
    ↓ (metrics.ts hourly)
    ↓ + publication_metrics
```

Each transition is logged in `runs` table. Costs logged in `costs` table.

---

**End of INTEGRATION-FLOW.md.**
