# Claude Code — Initial Prompts for The Loop

> Hand these to Claude Code one at a time, in order.
> After each, verify the output, commit, and only then move to the next.

---

## Prompt #1 — Project Bootstrap

**When to use**: brand new empty folder, fresh start.

```
Read the CLAUDE.md in the root of this folder before doing anything. Confirm
you've read it by listing back to me the brand voice formula and the repository
layout described in section 3.3.

Then bootstrap the project exactly as described in CLAUDE.md section 3.3:

1. Initialize a pnpm monorepo with workspaces for apps/web, apps/admin,
   apps/worker, packages/shared, packages/db, packages/connectors.
2. Set up Next.js 14 (App Router, TypeScript, Tailwind, shadcn/ui) in apps/web
   and apps/admin. Use the design tokens from CLAUDE.md section 7 (bg #0A0A0F,
   primary #00E5FF, accent #FF3D71).
3. Set up apps/worker as a plain TypeScript Node project (tsx for dev, esbuild
   for prod build). Add an empty jobs/ folder with placeholder files for
   ingest, score, script, voice, video, publish, metrics.
4. Create packages/shared with type stubs and an empty prompts/ folder
   containing the prompt files listed in CLAUDE.md.
5. Create packages/db with Supabase migration scaffold (use supabase CLI
   structure: supabase/migrations/).
6. Create packages/connectors with placeholder folders for tiktok, youtube,
   instagram, pantheira-flows.
7. Create a comprehensive .env.example covering: SUPABASE_URL,
   SUPABASE_SERVICE_KEY, SUPABASE_ANON_KEY, R2_ACCOUNT_ID, R2_ACCESS_KEY_ID,
   R2_SECRET_ACCESS_KEY, R2_BUCKET, ANTHROPIC_API_KEY, ELEVENLABS_API_KEY,
   FAL_API_KEY, HIGGSFIELD_API_KEY, TIKTOK_CLIENT_KEY, TIKTOK_CLIENT_SECRET,
   YOUTUBE_API_KEY, YOUTUBE_CLIENT_ID, YOUTUBE_CLIENT_SECRET,
   INSTAGRAM_ACCESS_TOKEN, INSTAGRAM_BUSINESS_ID, QSTASH_TOKEN,
   QSTASH_CURRENT_SIGNING_KEY, QSTASH_NEXT_SIGNING_KEY, GNT_SEAL_SECRET (no,
   wait — that one belongs to Pantheira, do NOT include).
8. Comment every env var explaining what it is, where to get it, and whether
   it's required for dev or only prod.
9. Add a README.md at root with: setup instructions, how to run each app
   locally, where the architecture is documented (point to CLAUDE.md),
   and a one-paragraph project description.
10. Add a base .gitignore covering Node, Next.js, env files, R2 cache.
11. Initialize git, but do NOT push or create remote yet.

After scaffolding, run a sanity check:
- pnpm install must succeed
- pnpm --filter web build must succeed
- pnpm --filter admin build must succeed
- pnpm --filter worker typecheck must succeed

Stop after this. Report back with: tree of created files, any warnings during
install, and what env vars I need to set first to enable local dev. Do NOT
proceed to Prompt #2 until I confirm.
```

---

## Prompt #2 — Database Schema

**When to use**: after Prompt #1 succeeds and Supabase project is created (manually).

```
Read CLAUDE.md section 3.4 (database schema). Then:

1. Create a Supabase migration file in packages/db/supabase/migrations/
   timestamped with the current datetime, named 0001_initial_schema.sql.
2. Implement all tables exactly as described in section 3.4: sources,
   raw_items, scored_items, stories, assets, publications, avatars.
3. Add additional tables I forgot but that we'll need:
   - runs (job, status, duration_ms, error, started_at, ended_at, metadata
     jsonb) — for the logging requirement in CLAUDE.md section 7.10
   - costs (story_id fk, api, units, cost_usd, recorded_at) — for cost
     tracking per CLAUDE.md section 7.13
4. Add appropriate foreign keys, indexes (especially on dedupe_hash, status,
   schedule_for, posted_at, scored_at), and RLS policies (admin-only access
   for all tables — only the single admin user from auth.users).
5. Add a status enum for stories: draft | script_ready | voice_ready |
   video_ready | approved | published | failed.
6. Add a platform enum for publications: tiktok | youtube_shorts |
   instagram_reels | web.
7. Add updated_at triggers on all tables.
8. Generate TypeScript types from the schema into packages/shared/types/db.ts
   using `supabase gen types typescript`. If supabase CLI isn't connected yet,
   write a hand-typed version mirroring the schema exactly and add a TODO to
   regenerate from CLI later.
9. Create a thin Supabase client wrapper in packages/db/src/client.ts with
   helper functions: getServerClient() (uses service key, server-side only)
   and getBrowserClient() (uses anon key, browser-safe). Both return strongly
   typed clients.

Stop after this. Report back with: the migration SQL file contents, the
generated types file, and the client wrapper. Do NOT apply the migration to
production Supabase yet — I'll review the SQL first.
```

