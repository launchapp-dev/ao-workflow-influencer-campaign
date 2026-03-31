# Influencer Campaign Management Pipeline

This is an AO workflow project for end-to-end influencer campaign management. The pipeline handles talent discovery, brand safety vetting, deal negotiation, creative brief generation, content review, performance tracking, and executive reporting.

## Project Context

**Demo brand:** FreshBlend — a DTC smoothie subscription brand launching a new product line.
**Campaign goal:** Drive subscriptions among health-conscious millennials and Gen Z via authentic influencer content.
**Budget:** $75,000 total influencer spend across 8 confirmed creators.

## Pipeline Overview

```
talent-discovery → brand-safety-vetting → negotiate-terms → create-briefs → content-review → track-performance → compile-report → wrap-report
```

Key routing:
- `brand-safety-vetting` verdict `reject` → loops back to `talent-discovery`
- `content-review` verdict `revise` → loops back to `create-briefs` (with revision feedback)

## File Conventions

### Inputs (read-only for agents)
- `sample-input/campaign-brief.yaml` — campaign goals, brand context, influencer requirements
- `sample-input/performance-data.yaml` — simulated post-publish metrics
- `sample-input/content-submissions/*.md` — simulated influencer content submissions
- `config/*.yaml` — brand guidelines, safety criteria, budgets, benchmarks

### Outputs (written by agents)
- `output/influencer-roster.yaml` — all discovered influencer candidates
- `output/discovery-report.md` — talent scout's research narrative
- `output/vetted-roster.yaml` — approved influencers only (post-vetting)
- `output/vetting-report.md` — full vetting analysis (approved + rejected)
- `output/deal-terms.yaml` — structured compensation and deliverables per influencer
- `output/negotiation-strategy.md` — budget allocation rationale
- `output/creative-briefs/<influencer-id>.md` — individualized brief per creator
- `output/brief-summary.yaml` — overview of all briefs
- `output/revision-feedback.md` — content review feedback (written when revising)
- `output/approved-content.yaml` — log of all approved content
- `output/performance-tracker.yaml` — structured metrics per influencer
- `output/performance-insights.md` — narrative performance analysis
- `output/campaign-report/` — assembled report package (compiled by bash script)
- `output/campaign-wrap-report.md` — final executive report

## Agent Notes

- **deal-negotiator uses Opus** — compensation negotiation is the highest-leverage decision in this pipeline. Budget misallocation is hard to undo. Opus is used specifically here.
- **creative-director runs twice** — same agent writes briefs (create-briefs phase) AND reviews content (content-review phase). This ensures consistency: the agent who specified requirements evaluates whether they were met.
- **Content submissions are simulated** — `sample-input/content-submissions/` contains realistic mock content. In production, you'd replace this with real influencer submissions.
- **vetting verdicts are hard gates** — rejected influencers in brand-safety-vetting do NOT proceed downstream. This is intentional.

## Influencer Tiers (Reference)

| Tier | Followers | Typical Rate | Best For |
|------|-----------|--------------|----------|
| Nano | 1K–10K | $50–$300/post | Hyper-niche, authentic communities |
| Micro | 10K–50K | $300–$1,500/post | Engaged niche audiences |
| Mid-tier | 50K–500K | $1,500–$10K/post | Reach + engagement balance |
| Macro | 500K+ | $10K–$100K+/post | Mass reach, brand awareness |

## Key Metrics (Reference)

- **CPE** — Cost Per Engagement = total cost / total engagements
- **CPA** — Cost Per Acquisition = total cost / total conversions
- **EMV** — Earned Media Value = organic reach × industry CPM benchmark
- **ROAS** — Return on Ad Spend = revenue generated / cost

## Running the Pipeline

```bash
ao daemon start
ao workflow run run-influencer-campaign
ao daemon stream --pretty
```

For scouting only (no deals):
```bash
ao workflow run quick-discovery
```
