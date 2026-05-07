# THE LOOP — Master Project Document

> **Read this entire document before writing any code. This is the single source of truth.**

---

## 0. TL;DR (for fast context)

**The Loop** is an automated AI/Tech news multi-channel media brand. Daily AI-generated video news segments distributed to TikTok, YouTube Shorts, Instagram Reels, and a SEO-optimized web hub. Monetized via TikTok Creator Rewards + YouTube Partner Program (Shorts) + AdSense/Mediavine on the web + brand deals at scale.

- **Owner**: Gonzalo (KRIEGER GLOBAL SLU, Murcia, Spain)
- **Language**: English only (US/UK audience)
- **Sister project**: Pantheira (pantheira.ai) — used as production engine
- **Spanish secondary channel**: planned post-traction (month 6+)
- **North Star metric (NSM)**: Total monthly views across all platforms
- **Revenue model**: ad rev share + brand deals + funnel to Pantheira

---

## 1. Editorial Identity

### 1.1 Brand voice (the 70/20/10 formula)

Every script, headline, hook and thumbnail must respect this distribution:

- **70% — Tech bro enthusiastic + dramatization** (MKBHD + "this changes everything" + TikTok pacing)
  - Examples: "OpenAI just killed ___", "This is scary.", "Apple is WAY behind.", "NVIDIA just made history.", "This AI already replaces ___."
- **20% — Analytical contrarian** (insider knowledge, strong opinions)
  - Examples: "Everyone's talking about X, but nobody gets Y.", "The REAL reason OpenAI did this.", "This startup is overvalued.", "Most people don't realize how important this is."
- **10% — Dry humor / tech sarcasm**
  - Examples: "Google launched another AI nobody asked for.", "OpenAI every week:", "The Anthropic intern watching this:", "Programmers in 2026:"

### 1.2 Hard rules for every piece of content

- ALWAYS English (no Spanish in main channel)
- ALWAYS hook in the first 2 seconds (no "Today's news…")
- ALWAYS take a stance — never neutral wire-service tone
- NEVER copy article text verbatim; always rewrite as commentary/analysis
- NEVER cover topics outside AI / frontier tech / big tech moves
- NEVER cover politics, crypto pump/dumps, celebrity drama
- AVOID stock footage clichés (server racks, generic robot hands)
- AVOID "AI bro" buzzwords without substance ("game-changing", "revolutionary" used lazily)

### 1.3 Format inventory (rotate to keep feed fresh)

1. **Breaking** — single news item, 30-45s, dramatic hook
2. **Top 3** — 3 things you missed today, 60-90s
3. **Hot take** — contrarian opinion on a viral story, 45-75s
4. **Versus** — head-to-head comparison (GPT-5 vs Gemini X), 60s
5. **Demo reaction** — react to a new model/tool's output, 45-60s
6. **Weekly recap** — Sunday best-of, 90s, slightly higher production

---

## 2. The Avatar System (uses Pantheira)

### 2.1 Avatar creation pipeline

Avatars in Pantheira are created through this flow (DO NOT deviate):

1. Write a **hyper-realistic UGC-style prompt** (specific person, specific setting, specific lighting, no "AI-generated" tells)
2. Generate base image with **Higgsfield** (best for photorealism + character consistency)
3. Lock the reference image in Pantheira's avatar registry
4. Attach the reference to video models (Veo 3.1, Kling) via image-to-video flows
5. ElevenLabs Pro for the voice (clone or stock with personality)

### 2.2 The Loop's casting

We need **2-3 distinct avatars** (variety prevents algorithm fatigue + fits different formats):

- **Avatar A — "The Anchor"**: 28-35 yo, polished, urban, tech-forward, slight smirk. Use for Breaking + Top 3.
- **Avatar B — "The Analyst"**: 30-40 yo, more academic vibe, glasses, calmer energy. Use for Hot take + Versus.
- **Avatar C — "The Comedian"** (optional, phase 2): for the 10% humor format.

Each avatar has:
- A name (internal, may or may not be revealed on-channel)
- A locked Higgsfield reference image (stored in R2)
- A locked ElevenLabs voice ID
- A persona document (tone, vocabulary, do's and don'ts)

### 2.3 Reuse vs new

We do NOT use Gen 1.0 from Pantheira's own avatar registry. The Loop's avatars are dedicated assets, brand-separate from any Pantheira customer-facing avatar. This protects both brands.

---

## 3. Technical Architecture

