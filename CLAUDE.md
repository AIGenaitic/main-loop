# MAIN LOOP — Master Project Document

> **Read this entire document before writing any code. This is the single source of truth.**
> **Last updated**: 2026-05-07

---

## 0. TL;DR

**Main Loop** is an automated AI/Tech news multi-channel media brand. Daily AI-generated video news segments distributed to TikTok, YouTube Shorts, Instagram Reels, and a SEO-optimized web hub. Monetized via TikTok Creator Rewards + YouTube Partner Program (Shorts) + AdSense/Mediavine on the web + brand deals at scale.

**Key architectural decision**: Main Loop does NOT integrate with generation APIs (Veo, Higgsfield, ElevenLabs, etc.) directly. All media generation is delegated to **Pantheria** (sister project) via an internal authenticated HTTP API. Main Loop is a publisher/orchestrator; Pantheria is the production engine.

- **Brand name**: Main Loop
- **Handle (universal)**: `@mainloopnews`
- **Domain**: mainloop.news
- **Email**: mainloopnews@gmail.com
- **Owner**: Gonzalo (KRIEGER GLOBAL SLU, Murcia, Spain)
- **Language**: English only (US/UK audience)
- **Sister project**: Pantheria (pantheria.ai) — production engine
- **North Star metric (NSM)**: Total monthly views across all platforms
- **Revenue model**: ad rev share + brand deals + funnel to Pantheria
- **Tagline**: "The main loop of AI news."
- **Descriptor**: "AI, tech and startups. Fast, clear, always one step ahead."

---

## 1. Document index

This project's knowledge is split across multiple documents:

- **`CLAUDE.md`** (this file) — overall architecture and decisions
- **`PANTHERIA-CHANGES.md`** — changes to apply in Pantheria repo (separate)
- **`INTEGRATION-FLOW.md`** — end-to-end flow of one video
- **`CLAUDE-CODE-PROMPTS.md`** — executable prompts for Claude Code
- **`design-system/`** — visual identity, brand guidelines, logos, fonts, icons
- **`.claude/skills/`** — domain-specific knowledge modules for Claude Code

Always check `design-system/README.md` and `.claude/skills/` when working on visual or domain-specific tasks.

---

## 2. Editorial Identity

### 2.1 Brand voice (the 70/20/10 formula)

- **70% — Tech bro enthusiastic + dramatization** (MKBHD + "this changes everything" + TikTok pacing)
  - "OpenAI just killed ___", "This is scary.", "Apple is WAY behind.", "NVIDIA just made history."
- **20% — Analytical contrarian** (insider knowledge, strong opinions)
  - "Everyone's talking about X, but nobody gets Y.", "The REAL reason OpenAI did this."
- **10% — Dry humor / tech sarcasm**
  - "Google launched another AI nobody asked for.", "OpenAI every week:"

Detailed editorial rules: see `.claude/skills/editorial-voice.md`.

### 2.2 Hard rules

- ALWAYS English (no Spanish in main channel)
- ALWAYS hook in the first 8 words
- ALWAYS take a stance — never neutral wire-service tone
- NEVER copy article text verbatim; rewrite as commentary/analysis
- NEVER cover topics outside AI / frontier tech / big tech moves
- NEVER cover politics, crypto pump/dumps, celebrity drama
- AVOID stock footage clichés (server racks, generic robot hands)
- AVOID lazy buzzwords ("game-changing", "revolutionary")

### 2.3 Format inventory

1. **Breaking** — single news item, 30-45s — uses Format 1 (split horizontal)
2. **Hot take** — contrarian opinion, 45-75s — uses Format 2 (presenter in corner)
3. **Top 3 / Versus / Analysis** — 60-90s — uses Format 3 (voiceover, no avatar)
4. **Demo reaction** — react to a new model/tool's output, 45-60s
5. **Weekly recap** — Sunday best-of, 90s, slightly higher production

Video format specs: see `design-system/VIDEO-LAYOUTS.md` and `.claude/skills/video-layouts.md`.

---

## 3. Avatar System (delegated to Pantheria)

### 3.1 Casting

- **Avatar A — "The Anchor"**: 28-35 yo, polished, urban, tech-forward. Use for Breaking + Top 3.
- **Avatar B — "The Analyst"**: 30-40 yo, more academic vibe, glasses, calmer energy. Use for Hot take + Versus.
- **Avatar C — "The Comedian"** (phase 2): for the 10% humor format.

### 3.2 Avatar identity construction

We use Veo 3.1 audio-native (single call, no separate ElevenLabs for talking-head). Avatar identity comes from:

1. **Reference image**: generated once via Pantheria's Higgsfield Soul flow. Stored in R2 under `avatars/mainloop/{avatar_id}/reference.png`.
2. **Master prompt**: fixed text describing appearance, voice tone, accent, energy, vocabulary, mannerisms. Stored in `packages/shared/prompts/avatars/{avatar_id}.md`.

