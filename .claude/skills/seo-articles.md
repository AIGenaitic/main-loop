# Skill: SEO Articles

> Load this when generating the web article for a story (the long-form companion to the video).
> The video drives social discovery; the article drives Google + AdSense revenue.

## Goal

For every story published, produce one 800-1200 word article on `mainloop.news/articles/[slug]` that:
- Matches the same hook and angle as the video
- Ranks in Google for the news topic
- Passes AdSense quality requirements
- Provides genuine value beyond what the video covers
- Encourages cross-platform discovery (link to video, embed if possible)

## Article structure

```markdown
# [Headline matching video hook, but slightly longer for SEO]

[Lead paragraph: 2-3 sentences. State the news fact + why it matters. 50-70 words.]

## What happened

[Body: 200-300 words. Factual, sourced. What, who, when, where.]

> "Quote from source, max 15 words." — Source name, [link to original]

## Why it matters

[Body: 200-300 words. Analysis. Your angle. The contrarian take or the specific
numbers that make this important. This is where Main Loop's voice shows.]

## What's next

[Body: 200-300 words. Implications. Predictions. What to watch for.
If applicable, what the audience can do with this info.]

[Closing paragraph: 1-2 sentences. Strong opinion or cliffhanger. ~30 words.]

---

[Embed of Main Loop video on TikTok / YouTube — see embed pattern below]

---

## Related coverage

- [Internal link 1 to related Main Loop article]
- [Internal link 2 to related Main Loop article]

[External link to original source: e.g. "Read the original announcement on OpenAI's blog →"]
```

## SEO requirements

### URL slug

Format: `lowercase-words-separated-by-hyphens`. 3-7 words. Include the most important keyword.

Examples:
- `openai-launches-gpt-5-frontier-model`
- `nvidia-blackwell-ultra-leaks-performance`
- `apple-foundation-models-disappointing-benchmarks`

### Meta title (`<title>` tag)

50-60 characters. Include keyword + brand.

Format: `{Headline-like phrase} | Main Loop`

Example: `OpenAI launches GPT-5: what changed | Main Loop` (53 chars)

### Meta description

150-160 characters. Hook + key fact + soft CTA.

Example: `OpenAI just dropped GPT-5 with a 47% lift on reasoning benchmarks. Here's why Google should be worried—and what comes next.` (147 chars)

### NewsArticle schema (JSON-LD)

Every article page must include this in the `<head>`:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "[same as page H1]",
  "description": "[same as meta description]",
  "image": "[Pantheria-generated featured image URL on R2]",
  "datePublished": "[ISO 8601 timestamp]",
  "dateModified": "[ISO 8601 timestamp]",
  "author": {
    "@type": "Person",
    "name": "[Avatar persona name]",
    "url": "https://mainloop.news/authors/[avatar-slug]"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Main Loop",
    "logo": {
      "@type": "ImageObject",
      "url": "https://mainloop.news/logo.png"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://mainloop.news/articles/[slug]"
  }
}
</script>
```

### Open Graph + Twitter cards

```html
<meta property="og:title" content="[title]">
<meta property="og:description" content="[meta description]">
<meta property="og:image" content="[featured image URL, 1200x630]">
<meta property="og:url" content="https://mainloop.news/articles/[slug]">
<meta property="og:type" content="article">
<meta property="og:site_name" content="Main Loop">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:site" content="@mainloopnews">
<meta name="twitter:title" content="[title]">
<meta name="twitter:description" content="[meta description]">
<meta name="twitter:image" content="[featured image URL]">
```

### Internal linking

Every article links to AT LEAST 2 other Main Loop articles. The script writer should suggest these links based on topic similarity.

Format: contextual links inside body paragraphs, NOT a "related posts" footer block (Google undervalues those now).

Example:
> "This is the third release in OpenAI's monthly cadence — [we covered the previous one here](/articles/...) — but this time the benchmarks are different."

### External linking

Every article links to the original source ONCE. This is good SEO (outbound links to authoritative sources rank better) AND ethical journalism.

Format: at the bottom of the article: "Read the original announcement on [Source] →"

## AdSense compliance

Articles must:
- ✅ Be 800+ words of original content (no AI slop, no thin content)
- ✅ Have an author byline (avatar persona name)
- ✅ Have publish date and last-updated date
- ✅ Have working internal links and at least one external link
- ✅ Have a featured image generated via Pantheria (NOT scraped)
- ✅ Have a clear navigation back to the home page
- ✅ Include privacy policy, terms, contact pages site-wide
- ✅ Render fast (Core Web Vitals: LCP <2.5s, INP <200ms, CLS <0.1)

Articles must NOT:
- ❌ Reproduce more than 15 words verbatim from any source
- ❌ Include fabricated quotes
- ❌ Defame named individuals
- ❌ Cover banned categories (adult content, weapons, illegal substances, hate)
- ❌ Have AdSense ads in the first 500 pixels of viewport (TikTok of "ads above the fold", penalized)
- ❌ Have more than 3 ad units per article

## AdSense ad placement

Once approved (web hits 10K visits/month):

```
[Article header + lead paragraph]

[--- AD 1: in-article horizontal banner, after lead paragraph ---]

[H2 "What happened" + body]

[H2 "Why it matters" + body]

[--- AD 2: in-article horizontal banner, mid-article ---]

[H2 "What's next" + body]

[Closing paragraph]

[Video embed]

[--- AD 3: in-article horizontal banner, before related coverage ---]

[Related coverage internal links]

[External source link]
```

3 ads per article. No more (looks spammy, hurts UX).

## Featured image

Generated via Pantheria:

```typescript
const featured = await Pantheria.brollImage({
  prompt: `Editorial-style image for an article titled "${article.headline}".
           ${article.lead_paragraph}.
           Style: cinematic, dark, technological, no text on image.
           Composition: wide, balanced, suitable for 1200×630 social card.`,
  aspect_ratio: '16:9',
});
```

Save URL to article.featured_image_url. Used in:
- Article page hero
- Open Graph card
- Twitter card
- Related-articles thumbnail (cropped)

## Article writer prompt structure

When generating the article via Claude API in the worker:

```
You are an editorial writer for Main Loop, an AI/tech news brand.

Write an SEO-optimized article based on this story:
[story title, summary, source URL, key facts]

Requirements:
- 800-1200 words
- Match Main Loop's editorial voice (see editorial-voice skill: 70/20/10)
- Structure: Lead → What happened → Why it matters → What's next → Closing
- Include 1 quote from the source, max 15 words, in quote markup
- Suggest 2 internal Main Loop articles to link (provide topics; we'll match them)
- Suggest a featured image prompt (1 sentence, cinematic editorial)
- Output as JSON with fields: { headline, slug, meta_title, meta_description, content_markdown, internal_link_topics: [], external_source_url, featured_image_prompt }

Avoid: lazy buzzwords, neutral wire-service tone, banned topics (politics, crypto pump, celebrities).
```

## Tone calibration

Same as videos but slightly more measured for the longer format. The article can use 50-65% tech bro / 25-30% contrarian / 10-15% humor (vs the video's 70/20/10) because text gives more room for nuance.

## Updating articles

Articles can be updated when new info emerges. Update `dateModified` in schema.

If the news fundamentally changes (e.g., the company retracts the announcement), add an `## Update [date]` section at the top, don't rewrite the original content.