---

## Prompt #3 — Ingestion Job

**When to use**: after Prompt #2's migration is reviewed and applied.

```
Read CLAUDE.md sections 3.5 (pipeline), 5 (legal), 7 (operating principles).

Implement apps/worker/jobs/ingest.ts:

1. Hardcode an initial source list in packages/shared/src/sources.ts. Start
   with these RSS feeds (verify each URL works before adding):
   - TechCrunch AI: https://techcrunch.com/category/artificial-intelligence/feed/
   - The Verge AI: https://www.theverge.com/ai-artificial-intelligence/rss/index.xml
   - MIT Technology Review: https://www.technologyreview.com/feed/
   - VentureBeat AI: https://venturebeat.com/category/ai/feed/
   - Ars Technica AI: https://feeds.arstechnica.com/arstechnica/technology-lab
   - Hacker News (front page): https://hnrss.org/frontpage
   - Anthropic news: https://www.anthropic.com/news/rss.xml (if available, else skip)
   - OpenAI blog: https://openai.com/news/rss.xml (if available, else skip)
   - Google DeepMind: https://deepmind.google/feed.xml (if available, else skip)
   - The Information AI (free articles only)

2. On worker start, ingest.ts seeds the sources table with this list if empty.

3. The job itself:
   a. Pull active sources from DB.
   b. For each source, fetch the RSS feed using `rss-parser`.
   c. For each item: compute dedupe_hash = sha256(normalized_title + source_id).
   d. Insert into raw_items with ON CONFLICT DO NOTHING on (source_id,
      external_id) — idempotent per CLAUDE.md section 7.11.
   e. Log to runs table: job='ingest', status, duration_ms, count of new items
      inserted.
   f. On any source failure: log the error to runs.metadata, continue with
      next source. Don't let one bad feed kill the whole job.

4. Add a CLI entrypoint: `pnpm --filter worker ingest` runs the job once
   manually.

5. Add a Vercel Cron trigger config (vercel.json in apps/web pointing to an
   API route /api/cron/ingest that calls a webhook to the Railway worker via
   QStash). Include the QStash signature verification per their docs. The
   cron schedule per CLAUDE.md is 06:00 UTC.

6. Write a test file apps/worker/jobs/__tests__/ingest.test.ts using Vitest.
   Test: dedupe works (same item ingested twice = 1 row), bad feed doesn't
   crash the job, runs row is always written.

Stop after this. Report back with: the files created, output of running
`pnpm --filter worker ingest` against staging Supabase (number of items
ingested, any feeds that failed), and the test results. Do NOT enable the
cron schedule in production yet.
```

---

## What comes next (preview, do NOT hand to Claude Code yet)

- **Prompt #4** — Relevance + virality scoring with Claude API (the brain)
- **Prompt #5** — Script writer + article writer prompts and pipeline
- **Prompt #6** — ElevenLabs voice generation
- **Prompt #7** — Video pipeline (Veo 3.1 + Flux + assembly)
- **Prompt #8** — Admin dashboard for human-in-the-loop review
- **Prompt #9** — TikTok / YT / IG publishers
- **Prompt #10** — Web frontend with NewsArticle schema and AdSense slots
- **Prompt #11** — Metrics sync + reporting

We'll write each one only when the previous is fully working in staging.
That's the discipline that prevents a tangled mess.

---

## Workflow rules for using these prompts

1. Open Claude Code in the project root: `claude --dangerously-skip-permissions`
2. Paste ONE prompt at a time. Wait for it to finish.
3. Read the diff. Review every file it created or changed.
4. Commit with a message like `feat(worker): add ingestion job`.
5. Test locally before moving on.
6. If something is wrong: don't paste a new prompt, go back and ask Claude
   Code to fix the specific issue with full context.
7. Never paste prompts #N and #N+1 in the same session unless #N is trivially
   small.
