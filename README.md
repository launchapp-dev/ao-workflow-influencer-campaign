# Influencer Campaign Management Pipeline

End-to-end influencer marketing pipeline: talent discovery, brand safety vetting, deal negotiation, creative briefs, content review, performance tracking, and ROI reporting.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INFLUENCER CAMPAIGN PIPELINE                              │
└─────────────────────────────────────────────────────────────────────────────┘

  [talent-discovery]
   talent-scout / haiku
   Discover 8-12 influencers
   across macro/mid/micro/nano
          │
          ▼
  [brand-safety-vetting] ◄──── REWORK (max 2x) ──────────────────────────────┐
   vetting-analyst / sonnet                                                    │
   Engagement auth, content                                                    │
   history, controversy risk                                                   │
      │                                                                        │
      ├── reject ──────────────────────────────────────────────────────────────┘
      │
      └── advance
          │
          ▼
  [negotiate-terms]
   deal-negotiator / OPUS
   Compensation, deliverables,
   usage rights, exclusivity
          │
          ▼
  [create-briefs] ◄─────────────── REWORK (max 3x) ───────────────────────────┐
   creative-director / sonnet                                                   │
   Individualized per-influencer                                               │
   creative briefs                                                              │
          │                                                                    │
          ▼                                                                    │
  [content-review]                                                             │
   creative-director / sonnet                                                  │
   Review submissions vs briefs                                                │
      │                                                                        │
      ├── revise ──────────────────────────────────────────────────────────────┘
      │
      └── advance
          │
          ▼
  [track-performance]
   performance-analyst / sonnet
   CPE, CPA, EMV, ROI
   per influencer
          │
          ▼
  [compile-report]
   (bash script)
   Assemble outputs
          │
          ▼
  [wrap-report]
   campaign-reporter / haiku
   Executive campaign wrap report
          │
          ▼
       PR merged ✓
```

## Quick Start

```bash
cd workflows/influencer-campaign
ao daemon start

# Run the full pipeline
ao queue enqueue \
  --title "FreshBlend Q2 Launch" \
  --description "Influencer campaign for FreshBlend smoothie subscription launch" \
  --workflow-ref run-influencer-campaign

# Scout talent only (no commitment)
ao workflow run quick-discovery

# Monitor progress
ao daemon stream --pretty
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **talent-scout** | claude-haiku-4-5 | Discovers influencers across tiers (macro/mid/micro/nano), profiles audience demographics and engagement rates |
| **vetting-analyst** | claude-sonnet-4-6 | Brand safety deep-dive: engagement authenticity, content history, controversy screening, audience quality |
| **deal-negotiator** | claude-opus-4-6 | Structures compensation (flat fee + performance bonus), deliverables, usage rights, exclusivity terms |
| **creative-director** | claude-sonnet-4-6 | Writes individualized creative briefs; reviews submitted content against briefs and brand guidelines |
| **performance-analyst** | claude-sonnet-4-6 | Tracks post metrics, calculates CPE/CPA/EMV/ROI per influencer, ranks performance |
| **campaign-reporter** | claude-haiku-4-5 | Compiles executive campaign wrap report with insights and next-campaign recommendations |

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 specialized agents, each with focused expertise |
| **Decision contracts** | `brand-safety-vetting` (advance/reject) and `content-review` (advance/revise) |
| **Rework loops** | Vetting failure → re-discovery; content issues → brief revision (max 3x) |
| **Phase routing** | `on_verdict: reject → talent-discovery` restarts discovery if vetting fails |
| **Model diversity** | Haiku for discovery/reporting, Sonnet for analysis, **Opus for negotiation** |
| **Command phase** | `compile-report` uses bash to assemble outputs |
| **Output contracts** | Structured YAML rosters, deal terms, performance trackers |
| **Sequential thinking** | Vetting analysis, budget allocation, performance analysis |
| **Multiple workflows** | `run-influencer-campaign` (full) + `quick-discovery` (scouting only) |
| **Scheduled automation** | Weekly Monday 9am campaign trigger |

## Requirements

### API Keys
None required for base operation (uses Claude models via AO).

### MCP Servers (auto-installed via npx)
- `@modelcontextprotocol/server-filesystem` — file read/write
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning

### Tools
- Node.js 18+ (for npx MCP servers)
- `ao` CLI installed and configured
- bash (for compile-report phase)

## Project Structure

```
workflows/influencer-campaign/
├── .ao/workflows/
│   ├── agents.yaml           # 6 agent profiles
│   ├── phases.yaml           # 8 pipeline phases
│   ├── workflows.yaml        # run-influencer-campaign + quick-discovery
│   ├── mcp-servers.yaml      # filesystem + sequential-thinking
│   └── schedules.yaml        # weekly Monday 9am trigger
├── config/
│   ├── brand-guidelines.yaml       # Brand voice, visual identity, do's/don'ts
│   ├── brand-safety-criteria.yaml  # Red flags, thresholds, vetting criteria
│   ├── budget-params.yaml          # Campaign budget and tier allocations
│   ├── rate-benchmarks.yaml        # Industry rate benchmarks by tier/platform
│   ├── campaign-messaging.yaml     # Key messages, hashtags, campaign theme
│   └── kpi-targets.yaml            # Target CPE, CPA, EMV benchmarks
├── templates/
│   ├── creative-brief-template.md  # Per-influencer brief structure
│   └── wrap-report-template.md     # Executive report structure
├── sample-input/
│   ├── campaign-brief.yaml         # Demo: FreshBlend smoothie subscription
│   ├── content-submissions/        # Simulated influencer submissions
│   └── performance-data.yaml       # Simulated post-publish metrics
├── scripts/
│   └── compile-report.sh           # Assembles output into campaign-report/
├── output/                         # Generated deliverables (git-ignored)
│   ├── creative-briefs/
│   └── campaign-report/
├── CLAUDE.md
└── README.md
```

## Sample Campaign

The included sample input (`sample-input/campaign-brief.yaml`) runs a demo campaign for **FreshBlend** — a DTC smoothie subscription brand launching a new product line targeting health-conscious millennials and Gen Z consumers. The pipeline demonstrates:

- Discovering wellness/fitness influencers across tiers
- Vetting for brand-safe content history (no junk food sponsorships, no fitness misinformation)
- Negotiating a $75K influencer budget across 8 confirmed creators
- Creating tailored briefs for each creator's style (gym content vs. lifestyle vs. recipe creator)
- Reviewing simulated submissions for FTC compliance and brand alignment
- Generating full ROI analysis and executive wrap report
