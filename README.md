# Lumis — System Design

**[Lumis](https://www.lumis.quest)** is a Stoic journaling app on the [App Store](https://apps.apple.com/app/id6774438347): Marcus Aurelius, Seneca, and Epictetus as AI mentors. I design and build it solo. This is how it works.

![Lumis system design](lumis-system-design.jpg)

*Architecture snapshot — July 2026. The diagram shows control classes, deliberately not implementation specifics.*

## The system in one pass

An **Expo / React Native** iOS app talks to a **Hono-on-Bun** API on Railway. Every request carries a Supabase JWT, verified server-side per request. AI mentor conversations run **server-side only** against Anthropic Claude — a Sonnet tier for mentor dialogue, a Haiku tier for utility work — with prompt caching for cost and a hand-built voice layer so mentors never read as generated text. **Supabase** (Postgres + Auth) holds the data with row-level security on every user table; the client reads its own rows directly under RLS, but all writes with business meaning go through the API. Daily wisdom content is pre-generated nightly in batch rather than per-request — a cost and citation-integrity decision.

**Payments** are server-authoritative by design: RevenueCat pushes signed webhooks (verified with constant-time comparison, deduplicated, sandbox-rejected in production), the client triggers an authenticated sync after purchase, and entitlement is computed from a stored expiry rather than trusting revoke events to arrive. A spoofed client grants itself nothing — entitlement columns in Postgres are writable only by the server.

**Safety is architectural, not decorative.** A crisis classifier screens every user input *before* the mentor model sees it; crisis signals return real resources (988, Crisis Text Line) instead of an AI reply, and the event log stores zero message content by schema design. AI data-sharing consent is enforced at the API — no consent, no model call, 403. Telemetry (Sentry ×2, PostHog) scrubs PII before events leave the device. Account deletion cascades across every provider. Nightly backups are encrypted with a key that lives offline, outside CI entirely.

**The ads engine** is a Remotion video factory: a curated problem bank → Claude copywriting in the actual in-app mentor voice → ElevenLabs narration with character-level timestamps driving voice-synced typography → render → a machine QA gate (loudness, aspect, brand-pixel and banned-claims checks) → a human approval queue with a rejection-feedback loop. It has no auto-publish path — no machine posts without a human. A weekly analytics loop scrapes performance data (with a prompt-injection guard on scraped text) and can only *stage* recommendations for human promotion.

**The website** ([lumis.quest](https://www.lumis.quest), Next.js on Vercel) runs segment landing pages with per-segment App Store attribution and a free rate-limited "Ask Marcus" tool, on its own isolated Supabase project with RLS and zero anonymous policies.

## Design principles that shaped it

1. **The server is the source of truth** — for entitlement, for consent, for identity.
2. **Defense in depth over single controls** — RLS *plus* column-level grants *plus* least-privilege role audits, with SQL tests asserting the invariants.
3. **Bound every input** — schema validation and hard length caps on anything that reaches a model; tiered rate limits at every entry point.
4. **Humans gate outbound content** — the ad factory can render, score, and queue, but never post.
5. **Safety before generation** — the crisis gate runs before the mentor, not after.

Built by [Max Harar](https://maxharar.com) · more engineering: [passk](https://github.com/MaxHarar/passk), [sierra-tau-demo](https://github.com/MaxHarar/sierra-tau-demo)
