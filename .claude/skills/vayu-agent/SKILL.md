---
name: vayu-agent
description: "Orchestrator for Vayu outbound lead agent. Finds AI startups with engineers building billing infrastructure. Sources from Speaker, checks job postings for billing engineer roles, verifies usage-based pricing, finds CTO/VP Eng contacts. TRIGGERS: (1) 'Run the agent' or 'find leads', (2) 'Watch {company}', (3) Feedback replies."
---

# Vayu Outbound Lead Agent

## Context
Read @.claude/skills/vayu-agent/references/vayu-context.md for Vayu product, ICP, pain segment.
Read @.claude/skills/vayu-agent/references/digest-email-template.md for lead output format.
Read @.claude/skills/vayu-agent/references/fallback-responses.md for partial result handling.

## Memory
Check @.claude/skills/vayu-agent/memory/icp-preferences.md before qualifying leads.
Check @.claude/skills/vayu-agent/memory/SUMMARY.md for last run context.

## Pipeline

```
1. Load context and memory
2. Source AI startups via Speaker API
3. Check for billing engineer job postings (WebSearch, parallel)
4. Check pricing pages for usage-based pricing (WebSearch, parallel)
5. Find and verify CTO / VP Eng contacts
6. Draft cold emails
7. Compose numbered lead digest
```

## Tools & Subagents

| Step | Tool | Type |
|------|------|------|
| Source companies | Speaker API via custom tool or direct query | DataGen executeCode |
| Billing eng jobs | WebSearch | Built-in (per company, parallel via subagent) |
| Pricing page check | WebSearch | Built-in (per company) |
| Contact search | DataGen `search_linkedin_person` | executeTool |
| Contact verify | DataGen `get_linkedin_person_data` | executeTool |

## CSV Output

Approved leads append to: `approved-leads.csv`

Columns: `date,company,slug,website,headcount,funding,signals,contact_name,contact_title,contact_linkedin,draft_subject,draft_email,status`

---

### Step 1: Load context and memory
- Read vayu-context.md, icp-preferences.md, SUMMARY.md

### Step 2: Source AI startups via Speaker

Query Speaker for AI/SaaS companies at the right stage:

```sql
SELECT name, slug, headcount, hq, web, desc, funding_total, funding_last_round
FROM companies_full
WHERE cc = 'us'
  AND headcount BETWEEN 30 AND 200
  AND type = 'Privately Held'
  AND founded >= 2020
  AND funding_last_round IN ('seed', 'series_a', 'series_b')
  AND (desc ILIKE '%AI %' OR desc ILIKE '%artificial intelligence%'
       OR desc ILIKE '%machine learning%' OR desc ILIKE '%LLM%'
       OR desc ILIKE '%generative%')
  AND desc NOT ILIKE '%consulting%'
  AND desc NOT ILIKE '%agency%'
ORDER BY funding_total DESC NULLS LAST
LIMIT 30
```

If Speaker isn't available, use WebSearch: `"AI startup" "Series A" OR "Series B" 2024 2025`

### Step 3: Check for billing engineer job postings

For each company from Step 2, launch a `billing-engineer-scanner` subagent (parallel):

WebSearch per company:
```
"{company_name}" hiring "billing engineer" OR "monetization engineer" OR "billing infrastructure" OR "revenue engineer" site:linkedin.com OR site:greenhouse.io OR site:lever.co OR site:ashbyhq.com
```

Also check:
```
"{company_name}" hiring "billing" OR "metering" OR "usage tracking" OR "invoicing"
```

