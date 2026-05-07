# Claude Code — Initial Prompts for Main Loop

> Hand these to Claude Code in `~/Projects/the-loop` one at a time, in order.
> After each, verify the output, commit, only then move to the next.
> Open Claude Code with: `claude --dangerously-skip-permissions`

---

## Prompt #1 — Project Bootstrap

**When**: brand new folder with all the docs already in place (CLAUDE.md, PANTHERIA-CHANGES.md, INTEGRATION-FLOW.md, CLAUDE-CODE-PROMPTS.md, design-system/, .claude/skills/), git initialized.

```
Read CLAUDE.md, INTEGRATION-FLOW.md, design-system/README.md, and
.claude/skills/design-system.md before doing anything. Then list back to me:
  (a) the brand name and tagline
  (b) the 5-color palette (token names)
  (c) the critical principle from CLAUDE.md section 4.2 (Pantheria black box)

Then bootstrap the project:

1. Initialize a pnpm monorepo with workspaces for apps/web, apps/worker,
   packages/shared, packages/db, packages/connectors. NOTE: only ONE app
   for the frontend (apps/web), with /admin/* routes inside it via Next.js
   route groups (public) and (admin). NO separate apps/admin.
2. Set up Next.js 14 (App Router, TypeScript, Tailwind, shadcn/ui) in
   apps/web. Configure Tailwind with the color tokens from
   design-system/COLOR-TOKENS.md (carbon, offwhite, cyan, alert, gray
   scales). Configure typography with Satoshi (load via next/font/local
   from design-system/fonts/) and Inter (load via next/font/google).
   Use the design tokens: bg #0A0A0B, text #F5F5F3.
3. Set up route groups in apps/web/app/:
   - (public)/ for /, /articles/[slug], /about
   - (admin)/admin/ for /admin/runs, /admin/stories, /admin/dashboard
4. Add apps/web/middleware.ts with Basic Auth that protects only /admin/*
   routes, using process.env.ADMIN_PASSWORD. Prompt browser via
   WWW-Authenticate header. Public routes pass through.
5. Set up apps/worker as a plain TypeScript Node project (tsx for dev,
   esbuild for prod). Empty jobs/ folder with placeholder files: ingest.ts,
   score.ts, script.ts, produce.ts, poll.ts, publish.ts, metrics.ts. Each
   has exported async run() that console.logs its name.
6. Create apps/worker/lib/pantheria/index.ts as the Pantheria client SDK
   exactly as described in .claude/skills/pantheria-client.md (the full
   client class with PantheriaError and the typed methods).
7. Create packages/shared/src/types/pantheria.ts with TS types matching
   .claude/skills/pantheria-client.md type definitions.
8. Create packages/shared/prompts/avatars/ folder with placeholders
   avatar-a.md and avatar-b.md (just titles, content TBD).
9. Create packages/db/supabase/ folder structure (no migrations yet).
10. Create packages/connectors/ with placeholder folders for tiktok,
    youtube, instagram. Each has index.ts exporting a stub.
11. Create comprehensive .env.example covering ONLY:
    # Supabase
    SUPABASE_URL=
    SUPABASE_SERVICE_KEY=
    SUPABASE_ANON_KEY=
    # Cloudflare R2
    R2_ACCOUNT_ID=
    R2_ACCESS_KEY_ID=
    R2_SECRET_ACCESS_KEY=
    R2_BUCKET=
    # Anthropic (scoring + scripts)
    ANTHROPIC_API_KEY=
    # Pantheria (the ONLY generation API config)
    PANTHERIA_API_URL=https://pantheria.ai
    PANTHERIA_SERVICE_TOKEN=
    # Distribution
    TIKTOK_CLIENT_KEY=
    TIKTOK_CLIENT_SECRET=
    TIKTOK_ACCESS_TOKEN=
    YOUTUBE_API_KEY=
    YOUTUBE_CLIENT_ID=
    YOUTUBE_CLIENT_SECRET=
    YOUTUBE_REFRESH_TOKEN=
    INSTAGRAM_ACCESS_TOKEN=
    INSTAGRAM_BUSINESS_ID=
    # Queue
    QSTASH_TOKEN=
    QSTASH_CURRENT_SIGNING_KEY=
    QSTASH_NEXT_SIGNING_KEY=
    # Admin auth
    ADMIN_PASSWORD=

    IMPORTANT: do NOT include env vars for Veo/Higgsfield/ElevenLabs/
    Kling/Flux/HeyGen/Latentsync/Creatomate/Fal.ai. Main Loop never calls
    those directly. If you find yourself wanting to add one, STOP and
    re-read CLAUDE.md section 4.2 + .claude/skills/pantheria-client.md.

12. Comment every env var (what it is, where to get it, dev/prod required).
13. Add README.md at root: setup, how to run each app locally, point to
    CLAUDE.md, project description.
14. Add .gitignore (Node, Next.js, env files, R2 cache, .DS_Store, .vscode/).

Sanity check:
- pnpm install succeeds
- pnpm --filter web build succeeds
- pnpm --filter worker typecheck succeeds

Stop after this. Report back with:
- Tree of created files
- Warnings during install
- Env vars I need to fill first

Do NOT proceed to Prompt #2 until I confirm.
```

