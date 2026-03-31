# Influencer Campaign Management Pipeline — Build Plan

## Overview

End-to-end influencer marketing pipeline: discover relevant influencers by niche/audience fit, vet for brand safety and engagement authenticity, negotiate terms, create creative briefs, review submitted content before publish, track post performance, and generate campaign ROI report.

**Distinct from ad-campaign:** Ad-campaign produces paid media creative (ad copy, media plans). This pipeline manages human talent relationships — discovery, vetting, negotiation, content approval, and performance measurement across individual influencers.

---

## Agent Roster

| Agent | Model | Role |
|-------|-------|------|
| **talent-scout** | claude-haiku-4-5 | Discovers influencers by niche, analyzes audience demographics, engagement rates, content style fit |
| **vetting-analyst** | claude-sonnet-4-6 | Brand safety deep-dive: content history review, engagement authenticity (fake follower detection), controversy screening |
| **deal-negotiator** | claude-opus-4-6 | Highest-stakes phase — structures compensation, deliverables, usage rights, exclusivity terms |
| **creative-director** | claude-sonnet-4-6 | Writes creative briefs for each influencer, reviews submitted content against brief and brand guidelines |
| **performance-analyst** | claude-sonnet-4-6 | Tracks post metrics, calculates per-influencer ROI, identifies top/bottom performers |
| **campaign-reporter** | claude-haiku-4-5 | Compiles final campaign wrap report with insights and recommendations |

## Phase Pipeline

```
talent-discovery → brand-safety-vetting ──┐
                         │                │
                    approve → negotiate-terms → create-briefs → content-review
                    reject → (skip)                                   │
                                                         ┌── revise ──┘
                                                         └──► create-briefs (rework)
                                                         approve ↓
                                                    track-performance → compile-report → wrap-report
```

### Phase Details

1. **talent-discovery** (agent: talent-scout)
   - Read campaign brief from `sample-input/campaign-brief.yaml`
   - Identify 8-12 potential influencers across tiers (macro, mid-tier, micro, nano)
   - Profile each: estimated followers, engagement rate, content style, audience demographics, platform
   - Output structured roster to `output/influencer-roster.yaml`

2. **brand-safety-vetting** (agent: vetting-analyst)
   - Read `output/influencer-roster.yaml` and `config/brand-safety-criteria.yaml`
   - Deep analysis per influencer: content history red flags, engagement authenticity score, audience quality, controversy risk
   - Decision contract: `{verdict: "advance"/"reject", reasoning: "..."}`
   - Write vetted roster to `output/vetted-roster.yaml` (only approved influencers)
   - Write vetting report to `output/vetting-report.md` (full analysis for all, including rejected with reasons)

3. **negotiate-terms** (agent: deal-negotiator)
   - Read `output/vetted-roster.yaml`, `config/budget-params.yaml`, `config/rate-benchmarks.yaml`
   - Structure deal terms per influencer: compensation (flat fee + performance bonus), deliverables (post count, format, platform), usage rights, exclusivity window, timeline
   - Use sequential-thinking for budget allocation across influencer tiers
   - Write `output/deal-terms.yaml` — structured terms per influencer

