# Skill: Pantheria Client

> Load this when implementing or modifying anything that calls Pantheria.
> Critical principle: **Main Loop NEVER calls Veo/Higgsfield/ElevenLabs/Kling/Flux/HeyGen/Latentsync/Creatomate directly. Always through Pantheria.**

## The black-box principle

Main Loop knows ONE thing about generation: it calls Pantheria flows by name and gets media back. It does NOT know:
- Which provider implements each flow (could be Veo today, Sora tomorrow)
- How Pantheria tracks costs internally
- What prompt engineering Pantheria does inside

If Claude Code is about to:
- Import `@fal-ai/serverless` or any fal.ai SDK → STOP, this is wrong
- Call `https://api.elevenlabs.io/...` directly → STOP
- Call `https://api.heygen.com/...` directly → STOP
- Add an env var like `VEO_API_KEY`, `HIGGSFIELD_API_KEY`, `ELEVENLABS_API_KEY` → STOP

**Reroute through `apps/worker/lib/pantheria/`.**

## The Pantheria client

Single file at `apps/worker/lib/pantheria/index.ts`:

```typescript
const PANTHERIA_BASE = process.env.PANTHERIA_API_URL!;          // e.g. https://pantheria.ai
const PANTHERIA_TOKEN = process.env.PANTHERIA_SERVICE_TOKEN!;   // psk_...

class PantheriaError extends Error {
  constructor(public status: number, public body: any) {
    super(`Pantheria API error ${status}: ${JSON.stringify(body)}`);
    this.name = 'PantheriaError';
  }
}

async function call<T>(
  method: 'GET' | 'POST',
  path: string,
  body?: any
): Promise<T> {
  const r = await fetch(`${PANTHERIA_BASE}${path}`, {
    method,
    headers: {
      'Authorization': `Bearer ${PANTHERIA_TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: body ? JSON.stringify(body) : undefined,
  });
  if (!r.ok) {
    let payload: any;
    try { payload = await r.json(); } catch { payload = await r.text(); }
    throw new PantheriaError(r.status, payload);
  }
  return r.json();
}

export const Pantheria = {
  health: () =>
    call<{ ok: true; time: string }>('GET', '/api/internal/v1/health'),

  talkingHead: (input: TalkingHeadInput) =>
    call<JobResponse>('POST', '/api/internal/v1/talking-head', input),

  voice: (input: VoiceInput) =>
    call<JobResponse>('POST', '/api/internal/v1/voice', input),

  brollImage: (input: BrollImageInput) =>
    call<JobResponse>('POST', '/api/internal/v1/broll-image', input),

  brollVideo: (input: BrollVideoInput) =>
    call<JobResponse>('POST', '/api/internal/v1/broll-video', input),

  avatarImage: (input: AvatarImageInput) =>
    call<JobResponse>('POST', '/api/internal/v1/avatar-image', input),

  merge: (input: MergeInput) =>
    call<JobResponse>('POST', '/api/internal/v1/merge', input),

  jobStatus: (jobId: string) =>
    call<JobStatusResponse>('GET', `/api/internal/v1/jobs/${jobId}`),
};
```

## Type definitions

Place in `packages/shared/src/types/pantheria.ts`:

```typescript
// Common job response
export interface JobResponse {
  job_id: string;
  status: 'queued' | 'processing' | 'completed' | 'failed';
  output_url?: string;        // only when status === 'completed' AND sync flow
  estimated_completion_seconds?: number;
}

export interface JobStatusResponse {
  job_id: string;
  kind: 'talking_head' | 'voice' | 'broll_image' | 'broll_video' | 'avatar_image' | 'merge';
  status: 'queued' | 'processing' | 'completed' | 'failed';
  provider_used?: string;
  output_url?: string;
  output_metadata?: Record<string, any>;
  cost_credits?: number;
  error?: string;
  created_at: string;
  completed_at?: string;
}

// Input shapes
export interface TalkingHeadInput {
  avatar_image_url: string;       // R2 URL of locked avatar reference
  script: string;                 // 80-200 words
  master_prompt: string;          // avatar persona description
  duration_seconds?: number;       // default 8
  callback_url?: string;          // optional webhook (not used initially)
}

export interface VoiceInput {
  text: string;
  voice_id: string;               // ElevenLabs voice ID for the brand
  model?: 'multilingual_v2' | 'turbo_v2';
}

export interface BrollImageInput {
  prompt: string;
  aspect_ratio: '9:16' | '1:1' | '16:9' | '4:5';
}

export interface BrollVideoInput {
  prompt: string;
  aspect_ratio: '9:16' | '1:1' | '16:9';
  generate_audio?: false;          // always false for b-roll
  duration_seconds?: number;       // default 5
}

export interface AvatarImageInput {
  prompt: string;                  // UGC-style hyper-realistic
  aspect_ratio: '1:1';
}

export interface MergeInput {
  scenes: MergeScene[];
  audio_url?: string;              // optional override (for Format 3)
  subtitles?: 'auto' | { text: string; sync: 'auto' };
  watermark?: { url: string; position: 'top-left' | 'top-right' };
  output: {
    width: 1080;
    height: 1920;
    duration_seconds?: number;
  };
}