Concatenated with each script for every Veo call. Consistency = same prompt + same reference image.

### 3.3 Avatar lifecycle

1. Define persona → markdown file in `packages/shared/prompts/avatars/`.
2. UGC-style image prompt → Pantheria `/api/internal/v1/avatar-image` → reference image.
3. Lock reference image URL in `avatars` table.
4. Generate 5 test videos to validate consistency.
5. If passes, promote to active. If not, iterate the master prompt.

---

## 4. Technical Architecture

### 4.1 Stack

- **Frontend**: Next.js 14 App Router, TypeScript, Tailwind, shadcn/ui (single app, with `(public)` and `(admin)` route groups)
- **Database**: Supabase (separate project from Pantheria)
- **Storage**: Cloudflare R2 (separate bucket from Pantheria)
- **Cron / long jobs**: Railway worker
- **Cron scheduler**: Vercel Cron triggers a webhook → Railway worker via QStash
- **Queue**: Upstash QStash
- **Auth**: Basic Auth via middleware (single admin password in env var, NO Supabase Auth, NO RLS, NO user tables)
- **Hosting**: Vercel (web), Railway (worker)

### 4.2 The CRITICAL principle: Pantheria is a black box

Main Loop NEVER calls Veo / Higgsfield / ElevenLabs / Kling / Flux / HeyGen / Latentsync / Creatomate directly. Only Pantheria's flow names:

| Pantheria flow (HTTP) | Main Loop uses for |
|-----------------------|---------------------|
| `POST /api/internal/v1/talking-head` | Avatar speaking news script (Veo 3.1 audio-native) |
| `POST /api/internal/v1/voice` | ElevenLabs voiceover for Format 3 (no avatar) |
| `POST /api/internal/v1/broll-image` | B-roll image (Flux/Nano Banana) |
| `POST /api/internal/v1/broll-video` | B-roll video (Veo/Kling silent) |
| `POST /api/internal/v1/avatar-image` | Avatar reference image (Higgsfield) |
| `POST /api/internal/v1/merge` | Final 9:16 1080×1920 MP4 with subtitles (Creatomate) |
| `GET /api/internal/v1/jobs/{id}` | Job status (polling) |
| `GET /api/internal/v1/health` | Token validation |

Provider changes inside Pantheria → Main Loop's code does NOT change.

Full integration details: see `.claude/skills/pantheria-client.md` and `INTEGRATION-FLOW.md`.

### 4.3 Authentication with Pantheria

- Service token: `Authorization: Bearer <PANTHERIA_SERVICE_TOKEN>`
- Token in env var only.
- Pantheria validates against its `service_tokens` table.

### 4.4 Billing model

Main Loop uses an internal Pantheria account `the-loop-internal@pantheria.ai` with Scale plan + pre-loaded credits or unlimited-users allowlist. Costs tracked inside Pantheria's `usage_events`. Main Loop logs the costs in its own `costs` table for analytics.

### 4.5 Repository layout

```
mainloop/
├── CLAUDE.md
├── PANTHERIA-CHANGES.md
├── INTEGRATION-FLOW.md
├── CLAUDE-CODE-PROMPTS.md
├── README.md
├── .env.example
├── .claude/
│   └── skills/
│       ├── editorial-voice.md
│       ├── design-system.md
│       ├── video-layouts.md
│       ├── pantheria-client.md
│       └── seo-articles.md
├── design-system/
│   ├── README.md
│   ├── DESIGN-PRINCIPLES.md
│   ├── BRAND-GUIDELINES.md
│   ├── COLOR-TOKENS.md
│   ├── TYPOGRAPHY.md
│   ├── ICONOGRAPHY.md
│   ├── VIDEO-LAYOUTS.md
│   ├── logos/                    # SVG logos (isotype + wordmark variants)
│   ├── reference/                # PNG reference sheets
│   ├── fonts/                    # Satoshi + Inter (downloaded from Fontshare/Google Fonts)
│   └── icons/                    # custom monoline SVG icons
├── apps/
│   ├── web/                      # Next.js: public site + admin routes
│   │   ├── app/
│   │   │   ├── (public)/         # /, /articles/[slug], /about
│   │   │   └── (admin)/admin/    # /admin/runs, /admin/stories, etc.
│   │   ├── middleware.ts         # Basic auth for /admin/*
│   │   └── components/
│   └── worker/                   # Railway worker — cron jobs
│       ├── jobs/
│       │   ├── ingest.ts
│       │   ├── score.ts
│       │   ├── script.ts
│       │   ├── produce.ts
│       │   ├── poll.ts
│       │   ├── publish.ts
│       │   └── metrics.ts
│       └── lib/
│           └── pantheria/        # Pantheria client SDK
└── packages/
    ├── shared/
    │   ├── prompts/
    │   │   ├── avatars/
    │   │   ├── relevance-scorer.md
    │   │   ├── hook-writer.md
    │   │   ├── script-writer.md
    │   │   └── article-writer.md
    │   └── types/
    ├── db/                       # Supabase migrations
    └── connectors/               # tiktok, youtube, instagram clients
```