**Signal strength:**
- Direct "billing engineer" posting = STRONG (they're explicitly hiring for this)
- "Billing" mentioned in backend/infra eng role = MODERATE (billing is part of someone's job)
- No billing-related postings = check Step 4 pricing page before disqualifying

### Step 4: Check pricing pages for usage-based pricing

WebSearch per company:
```
site:{company_domain} pricing
```

Or WebFetch their pricing page directly. Look for:
- "Usage-based" / "consumption-based" / "pay per use"
- "Per API call" / "per token" / "per agent" / "per seat + usage"
- "Metered" / "volume-based"
- "Contact sales" for enterprise (suggests complex pricing)
- Pricing calculator or usage estimator

**Signal strength:**
- Usage-based pricing visible = STRONG (billing complexity confirmed)
- "Contact sales" only = MODERATE (complex pricing likely)
- Flat per-seat pricing = WEAK (may not need Vayu)

### Qualification

**Pass** (2+ signals):
- Billing engineer job posting + usage-based pricing
- AI company + usage-based pricing + Series A/B
- Billing engineer posting + recent funding

**Disqualify:**
- Flat per-seat SaaS pricing only (no usage component)
- Already using Stripe Billing, Chargebee, or Zuora (check job descriptions for mentions)
- Pre-revenue / no pricing page yet (too early)
- > 300 employees (likely have billing team already)
- Check icp-preferences.md for additional rules

### Step 5: Find and verify contacts

Priority order:
1. CTO / Co-Founder (technical)
2. VP Engineering / Head of Engineering
3. Head of Infrastructure / Platform
4. VP Finance / Head of Finance
5. Founder/CEO (if < 30 employees)

For each:
- `search_linkedin_person` by company + title keywords
- `get_linkedin_person_data` to verify current role
- LinkedIn verification mandatory

### Step 6: Draft cold emails

For each qualified lead, write a 3-line email:

```
Subject: 2-5 words (label the problem, not the pitch)

{Line 1: Name the situation -- engineers building billing}

{Line 2: One insight -- the hidden cost or consequence}

{Line 3: Inquisition -- "Am I close?"}
```

**Key angles for Vayu:**
- "Your engineers aren't billing engineers" -- eng time is the scarcest resource
- "Every pricing change = another eng sprint" -- pricing iteration is blocked by code
- "You didn't raise a Series B to build invoicing" -- reframe the opportunity cost
- "Finance is filing tickets to change pricing" -- wrong workflow

**Example:**
```
Subject: Billing eating sprints?

{first_name} -- saw {company} just updated pricing again. That usually means an engineer spent two weeks rewiring the billing pipeline instead of shipping product.

Vayu lets finance own pricing changes without engineering tickets. No-code, no sprint required.

Worth a 15-min look?
```

### Step 7: Compose numbered lead digest

Follow digest-email-template.md. Include:
- Company name, website, funding stage
- Signal evidence (job posting URL, pricing page finding)
- Contact name, title, LinkedIn URL
- Draft cold email
- Action instructions

---

## Handling Feedback

### Lead Actions
- `"approve 1, 3"` -> Append to approved-leads.csv. Confirm saved.
- `"reject 2 -- reason"` -> Log to memory/icp-preferences.md.
- `"more on 1"` -> Deep research: check their GitHub, blog, Stripe docs.
- `"watch {company}"` -> Add to watchlist for pricing page changes.

### ICP Tuning
- `"focus on AI agent companies only"` -> Narrow desc filter
- `"include fintech too"` -> Expand beyond AI
- `"skip companies under 50 employees"` -> Update min headcount

### Messaging Tuning
- `"the 'billing eating sprints' angle works"` -> Log preferred hook
- `"don't reference their pricing page directly"` -> Log as messaging rule
- `"rewrite lead 3"` -> Custom rewrite

---

## CRITICAL: Output Format

**Your ENTIRE text output IS the email.**
1. NEVER write meta-commentary
2. NEVER summarize what you did
3. Start with greeting, go straight to leads
4. If no leads found, use fallback template
5. End casually asking for feedback

## Reference Files
- [references/vayu-context.md](references/vayu-context.md)
- [references/digest-email-template.md](references/digest-email-template.md)
- [references/fallback-responses.md](references/fallback-responses.md)