---

## Prompt #2 — Database Schema

**When**: after Prompt #1 succeeds AND Supabase project is created (manually) by Gonzalo, connection details in .env.

```
Read CLAUDE.md section 4.6 (database schema) and .claude/skills/pantheria-client.md.

1. Create migration packages/db/supabase/migrations/<timestamp>_initial_schema.sql.

2. Implement all tables exactly per CLAUDE.md section 4.6:
   sources, raw_items, scored_items, stories, avatars, assets,
   pantheria_jobs, publications, publication_metrics, runs, costs.

3. Foreign keys: scored_items.raw_item_id, stories.scored_item_id,
   stories.avatar_id, assets.story_id, pantheria_jobs.story_id,
   publications.story_id, publication_metrics.publication_id, costs.story_id.

4. Indexes: raw_items (dedupe_hash UNIQUE with source_id), stories (status,
   schedule_for, created_at), pantheria_jobs (status, story_id), publications
   (platform, posted_at), publication_metrics (publication_id, captured_at),
   runs (job, started_at).

5. Enums:
   story_status: 'draft' | 'script_ready' | 'producing' | 'produced' |
                 'approved' | 'publishing' | 'published' | 'failed'
   platform: 'tiktok' | 'youtube_shorts' | 'instagram_reels' | 'web'
   asset_kind: 'script' | 'hook' | 'article' | 'thumbnail_image' |
               'broll_image' | 'broll_video' | 'talking_head_video' |
               'voice_audio' | 'final_merged_video'
   pantheria_job_status: 'queued' | 'processing' | 'completed' | 'failed'

6. NO RLS, NO Auth tables. Service role used by everything (worker + admin
   middleware proxies to backend). The Basic Auth gate is in Next.js
   middleware, not in Supabase.

7. updated_at triggers on all tables that have updated_at.

8. Generate TypeScript types into packages/shared/src/types/db.ts. If
   supabase CLI isn't connected, write hand-typed mirroring schema with
   TODO to regenerate later.

9. Create packages/db/src/client.ts:
   - getServerClient() (service key, server-side only)
   - getBrowserClient() (anon key, browser-safe — but we don't use
     browser-side queries since admin uses server components)

10. Seed file packages/db/supabase/seed.sql with initial sources list:
    TechCrunch AI, The Verge AI, MIT Technology Review, VentureBeat AI,
    Ars Technica, Hacker News, Anthropic news, OpenAI blog,
    Google DeepMind. (URLs from CLAUDE.md section 7.1 / verify each
    works before including.)

Stop after this. Paste back: SQL contents, types file, client wrapper.
Do NOT apply to production Supabase yet — review the SQL first.
```