### 3.1 Stack (mirrors Pantheira's where possible — Gonzalo already knows it)

- **Frontend (web)**: Next.js 14 App Router, TypeScript, Tailwind, shadcn/ui
- **Database**: Supabase (Postgres) — separate project from Pantheira
- **Storage**: Cloudflare R2 (video, audio, images)
- **Cron / long jobs**: Railway or Fly.io (Vercel's 60s timeout is too short for video gen pipelines)
- **Cron scheduler (lightweight)**: Vercel Cron for triggers, but actual work runs on Railway worker
- **Queue**: Upstash QStash or Supabase pg_boss for job orchestration
- **Auth (admin only)**: Supabase Auth, single admin user (Gonzalo), no public registration
- **Hosting**: Vercel (web), Railway (workers)

### 3.2 Generation APIs (proxy through Pantheira's flows when possible)

- **Higgsfield** — avatar reference image generation
- **Veo 3.1** — primary video generation (talking head, b-roll)
- **Kling** — fallback video generation
- **Nano Banana** — image edits / quick visuals
- **Flux** — b-roll image generation
- **ElevenLabs Pro** — voice
- **Anthropic Claude API** — relevance scoring + script writing + headline rewriting
- **Fal.ai** — LoRA / fine-tuning if needed

### 3.3 Repository layout

```
the-loop/
├── CLAUDE.md                    # this file
├── README.md
├── .env.example
├── apps/
│   ├── web/                     # Next.js public site
│   │   ├── app/
│   │   ├── components/
│   │   └── lib/
│   ├── admin/                   # internal dashboard for review/approval
│   │   └── (protected by Supabase Auth)
│   └── worker/                  # Railway worker — cron jobs, generation pipeline
│       ├── jobs/
│       │   ├── ingest.ts
│       │   ├── score.ts
│       │   ├── script.ts
│       │   ├── voice.ts
│       │   ├── video.ts
│       │   ├── publish.ts
│       │   └── metrics.ts
│       └── lib/
├── packages/
│   ├── shared/                  # types, schemas, prompts
│   │   ├── prompts/
│   │   │   ├── system-anchor.md
│   │   │   ├── system-analyst.md
│   │   │   ├── relevance-scorer.md
│   │   │   ├── hook-writer.md
│   │   │   └── article-writer.md
│   │   └── types/
│   ├── db/                      # Supabase schema + migrations
│   └── connectors/              # API clients (TikTok, YouTube, IG, Pantheira flows)
└── docs/
    ├── editorial-guide.md       # the 70/20/10 in detail
    ├── avatar-personas.md       # locked avatar specs
    └── ops-runbook.md           # what to do when X breaks
```

### 3.4 Database schema (core tables)

```sql
-- sources we ingest from
sources (id, name, type, url, active, priority)

-- raw items pulled from RSS/APIs
raw_items (id, source_id, external_id, title, url, summary, published_at, raw_payload, ingested_at)

-- items after Claude scored them
scored_items (id, raw_item_id, relevance_score, virality_score, category, dedupe_hash, claude_reasoning, scored_at)

-- selected items going into production
stories (id, scored_item_id, format, status, avatar_id, schedule_for, created_at)
-- status: draft | script_ready | voice_ready | video_ready | approved | published | failed

-- generated assets per story
assets (id, story_id, kind, url, metadata, created_at)
-- kind: script | hook | article | voice_audio | video | thumbnail

-- published outputs and their metrics
publications (id, story_id, platform, external_id, url, posted_at, views, likes, comments, shares, last_synced_at)
-- platform: tiktok | youtube_shorts | instagram_reels | web

-- avatars
avatars (id, name, role, higgsfield_ref_url, elevenlabs_voice_id, persona_doc, active)
```

### 3.5 The pipeline (cron-driven)

```
06:00 UTC — INGEST
  └─> pull RSS feeds + APIs into raw_items

06:15 UTC — SCORE
  └─> Claude scores each raw_item (relevance + virality + dedupe)
  └─> top 3-5 promoted to stories with status=draft

06:30 UTC — GENERATE SCRIPT
  └─> for each draft story: Claude writes script + hook + article
  └─> status -> script_ready

07:00 UTC — VOICE
  └─> ElevenLabs generates audio for each script
  └─> status -> voice_ready

07:15 UTC — VIDEO
  └─> Veo 3.1 (with avatar ref) generates talking-head video
  └─> Flux generates b-roll
  └─> assemble + subtitle (FFmpeg or Remotion)
  └─> status -> video_ready

08:00 UTC — REVIEW (HUMAN, FIRST 4 WEEKS)
  └─> Gonzalo reviews in admin dashboard, approves or rejects
  └─> after week 4 (if quality consistent): auto-approve unless flagged

12:00 UTC (5:00 AM PT / 8:00 AM ET) — PUBLISH
  └─> publish to TikTok, YT Shorts, IG Reels, Web
  └─> Web article goes live with NewsArticle schema

Hourly — METRICS SYNC
  └─> pull view/like/comment data from each platform's API
```

---

## 4. Editorial Quality Gates

These are non-negotiable. Claude Code must enforce these in scripts before they advance status:

### 4.1 Script gate (before voice)

- [ ] Hook is in first 8 words of script
- [ ] Total length: 80-200 words (45-90 second video)
- [ ] Contains at least one specific name (company / person / model)
- [ ] Contains at least one specific number or fact
- [ ] Ends with either: opinion takeaway, question to viewer, or cliffhanger
- [ ] No banned phrases: "in today's video", "let's dive in", "without further ado"
- [ ] Matches the voice formula 70/20/10 (Claude self-checks)

### 4.2 Article gate (before publish)

- [ ] 800-1200 words original analysis (NOT a copy of the source)
- [ ] At least one quote from source (under 15 words, attributed and linked) — copyright safe
- [ ] NewsArticle schema markup
- [ ] Internal link to at least 2 related articles on The Loop
- [ ] External link to original source (good SEO + ethical)
- [ ] Author byline = avatar's persona name (consistent across articles by same avatar)
- [ ] Featured image generated by Flux/Nano Banana, NEVER scraped

### 4.3 Video gate (before publish)

- [ ] Subtitles burned in (TikTok/Shorts watch with sound off)
- [ ] Vertical 9:16, 1080x1920
- [ ] Audio levels normalized (-14 LUFS)
- [ ] Watermark / handle visible but not intrusive
- [ ] First 2 seconds = hook + visual punch
- [ ] No copyrighted music (use Epidemic, Artlist, or generated)

---

## 5. Legal / Risk Boundaries

**Critical — these protect the brand from getting nuked:**

- Source ingestion is ONLY via official RSS feeds and public APIs. No HTML scraping that could be classified as ToS violation.
- News headlines/facts are not copyrightable, but article text is. We rewrite, never copy.
- No image scraping. All visuals are generated (Flux/Nano Banana) or licensed (Pexels/Unsplash with attribution).
- Quotes from sources: max 15 words, in quotes, with attribution + link.
- Claims about people (especially "X said Y") must be backed by the source link.
- No defamatory takes about specific people; criticize products/decisions, not personas.
- Disclose AI generation: small "AI-generated commentary" disclaimer on web. TikTok/YT have their own AI labels — comply.
- GDPR: no personal data collection beyond GA4 standard. Cookie banner + privacy policy mandatory.
- Trademarks: "The Loop" — verify USPTO and EUIPO clearance before launch (action item).

---

## 6. Monetization Stack

### 6.1 Phase rollout

| Phase | Audience trigger | Active monetization |
|-------|------------------|---------------------|
| 0 — Launch | 0 followers | None (just build) |
| 1 — Eligibility hunt | 10K TikTok / 1K + 4K hours YT | TikTok Creator Rewards, YT Partner |
| 2 — AdSense | Web 10K visits/month | Google AdSense |
| 3 — Premium ads | Web 50K visits/month | Migrate AdSense → Ezoic (or wait for Mediavine 50K) |
| 4 — Brand deals | 100K followers any platform | Direct sponsorships ($500-5K/video) |
| 5 — Scale | 500K+ aggregate audience | Full agency rep, Mediavine/Raptive, courses, products |

### 6.2 Pantheira funnel

Every video description and web article includes a soft mention of Pantheira ("Made with Pantheira" + link). This is NOT the primary monetization; it's a long-tail funnel that costs us nothing.

---

## 7. Operating Principles for Claude Code

When Claude Code works on this project, it MUST follow these:

1. **Read this CLAUDE.md fully every session before doing anything.**
2. **One step at a time. Confirm with Gonzalo before proceeding to the next major step.**
3. **Never simplify implementations to "save time"**. If a feature requires multiple files, create them. If a file gets >300 lines, split it.
4. **All API routes use `export const dynamic = 'force-dynamic'`.**
5. **All env vars go in `.env.example` with comments explaining what they are.**
6. **All secrets use environment variables — never hardcoded.**
7. **Form state in admin dashboard persists via localStorage to prevent data loss.**
8. **Design system: matches Pantheira's principles** — no emojis, custom hex SVG icons (we'll define a Loop-specific icon system, not reuse Pantheira's GNTIcon), max font weight `font-bold`, dark theme.
9. **Color tokens (Loop's own — distinct from Pantheira)**:
   - bg: `#0A0A0F`
   - primary: `#00E5FF` (electric cyan — "broadcast" feel)
   - accent: `#FF3D71` (alert red — "breaking" feel)
   - text: `#F4F4F5`
   - muted: `#71717A`
10. **Logging**: every cron job logs to a `runs` table (job, status, duration_ms, error, started_at, ended_at).
11. **Idempotency**: every job must be safe to re-run. Use dedupe_hash on stories.
12. **Error handling**: never silently swallow errors. Either retry with backoff, or push to a dead-letter table for human review.
13. **Cost awareness**: log API call costs per story (Claude tokens, ElevenLabs chars, Veo seconds). Alert if a single story costs >$5.

---

## 8. Phases & Milestones

### Phase 0 — Foundations (Week 1)
- [ ] Repo created, Next.js + worker scaffolded
- [ ] Supabase project + schema deployed
- [ ] R2 bucket + signed URL flow
- [ ] Domain registered (theloop.news or similar — TBD)
- [ ] Admin dashboard: login + stories list view

### Phase 1 — Ingestion & Scoring (Week 2)
- [ ] RSS connectors for 10 sources (TechCrunch, The Verge AI, MIT Tech Review, HN, etc.)
- [ ] Claude relevance + virality scoring
- [ ] Dedupe logic (hash + semantic similarity)
- [ ] Daily report email to Gonzalo with top 5

### Phase 2 — Content Generation (Week 3)
- [ ] Avatar A and Avatar B created in Pantheira (Higgsfield refs locked)
- [ ] ElevenLabs voices selected and locked
- [ ] Script writer prompt finalized + tested on 20 stories
- [ ] Article writer prompt finalized + tested

### Phase 3 — Video Pipeline (Week 4)
- [ ] Veo 3.1 talking-head generation working with avatar ref
- [ ] Flux b-roll generation
- [ ] Auto-subtitle (Whisper or Captions API) + FFmpeg/Remotion assembly
- [ ] Output: finished MP4 9:16 with subtitles

### Phase 4 — Distribution (Week 5)
- [ ] TikTok Business API integration
- [ ] YouTube Data API (Shorts upload)
- [ ] Instagram Graph API (Reels)
- [ ] Web publishing with NewsArticle schema

### Phase 5 — Soft launch (Week 6-7)
- [ ] Manual review every story for first 2 weeks
- [ ] Publish 2-3 stories/day to start
- [ ] Track which formats and avatars perform best
- [ ] Iterate on prompts based on engagement data

### Phase 6 — Auto pilot + scale (Week 8+)
- [ ] Auto-approve stories that pass quality gates
- [ ] Increase to 5 stories/day
- [ ] Apply for Mediavine when web hits 50K/mo
- [ ] Spin up Spanish secondary channel (re-dub winners)

### Kill / Pivot criteria

**At 90 days, evaluate honestly:**
- If aggregate views <100K/month → reconsider format or vertical
- If TikTok engagement rate <3% sustained → audit hook/avatar quality
- If web traffic <5K/month → SEO problem, audit content quality + backlinks
- If costs >$1000/month with no monetization in sight → cut frequency or pause

---

## 9. Out of scope (for now)

- Live news / breaking news within minutes (we're a daily digest, not a wire service)
- Long-form YouTube (>60s) — phase 7+, when there's a brand
- Podcasts — phase 7+
- Spanish channel — phase 5
- Newsletter — month 4+, when we have an audience
- Merch / products — month 12+

---

## 10. Open decisions (TBD with Gonzalo)

- [ ] Final domain name (theloop.news? theloopdaily.com? joinloop.ai?)
- [ ] Avatar A and B exact personas (names, looks, voices)
- [ ] Whether to reveal "this is AI" upfront as brand differentiator, or downplay it
- [ ] Posting frequency at launch (2/day or 3/day?)
- [ ] Whether to create the Spanish channel from day 1 with low effort, or wait

---

**End of CLAUDE.md. Last updated: [DATE]. Maintained by: Gonzalo + Claude.**