export interface MergeScene {
  type: 'talking_head' | 'broll' | 'image';
  source_url: string;
  duration_seconds: number;
  position?: { x: number; y: number; width: number; height: number };
  scale?: number;
  chroma_key?: { color: 'green' | 'blue' };
}
```

## Polling pattern

The Pantheria jobs that take >5 seconds (talking-head, broll-video, merge) are async. You submit, you get a job_id, you poll.

```typescript
// apps/worker/jobs/poll.ts
async function pollPantheriaJobs() {
  const inProgress = await db
    .from('pantheria_jobs')
    .select('*')
    .eq('status', 'processing');

  for (const job of inProgress.data ?? []) {
    try {
      const status = await Pantheria.jobStatus(job.pantheria_job_id);

      if (status.status === 'completed') {
        await db.from('assets').insert({
          story_id: job.story_id,
          kind: job.asset_kind,
          url: status.output_url,
          pantheria_job_id: job.pantheria_job_id,
          metadata: status.output_metadata,
        });
        await db
          .from('pantheria_jobs')
          .update({ status: 'completed', completed_at: new Date() })
          .eq('id', job.id);
        await db.from('costs').insert({
          story_id: job.story_id,
          source: 'pantheria',
          units: status.cost_credits,
          cost_usd: status.cost_credits * 0.05, // adjust based on plan
        });
      } else if (status.status === 'failed') {
        await db
          .from('pantheria_jobs')
          .update({ status: 'failed', error: status.error })
          .eq('id', job.id);
      }
      // if still 'processing' or 'queued', keep waiting
    } catch (err) {
      // log and continue with next job
      console.error(`Failed polling job ${job.id}`, err);
    }
  }
}
```

Poll frequency: every 30 seconds. Cron in QStash.

## Retry & failure handling

```typescript
async function callWithRetry<T>(
  fn: () => Promise<T>,
  opts = { maxRetries: 3, baseDelayMs: 1000 }
): Promise<T> {
  let lastErr: any;
  for (let attempt = 0; attempt < opts.maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      lastErr = err;
      if (err instanceof PantheriaError && err.status === 401) {
        // bearer token invalid — alert immediately, don't retry
        await alertAdmin('Pantheria token invalid', err);
        throw err;
      }
      if (err instanceof PantheriaError && err.status === 402) {
        // out of credits — alert and pause
        await alertAdmin('Pantheria credits exhausted', err);
        throw err;
      }
      // 5xx or network: retry with exponential backoff
      const delay = opts.baseDelayMs * Math.pow(2, attempt);
      await new Promise(r => setTimeout(r, delay));
    }
  }
  throw lastErr;
}
```

## Health check on startup

The worker should call `Pantheria.health()` on startup and log the result. If it fails, log a critical error but don't prevent the worker from running other jobs.

```typescript
// On worker boot
try {
  const health = await Pantheria.health();
  console.log(`✓ Pantheria reachable at ${health.time}`);
} catch (err) {
  console.error('✗ Pantheria UNREACHABLE — generation will fail until fixed');
  // optionally email Gonzalo
}
```

## Cost awareness

Every Pantheria call returns `cost_credits` in its job status. The worker logs this to the `costs` table per story. The admin dashboard surfaces:
- Cost per video
- Cost per day total
- Cost trend over the last 30 days
- Alert if any single video costs >$5 worth of credits

## Common patterns

### Producing one Format 1 video

```typescript
async function produceFormat1(story: Story) {
  const avatar = await getAvatar(story.avatar_id);
  const script = await getAsset(story.id, 'script');

  // Submit talking head + b-roll in parallel
  const [thJob, brollJob] = await Promise.all([
    Pantheria.talkingHead({
      avatar_image_url: avatar.reference_image_url,
      script: script.content,
      master_prompt: await readMasterPrompt(avatar.master_prompt_path),
      duration_seconds: 8,
    }),
    Pantheria.brollVideo({
      prompt: extractBrollPrompt(script.content),
      aspect_ratio: '1:1',
      duration_seconds: 8,
    }),
  ]);

  // Save jobs to db, status will be polled
  await db.from('pantheria_jobs').insert([
    { story_id: story.id, asset_kind: 'talking_head_video', pantheria_job_id: thJob.job_id, status: 'processing' },
    { story_id: story.id, asset_kind: 'broll_video', pantheria_job_id: brollJob.job_id, status: 'processing' },
  ]);

  await db.from('stories').update({ status: 'producing' }).eq('id', story.id);
}
```

### After all jobs complete, trigger merge

```typescript
async function tryTriggerMerge(storyId: string) {
  const jobs = await db.from('pantheria_jobs').select('*').eq('story_id', storyId);
  if (!jobs.data?.every(j => j.status === 'completed')) return; // not all done yet

  const assets = await db.from('assets').select('*').eq('story_id', storyId);
  const talkingHead = assets.data?.find(a => a.kind === 'talking_head_video');
  const broll = assets.data?.find(a => a.kind === 'broll_video');

  const mergeJob = await Pantheria.merge({
    scenes: [
      {
        type: 'broll',
        source_url: broll.url,
        duration_seconds: 8,
        position: { x: 0, y: 0, width: 1080, height: 960 },
        scale: 1.06,
      },
      {
        type: 'talking_head',
        source_url: talkingHead.url,
        duration_seconds: 8,
        position: { x: 0, y: 960, width: 1080, height: 960 },
        scale: 1.06,
      },
    ],
    subtitles: 'auto',
    watermark: { url: 'https://...isotype-white.svg', position: 'top-left' },
    output: { width: 1080, height: 1920, duration_seconds: 8 },
  });

  await db.from('pantheria_jobs').insert({
    story_id: storyId,
    asset_kind: 'final_merged_video',
    pantheria_job_id: mergeJob.job_id,
    status: 'processing',
  });
}
```