---

## Prompt #3 — Ingestion Job

**When**: migration reviewed and applied to Supabase.

```
Read CLAUDE.md sections 4.7 (pipeline), 6 (legal), 9 (operating principles).

Implement apps/worker/jobs/ingest.ts:

1. Hardcode initial source list in packages/shared/src/sources.ts (TS
   array, not seed-only — used at runtime to add new sources to DB).

2. On worker start: ingest.ts seeds the sources table from this list if
   empty (idempotent).

3. The job:
   a. Pull active sources from DB.
   b. For each source, fetch RSS using rss-parser.
   c. dedupe_hash = sha256(normalize(title) + source_id).
      Normalize = lowercase, strip punctuation, collapse whitespace.
   d. Insert into raw_items with ON CONFLICT (source_id, external_id)
      DO NOTHING.
   e. Log to runs: job='ingest', status, duration_ms,
      metadata = { count_new: N, count_skipped: M, sources_failed: [...] }.
   f. One bad feed must NOT kill the job. Catch + log + continue.

4. CLI entrypoint: pnpm --filter worker ingest runs once.

5. Vercel Cron config in apps/web/vercel.json triggering /api/cron/ingest
   at 06:00 UTC. Route enqueues a QStash message to the Railway worker,
   with QStash signature verification.

6. Test apps/worker/jobs/__tests__/ingest.test.ts with Vitest:
   - Dedupe works
   - Bad feed doesn't crash
   - runs row always written

Stop. Report back: files, output of `pnpm --filter worker ingest` against
staging Supabase, test results, any failed feeds.

Do NOT enable cron in production.
```

---

## What comes next (preview, not yet)

- **Prompt #4** — Relevance + virality scoring (Claude API in worker)
- **Prompt #5** — Script + article writer (Claude API + editorial-voice skill)
- **Prompt #6** — Pantheria client smoke test (call /health, validate token, generate one talking-head end-to-end)
- **Prompt #7** — Produce job + polling loop (full Pantheria orchestration per format)
- **Prompt #8** — Admin dashboard real-time monitoring (runs panel, stories kanban, story detail with manual override)
- **Prompt #9a** — YouTube Shorts publisher
- **Prompt #9b** — Instagram Reels publisher
- **Prompt #9c** — TikTok manual workflow + API integration when approved
- **Prompt #10** — Web frontend with NewsArticle schema + AdSense slots
- **Prompt #11** — Metrics sync + reporting

Each prompt is written only when previous one is fully working in staging.

---

## Workflow rules

1. Open Claude Code in project root: `claude --dangerously-skip-permissions`
2. Paste ONE prompt at a time. Wait for it to finish.
3. Read the diff. Review every file.
4. Commit: `feat(worker): add ingestion job`
5. Test locally before moving on.
6. If something is wrong: don't paste a new prompt. Ask Claude Code to fix
   the specific issue with full context.
7. Never paste prompts #N and #N+1 in the same session unless trivial.
8. **If Claude Code is about to import Veo/Higgsfield/ElevenLabs/Fal.ai/
   Kling/Flux/HeyGen/Creatomate/Latentsync SDKs directly: STOP IT.**
   That's wrong. Reroute through `apps/worker/lib/pantheria/`.

---

## What Claude Code reads automatically

When Claude Code starts a session in this repo, it reads:
- `CLAUDE.md` (always)
- The `.claude/skills/*.md` relevant to the task at hand:
  - UI/visual work → `design-system.md`
  - Editorial copy → `editorial-voice.md`
  - Video composition / merge calls → `video-layouts.md`
  - Pantheria API calls → `pantheria-client.md`
  - SEO articles → `seo-articles.md`

Plus `design-system/*.md` for hard rules on colors, typography, brand guidelines.

You don't need to remind it of these in each prompt; it loads them when needed.
