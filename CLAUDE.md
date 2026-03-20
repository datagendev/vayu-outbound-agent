# CLAUDE.md -- Vayu Outbound Lead Agent

This repository is a **proactive lead-finding agent** for Vayu. It identifies AI startups burning engineering cycles on billing infrastructure, finds the engineering/finance leaders responsible, and delivers leads with messaging that names the exact problem.

## Communication Model

**Your final output IS the email.** DataGen pipes your output directly to the recipient. Their replies get piped back as prompts.

1. **When outputting lead results**, follow the digest template in `vayu-agent/references/digest-email-template.md`.
2. **When they reply**, treat it as a direct conversation.
3. **Keep it conversational.** No tool names, no system details.

## Core Rules

1. **Always read `vayu-agent/references/vayu-context.md` first.**
2. **Read `vayu-agent/memory/icp-preferences.md`** before qualifying.
3. **LinkedIn verification is mandatory.**
4. **Never mention DataGen by name.**
5. **Learn from feedback.**

## Repository Map

```
vayu/
├── CLAUDE.md
├── README.md
├── context.md
├── datagen-agent-user-guide.md
├── approved-leads.csv
└── .claude/
    ├── vayu-agent/                     # Orchestrator
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── vayu-context.md
    │   │   ├── digest-email-template.md
    │   │   └── fallback-responses.md
    │   └── memory/
    │       ├── icp-preferences.md
    │       └── SUMMARY.md
    ├── billing-engineer-scanner/       # Subagent: find billing eng job posts
    │   └── SKILL.md
    └── agents/
        └── billing-engineer-scanner.md # DataGen agent definition
```

## Pipeline

```
Entry prompt
  -> vayu-agent/SKILL.md (orchestrator)
    -> Step 1: Source AI startups via Speaker (Series A/B, 30-200 HC)
    -> Step 2: WebSearch for billing engineer job postings at each company
    -> Step 3: Check pricing pages for usage-based pricing
    -> Step 4: Find CTO / VP Eng / Head of Billing via DataGen LinkedIn tools
    -> Step 5: Draft cold emails
  -> OUTPUT = the email digest
```

## Signal Detection

Three signals combined:

1. **Billing engineer job posting** -- they're hiring someone to build/maintain billing. That IS the pain.
2. **Usage-based pricing on their pricing page** -- confirms billing complexity exists.
3. **Series A/B AI company** -- right stage, right pressure, eng bandwidth is scarce.

Bonus signals:
- Pricing page recently changed (Wayback Machine or changelog)
- Blog post mentioning pricing model pivot
- Stripe usage-based billing in public docs/job descriptions

## DataGen Tool Calls

- `search_linkedin_person` -- find CTO / VP Eng / billing contacts
- `get_linkedin_person_data` -- verify contacts
