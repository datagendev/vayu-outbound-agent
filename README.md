# Vayu Outbound Lead Agent

A proactive lead-finding agent for [Vayu](https://withvayu.com), a usage-based billing and revenue automation platform. The agent identifies AI startups burning engineering cycles on billing infrastructure, finds the technical leaders responsible, and delivers leads with messaging that names the exact problem.

## How It Works

```
1. Source AI startups via Speaker API (Series A/B, 30-200 employees)
2. WebSearch for billing engineer job postings at each company
3. Check pricing pages for usage-based pricing (confirms billing complexity)
4. Find CTO / VP Eng / Head of Infrastructure via DataGen LinkedIn tools
5. Draft cold emails referencing the specific signal found
6. Output numbered lead digest
```

## Why Billing Engineer Job Postings

Most outbound agents use proxy signals. Vayu's primary signal is **direct evidence of the pain**:

A company posting a "billing engineer" or "monetization engineer" role is literally saying: *"We need someone to build/maintain our billing system."* That's exactly what Vayu replaces.

| Signal | What It Means | How We Detect |
|--------|---------------|---------------|
| Billing engineer job posting | Actively trying to hire for billing work | WebSearch job boards |
| Usage-based pricing on website | Billing complexity confirmed | WebSearch + WebFetch pricing page |
| Series A/B AI company | Eng bandwidth is scarce, can't afford to waste on billing | Speaker `companies_full` |
| Pricing page recently changed | Just pivoted pricing, billing needs rework | WebSearch changelog/blog |

## Pipeline

| Step | Tool | What it does |
|------|------|-------------|
| **Source companies** | Speaker API | AI startups at right stage + funding |
| **billing-engineer-scanner** | Subagent (WebSearch, parallel) | Checks job boards + pricing pages per company |
| **Contact finder** | DataGen LinkedIn tools | CTO, VP Eng, Head of Infra |
| **vayu-agent** | Orchestrator | Chains pipeline, drafts emails, processes feedback |

## Digest Format

```
LEAD 1: Acme AI

Signals: Hiring "billing infrastructure engineer" + usage-based pricing
Evidence: https://jobs.lever.co/acme-ai/billing-engineer
Company: acmeai.com | 85 employees | $30M Series A
Contact: Jane Smith, CTO
LinkedIn: https://linkedin.com/in/janesmith

Draft email:
> Subject: Billing eating sprints?
>
> Jane -- saw Acme AI is hiring a billing infrastructure engineer.
> That usually means your team spent the last quarter rewiring
> the billing pipeline instead of shipping product.
>
> Worth a 15-min look at how to get those sprints back?
```

## Feedback Loop

| Command | Example | What happens |
|---------|---------|-------------|
| Approve | `approve 1, 3` | Saved to approved-leads.csv |
| Reject | `reject 2 -- uses Stripe already` | Logged, agent learns |
| Deep dive | `more on 1` | Checks GitHub, blog, integration docs |
| Monitor | `watch Acme AI` | Tracks pricing page changes |
| ICP tune | `focus on AI agent companies only` | Narrows targeting |
| Messaging tune | `the "billing eating sprints" angle works` | Learns preferred hooks |

## Deployment

Deployed on [DataGen](https://datagen.dev) as a Claude Code agent.

```bash
# Deploy
datagen agents deploy <agent-id>

# Configure secrets
datagen agents config <agent-id> --secrets "DATAGEN_API_KEY,SPEAKER_API_KEY,CLAUDE_CODE_OAUTH_TOKEN"

# Trigger a run
datagen agents run <agent-id> --payload '{"message": "Find AI startups with billing engineer job postings"}'

# Schedule weekly
datagen agents schedule <agent-id> --cron "0 9 * * 2" --timezone "America/New_York" --name "Vayu weekly billing signal scan"

# Check logs
datagen agents logs <agent-id>
```

## Repo Structure

```
vayu/
├── CLAUDE.md                     # Agent navigation guide
├── README.md                     # This file
├── context.md                    # Vayu company context
├── datagen-agent-user-guide.md   # Business context
├── approved-leads.csv            # Approved leads output
└── .claude/
    ├── agents/
    │   └── billing-engineer-scanner.md  # Agent definition
    ├── vayu-agent/                      # Orchestrator
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── vayu-context.md
    │   │   ├── digest-email-template.md
    │   │   └── fallback-responses.md
    │   └── memory/
    │       ├── icp-preferences.md
    │       └── SUMMARY.md
    └── billing-engineer-scanner/        # Subagent skill
        └── SKILL.md
```
