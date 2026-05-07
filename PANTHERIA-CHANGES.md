# PANTHERIA — Changes required to support Main Loop integration

> **Hand this document to Pantheria's Claude Code** (in `~/Projects/genaitic`) when ready.
> **DO NOT** apply these changes until Gonzalo has read and approved.
> Each section is a self-contained change. Apply them in order.

---

## Context

Main Loop is a separate project (in `~/Projects/the-loop`) that consumes Pantheria's generation flows via HTTP. Main Loop never calls Veo/Higgsfield/ElevenLabs/Kling/Flux/HeyGen/Latentsync/Creatomate directly — only Pantheria's wrapped flow names.

This document describes the minimum changes Pantheria needs to support that integration cleanly.

Goal: expose a small, stable, authenticated internal API surface that abstracts away which provider is used.

---

## Change #1 — Service tokens (machine-to-machine auth)

### What's missing

Currently, Pantheria's APIs are protected by Supabase Auth cookie middleware. There is no machine-to-machine authentication. The `/api/v1/auth` and `/api/v1/decrypt` placeholders exist but don't validate anything real.

### What to add

#### 1.1 Table `service_tokens`

```sql
CREATE TABLE service_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,                       -- e.g. 'main-loop-prod'
  token_hash TEXT NOT NULL UNIQUE,          -- bcrypt or argon2 of the token
  token_prefix TEXT NOT NULL,               -- first 8 chars of the token, for ID in logs
  owner_user_id UUID NOT NULL REFERENCES auth.users(id),
  scopes TEXT[] NOT NULL DEFAULT '{}',      -- e.g. ['internal:talking-head', 'internal:broll']
  created_at TIMESTAMPTZ DEFAULT now(),
  last_used_at TIMESTAMPTZ,
  revoked_at TIMESTAMPTZ
);

CREATE INDEX ON service_tokens (token_prefix) WHERE revoked_at IS NULL;
```

#### 1.2 Helper `src/lib/auth/requireServiceToken.ts`

Reads `Authorization: Bearer <token>`, splits prefix, looks up by prefix, verifies hash, returns `{ token_id, owner_user_id, scopes }` or throws 401.

#### 1.3 Middleware extension

In `src/middleware.ts`, before the existing PROTECTED_API_PREFIXES check: if path starts with `/api/internal/v1/`, run `requireServiceToken` instead of cookie auth. If passes, inject `x-service-user-id` header (the owner_user_id) so `requireCredits` can use it.

#### 1.4 Admin UI to issue tokens