4. **create-briefs** (agent: creative-director)
   - Read `output/deal-terms.yaml`, `config/brand-guidelines.yaml`, `config/campaign-messaging.yaml`
   - Create individualized creative briefs per influencer (tailored to their content style)
   - Include: key messages, do's/don'ts, required disclosures (#ad, #sponsored), content format specs, reference examples
   - If `output/revision-feedback.md` exists, incorporate feedback
   - Write `output/creative-briefs/` — one brief per influencer as markdown

5. **content-review** (agent: creative-director)
   - Read `output/creative-briefs/`, `config/brand-guidelines.yaml`, simulated submissions from `sample-input/content-submissions/`
   - Evaluate each submission: brand alignment, messaging accuracy, disclosure compliance, production quality, authenticity
   - Decision contract: `{verdict: "advance"/"revise", reasoning: "..."}`
   - On revise: write specific feedback to `output/revision-feedback.md`
   - On advance: write approved content log to `output/approved-content.yaml`

6. **track-performance** (agent: performance-analyst)
   - Read `output/approved-content.yaml`, `config/kpi-targets.yaml`, simulated metrics from `sample-input/performance-data.yaml`
   - Calculate per-influencer: impressions, engagement rate, clicks, conversions, CPE (cost per engagement), CPA, earned media value
   - Rank influencers by ROI
   - Write `output/performance-tracker.yaml`

7. **compile-report** (command phase)
   - Shell script assembles all outputs into `output/campaign-report/`

8. **wrap-report** (agent: campaign-reporter)
   - Read all outputs in `output/campaign-report/`
   - Generate executive campaign wrap report: overall ROI, top performers, lessons learned, recommendations for next campaign
   - Write `output/campaign-wrap-report.md`

## Workflow Definitions

### Main: `run-influencer-campaign`
Full pipeline: discovery → vetting → negotiation → briefs → review (with rework) → performance → report

### Quick: `quick-discovery`
Discovery + vetting only — useful for talent scouting without committing to a campaign.

## MCP Servers

- **filesystem** — read/write all project files
- **sequential-thinking** — structured reasoning for negotiation strategy and budget allocation

## Directory Structure

```
workflows/influencer-campaign/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   ├── mcp-servers.yaml
│   └── schedules.yaml
├── config/
│   ├── brand-guidelines.yaml        # Brand voice, visual identity, do's/don'ts
│   ├── brand-safety-criteria.yaml   # Red flag keywords, controversy thresholds, minimum engagement authenticity
│   ├── budget-params.yaml           # Total influencer budget, tier allocation percentages
│   ├── rate-benchmarks.yaml         # Industry rate benchmarks by tier/platform/content type
│   ├── campaign-messaging.yaml      # Key messages, hashtags, campaign theme, required disclosures
│   └── kpi-targets.yaml             # Target CPE, CPA, engagement rate, EMV benchmarks
├── templates/
│   ├── creative-brief-template.md   # Structure for per-influencer briefs
│   └── wrap-report-template.md      # Structure for final campaign report
├── sample-input/
│   ├── campaign-brief.yaml          # Demo: FreshBlend smoothie subscription launch
│   ├── content-submissions/         # Simulated influencer content submissions for review
│   │   ├── influencer-001.md
│   │   ├── influencer-002.md
│   │   └── influencer-003.md
│   └── performance-data.yaml        # Simulated post-publish performance metrics
├── output/                          # All generated deliverables
│   ├── creative-briefs/             # Per-influencer brief files
│   └── campaign-report/             # Assembled final package
├── scripts/
│   └── compile-report.sh            # Assembles outputs into campaign-report/
├── CLAUDE.md
└── README.md
```

## Key Design Decisions

- **Opus only for negotiation** — compensation structuring is the highest-leverage decision (real money). All other agents use Sonnet or Haiku.
- **Creative director dual-role** — same agent writes briefs AND reviews content, ensuring consistency between what was asked and what's evaluated.
- **Simulated content submissions** — since we can't actually receive influencer content, sample-input/ contains realistic mock submissions for the review phase to process.
- **Structured YAML rosters** — influencer-roster.yaml and deal-terms.yaml are machine-readable for potential CRM/platform integration.
- **Per-influencer briefs** — each influencer gets a tailored brief (not one generic brief) because influencer marketing success depends on authentic fit with each creator's style.
- **Tiered discovery** — the talent scout profiles influencers across macro/mid/micro/nano tiers to demonstrate budget-efficient influencer mix strategy.
- **Brand safety as a gate** — vetting is a hard decision phase. Rejected influencers don't proceed — this prevents brand risk from flowing downstream.