### 4.6 Database schema (core tables)

```sql
-- ingestion
sources             (id, name, type, url, active, priority)
raw_items           (id, source_id, external_id, title, url, summary, published_at, raw_payload, ingested_at)

-- scoring & selection
scored_items        (id, raw_item_id, relevance_score, virality_score, category, dedupe_hash, claude_reasoning, scored_at)
stories             (id, scored_item_id, format, status, avatar_id, schedule_for, created_at, updated_at)

-- avatars
avatars             (id, name, role, reference_image_url, master_prompt_path, active)

-- assets & jobs
assets              (id, story_id, kind, url, pantheria_job_id, metadata, created_at)
pantheria_jobs      (id, story_id, asset_kind, pantheria_job_id, status, polled_at, completed_at, error, cost_credits)

-- publications & metrics
publications        (id, story_id, platform, external_id, url, posted_at)
publication_metrics (id, publication_id, captured_at, views, likes, comments, shares, saves,
                     watch_time_seconds, completion_rate, ctr, follows_gained, revenue_estimate_usd)

-- operational
runs                (id, job, status, duration_ms, error, started_at, ended_at, metadata jsonb)
costs               (id, story_id, source, units, cost_usd, recorded_at)
```

### 4.7 Pipeline (cron-driven)

```
06:00 UTC — INGEST → raw_items
06:15 UTC — SCORE → top stories promoted
06:30 UTC — SCRIPT → script + article + b-roll prompts saved as assets
06:45 UTC — PRODUCE → orchestrate Pantheria calls (talking-head, broll, etc.)
Every 30s — POLL → check Pantheria jobs, trigger merge when ready
08:00 UTC — REVIEW (manual first 4 weeks, then auto-approve if quality stable)
12:00 UTC — PUBLISH → TikTok + YT Shorts + IG Reels + Web
Hourly — METRICS SYNC
```

Full pipeline detail: see `INTEGRATION-FLOW.md`.

---

## 5. Admin Dashboard (real-time monitoring from day 1)

CRITICAL. NOT optional. Pages required at launch:

- **`/admin/runs`** — Live cron job stream (realtime via Supabase subscriptions)
- **`/admin/stories`** — Kanban board: draft → script_ready → producing → produced → approved → publishing → published → failed
- **`/admin/stories/{id}`** — Story detail with preview, asset playback, costs, approve/reject buttons
- **`/admin/publications`** — What's live + metrics
- **`/admin/dashboard`** — Home with daily summary + alerts

Manual override capabilities at every critical point: re-run jobs, re-generate assets, edit scripts pre-production, force publish/unpublish, skip story.

Studio analytical layer (cross-video patterns, recommendations, auto-tuning) is Phase 6+, not day 1.

---

## 6. Editorial Quality Gates

### 6.1 Script gate (before PRODUCE)
- Hook in first 8 words / 80-200 words / specific names + numbers / takeaway ending / no banned phrases / 70/20/10 self-check

### 6.2 Article gate (before publish)
- 800-1200 words original / max 1 quote <15 words / NewsArticle schema / 2+ internal links / external link to source / avatar-named byline / Pantheria-generated featured image

### 6.3 Video gate (before publish)
- Subtitles burned in / 9:16 1080×1920 / audio normalized / watermark visible / hook in first 2 seconds / no copyrighted music

---

## 7. Distribution

### 7.1 Per-platform setup

- **YouTube Shorts**: YouTube Data API v3 from day 1. Native scheduling. No audit required.
- **Instagram Reels**: Graph API from day 1. Requires Creator account + Facebook Page link.
- **TikTok**:
  - Phase 1 (weeks 1-4): Manual via TikTok Studio (free, native scheduler, no audit)
  - Phase 2 (after API approval, weeks 5-8): Content Posting API. Submit app for review in parallel from week 1.
- **Web**: Next.js ISR with NewsArticle schema, AdSense slots.

### 7.2 Posting frequency

3 videos/day, 1 of each format, distributed to all 4 platforms = 12 publications/day.

Random ±15min jitter on schedules to avoid TikTok's automated-pattern detection.

---

## 8. Monetization