Add `/admin/service-tokens` page (gated to Gonzalo's user_id) with: list tokens, create new (returns plain token ONCE), revoke, see last_used. Token format: `psk_<32-random-bytes-base62>`. Shown only on creation.

### Acceptance criteria

- `curl` with valid bearer to `/api/internal/v1/health` returns 200
- No token / expired / revoked → 401
- Cookie-authed requests to existing endpoints still work unchanged

---

## Change #2 — Internal API namespace

### What to add

A new route group under `src/app/api/internal/v1/` that wraps existing flows. None of these endpoints replace existing ones — they are thin authenticated wrappers.

#### 2.1 `POST /api/internal/v1/talking-head`

Wraps Veo 3.1 audio-native (currently `/api/ugc-voice/frame-video` with `generate_audio: true`).

**Request**:
```json
{
  "avatar_image_url": "https://r2.../avatars/mainloop/avatar_a/reference.png",
  "script": "OpenAI just killed... [80-200 words]",
  "master_prompt": "[avatar persona description]",
  "duration_seconds": 8,
  "callback_url": null
}
```

**Response** (immediate, async):
```json
{
  "job_id": "ph_job_abc123",
  "status": "queued",
  "provider_used": "veo3",
  "estimated_completion_seconds": 90
}
```

**Internal logic**: combines `master_prompt + script` into Veo prompt, calls `fal.queue.submit()` for Veo 3.1, persists row in `internal_jobs`, returns job_id.

#### 2.2 `POST /api/internal/v1/voice`

Wraps ElevenLabs TTS.

```json
{
  "text": "Full script for voiceover...",
  "voice_id": "<elevenlabs_voice_id>",
  "model": "multilingual_v2"
}
```

Response: same `JobResponse` shape. Likely synchronous (audio is fast).

#### 2.3 `POST /api/internal/v1/broll-image`

Wraps `/api/viral-shorts/scene-image-flux` (Flux Pro Ultra).

```json
{ "prompt": "...", "aspect_ratio": "9:16" }
```

#### 2.4 `POST /api/internal/v1/broll-video`

Wraps `/api/viral-shorts/scene-motion-veo` (Veo 3.1 image-to-video, no audio).

```json
{ "prompt": "...", "aspect_ratio": "9:16", "duration_seconds": 5 }
```

#### 2.5 `POST /api/internal/v1/avatar-image`

Wraps `/api/ugc-voice/influencer-face` (Higgsfield Soul). Used once per avatar setup.

```json
{ "prompt": "Hyper-realistic UGC...", "aspect_ratio": "1:1" }
```

#### 2.6 `POST /api/internal/v1/merge`

Wraps `/api/viral-shorts/merge` (Creatomate). Composes final 9:16 1080×1920 MP4.

```json
{
  "scenes": [
    { "type": "broll", "source_url": "...", "duration_seconds": 8,
      "position": { "x": 0, "y": 0, "width": 1080, "height": 960 }, "scale": 1.06 },
    { "type": "talking_head", "source_url": "...", "duration_seconds": 8,
      "position": { "x": 0, "y": 960, "width": 1080, "height": 960 }, "scale": 1.06 }
  ],
  "audio_url": null,
  "subtitles": "auto",
  "watermark": { "url": "https://...isotype-white.png", "position": "top-left" },
  "output": { "width": 1080, "height": 1920 }
}
```

For Format 2, accept `chroma_key` per scene:
```json
{ "type": "talking_head", "source_url": "...", "chroma_key": { "color": "green" } }
```

For Format 3, accept `audio_url` (override) for ElevenLabs voiceover replacing scene audio.

#### 2.7 `GET /api/internal/v1/jobs/{id}`

Universal job status. Returns:
```json
{
  "job_id": "ph_job_abc123",
  "kind": "talking_head",
  "status": "processing",
  "provider_used": "veo3",
  "output_url": null,
  "output_metadata": {},
  "cost_credits": 10,
  "error": null,
  "created_at": "...",
  "completed_at": null
}
```

#### 2.8 `GET /api/internal/v1/health`

Trivial: `{ ok: true, time: <iso> }`. Used by Main Loop for token validation on startup.

### Acceptance criteria

- All endpoints return 401 without valid bearer token
- All endpoints charge credits to the token owner_user_id (verify via `usage_events`)
- Async endpoints return `job_id`; status queryable via `/jobs/{id}`
- Sync endpoints (broll-image, avatar-image) may return `status: completed` immediately

---

## Change #3 — Internal jobs tracking table

```sql
CREATE TABLE internal_jobs (
  id TEXT PRIMARY KEY,                            -- 'ph_job_<random>'
  service_token_id UUID REFERENCES service_tokens(id),
  owner_user_id UUID NOT NULL REFERENCES auth.users(id),
  kind TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'queued',
  provider_used TEXT,
  provider_request_id TEXT,
  input_payload JSONB NOT NULL,
  output_url TEXT,
  output_metadata JSONB,
  cost_credits INTEGER,
  error TEXT,
  callback_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  completed_at TIMESTAMPTZ
);

CREATE INDEX ON internal_jobs (status, kind);
CREATE INDEX ON internal_jobs (owner_user_id);
CREATE INDEX ON internal_jobs (provider_request_id);
```

A background poller (Vercel cron every 30s, or QStash job) checks all `status='processing'` rows, asks the provider for status, updates row when done.

### Acceptance criteria

- Every async `/api/internal/v1/*` call creates an `internal_jobs` row
- Poller updates rows from `processing` → `completed`/`failed` within 60s of provider completion
- `output_url` populated when status = completed

---

## Change #4 — Provider abstraction (recommended)

For v1, hardcoding `talking-head = Veo 3.1` is fine. But the structure should allow easy swap.

### Optional table

```sql
CREATE TABLE provider_config (
  flow_name TEXT PRIMARY KEY,
  primary_provider TEXT NOT NULL,
  fallback_providers TEXT[] DEFAULT '{}',
  config JSONB DEFAULT '{}',
  updated_at TIMESTAMPTZ DEFAULT now()
);

INSERT INTO provider_config VALUES
  ('talking_head', 'veo3', ARRAY['kling']::TEXT[], '{}', now()),
  ('voice',        'elevenlabs', ARRAY[]::TEXT[], '{}', now()),
  ('broll_video',  'veo3', ARRAY['kling']::TEXT[], '{}', now()),
  ('broll_image',  'flux', ARRAY['nano-banana']::TEXT[], '{}', now()),
  ('avatar_image', 'higgsfield-soul', ARRAY['nano-banana']::TEXT[], '{}', now()),
  ('merge',        'creatomate', ARRAY[]::TEXT[], '{}', now());
```

In `/api/internal/v1/*` wrappers, dispatch to the configured provider. Adapters live in `src/lib/providers/<flow>/<provider>.ts` implementing a common interface per flow.

### Acceptance

- Changing `provider_config.primary_provider` triggers next request to use new provider, no deploy
- Fallback automatic on primary failure, recorded in `internal_jobs.provider_used`

---

## Change #5 — The Loop internal user account (manual, one-time)

1. In Pantheria's Supabase Auth, create user `the-loop-internal@pantheria.ai` (or similar)
2. Assign Scale plan or pre-load 100,000 credits
3. (Optional) Add to `unlimited-users` allowlist to skip rate-limit and credit deduction (employee account behavior)
4. Generate service token via `/admin/service-tokens` (Change #1), scope `['internal:*']`, owner = the new user
5. Save plain token ONCE — provide to Main Loop's env var `PANTHERIA_SERVICE_TOKEN`

---

## Implementation order

1. **Change #1** (service tokens) — foundation
2. **Change #3** (internal_jobs table) — needed for #2
3. **Change #2** (internal API endpoints) — the actual API
4. **Change #5** (internal user setup) — once tokens work
5. **Change #4** (provider abstraction) — refactor, can be deferred

Estimated time for #1-#3 + #5: **2-3 days of focused work** in Pantheria.

---

## Testing checklist

- [ ] `curl` with bearer → `/api/internal/v1/health` returns 200
- [ ] Same without token returns 401
- [ ] Same with revoked token returns 401
- [ ] `POST /api/internal/v1/talking-head` returns job_id
- [ ] `GET /api/internal/v1/jobs/{id}` shows processing
- [ ] After ~90s, status = completed, output_url is valid 1080×1920 MP4 with audio
- [ ] Cost charged to internal user (visible in `usage_events`)
- [ ] Existing Pantheria frontend flows still work
- [ ] No existing tests broken

---

**End of PANTHERIA-CHANGES.md.**
