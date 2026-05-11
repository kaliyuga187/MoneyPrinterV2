# MoneyPrinterV2 — Monetization Strategy (DRAFT)

> Status: **draft**. MoneyPrinterV2 is an open-source content-automation toolkit (Twitter bot, YouTube Shorts automator, affiliate marketing, local-biz outreach). Project is already MIT-licensed with a Buy-Me-a-Coffee link — that's donations, not a revenue model. This doc proposes mechanics that actually scale.

## What's monetizable

The repo is OSS and self-hostable, so direct license sales are off the table. Three realistic surfaces:

1. **Managed / hosted version** — users who don't want to run Python + Go + CRON jobs themselves.
2. **Affiliate revenue share** — the toolkit already does Amazon affiliate posting; capture a slice.
3. **Pro modules / extensions** — keep the core OSS, sell premium niches (better LLM prompts, niche scrapers, paid scheduler integrations).

## Revenue mechanics

### A. Hosted SaaS (primary)

- Tiered hosting of the existing modules, no self-hosting needed.
- Pricing sketch:

| Tier | Price | Includes |
| --- | --- | --- |
| Free | $0 | 1 connected social account, 5 posts/mo |
| Starter | $19/mo | 3 accounts, 100 posts/mo, affiliate auto-tag |
| Growth | $79/mo | 10 accounts, 1000 posts/mo, local-biz outreach (100 emails/mo) |
| Scale | $299/mo | unlimited accounts, 10k posts/mo, dedicated outreach throughput |

- BYOK supported (user supplies their own OpenAI/Anthropic key) for the bottom tier to keep COGS near zero.

### B. Affiliate rev-share (secondary, low-friction)

- The Amazon affiliate module already exists. Add a fallback: when a user doesn't configure their own Amazon Associates tag, post under the platform tag — split commissions 50/50.
- Most users either don't have a tag or won't bother — meaningful long-tail revenue.

### C. Pro modules marketplace (tertiary)

- Niche-specific prompt packs ($29 one-shot).
- Premium scrapers / data sources behind paywall.
- Custom outreach templates with proven open rates.

### D. Carbium swap-fee hook — N/A

MoneyPrinterV2 has no on-chain or wallet surface today. Carbium swap skill does not apply. Skip.

## Sequencing

1. Add Stripe + a one-page pricing route (the `paywall-subscription` skill in openclaw covers this pattern; it is parked but ready when subscriptions become primary).
2. Ship Starter tier first — most users land there; validates that hosting cost stays below price.
3. Layer in affiliate rev-share once 100+ paying users exist (one-line change in the affiliate module, big revenue tail).
4. Marketplace ships last — needs creator-side onboarding.

## Out of scope for this draft

- Selling the OSS code itself (forbidden by MIT license; would also alienate community).
- Token / Web3 distribution — no fit with the audience.
- Enterprise licensing — wrong ICP for a content-automation toolkit.

## Open questions for the operator

- Is the upstream project (FujiwaraChoki/MoneyPrinterV2) yours, or is this a fork? If a fork, branding/distribution needs to clearly differentiate.
- Discord community size? (Determines whether to launch hosted version via community first, or via paid acquisition.)
- Existing affiliate revenue baseline? (Sets the bar for what "affiliate rev-share" needs to clear to matter.)