| Phase | Trigger | Active monetization |
|-------|---------|---------------------|
| 0 — Launch | 0 followers | None |
| 1 — Eligibility | 10K TikTok / 1K + 4K hours YT | TikTok Creator Rewards, YT Partner |
| 2 — AdSense | Web 10K visits/month | Google AdSense |
| 3 — Premium ads | Web 50K visits/month | Ezoic → Mediavine |
| 4 — Brand deals | 100K followers | Direct sponsorships |
| 5 — Scale | 500K+ aggregate | Full agency rep + Mediavine/Raptive |

Pantheria funnel: every video description and web article includes "Made with Pantheria" + link.

---

## 9. Operating Principles for Claude Code

1. Read this CLAUDE.md fully every session.
2. Read relevant `.claude/skills/*.md` for domain-specific tasks.
3. Read `design-system/*.md` before any UI/visual work.
4. One step at a time. Confirm with Gonzalo before major moves.
5. Never simplify implementations. Split files when they exceed 300 lines.
6. All API routes use `export const dynamic = 'force-dynamic'`.
7. All env vars in `.env.example` with comments.
8. All secrets via env vars only.
9. Form state in admin persists via localStorage.
10. Logging: every cron job logs to `runs` table.
11. Idempotency: every job safe to re-run.
12. Error handling: never swallow errors. Retry with backoff or push to dead-letter for human review.
13. Cost awareness: log `costs` per story.
14. Main Loop NEVER calls non-Pantheria generation APIs directly. If Claude Code is about to import Veo/HeyGen/ElevenLabs/etc. SDKs → STOP, reroute through Pantheria.

---

## 10. Phases & Milestones

### Phase 0 — Foundations (Week 1)
- [ ] Repo created, Next.js + worker scaffolded
- [ ] Supabase project + schema deployed
- [ ] R2 bucket + signed URL flow
- [ ] DNS for mainloop.news set up in Cloudflare
- [ ] `design-system/` populated with logos, fonts, icons
- [ ] Pantheria service token generated (after PANTHERIA-CHANGES.md applied there)
- [ ] Admin dashboard skeleton with Basic Auth

### Phase 1 — Ingestion & Scoring (Week 2)
- [ ] RSS connectors for 10 sources
- [ ] Claude relevance + virality scoring
- [ ] Dedupe logic
- [ ] `/admin/runs` page live with realtime updates
- [ ] Daily report email

### Phase 2 — Script + Avatar (Week 3)
- [ ] Master prompts for Avatar A and B locked
- [ ] Reference images generated via Pantheria and saved to R2
- [ ] Script writer + article writer prompts tested on 20 stories
- [ ] `/admin/stories` kanban functional

### Phase 3 — Production via Pantheria (Week 4)
- [ ] Pantheria client SDK in `apps/worker/lib/pantheria/`
- [ ] `produce.ts` orchestrates talking-head + broll + merge
- [ ] Polling loop functional
- [ ] First 5 end-to-end videos generated successfully
- [ ] Story detail page with video preview

### Phase 4 — Distribution (Week 5)
- [ ] YouTube Data API integration
- [ ] Instagram Graph API integration
- [ ] TikTok manual workflow + API submission in parallel
- [ ] Web frontend with NewsArticle schema
- [ ] First batch published manually

### Phase 5 — Soft launch (Week 6-7)
- [ ] Manual review every story
- [ ] Publish 2-3 stories/day
- [ ] Track which formats and avatars perform best

### Phase 6 — Studio v1 (Week 9-10)
- [ ] `/admin/studio` analytics dashboard (read-only)
- [ ] Aggregated metrics across platforms
- [ ] Per-video ROI

### Phase 7 — Insights agent (Week 11-13)
- [ ] Daily Claude analysis of metrics
- [ ] Natural-language insights stored

### Phase 8 — Recommendation engine (Week 14-16)
- [ ] System suggests changes (manual approval)

### Phase 9 — Self-tuning (Month 4+)
- [ ] Low-risk auto-changes only

### Kill / Pivot criteria (90 days)
- Aggregate views <100K/month → reconsider format or vertical
- TikTok engagement rate <3% sustained → audit hook/avatar quality
- Web traffic <5K/month → SEO problem
- Costs >$1000/month with no monetization in sight → cut frequency or pause

---

## 11. Out of scope (for now)

- Live news (we're a daily digest)
- Long-form YouTube (>60s) — phase 7+
- Podcasts — phase 7+
- Spanish channel — phase 5
- Newsletter — month 4+
- Merch — month 12+

---

## 12. Open decisions

- [ ] Avatar A and B exact personas (looks, voice description) — to be defined in `packages/shared/prompts/avatars/`
- [ ] Voice clone for Format 3 voiceover — choose voice, clone via Pantheria
- [ ] AI disclosure level — recommended: subtle "Made with Pantheria" in bio
- [ ] Twitter/X handle reservation (in addition to TikTok/YT/IG already done)

---

**End of CLAUDE.md.**
