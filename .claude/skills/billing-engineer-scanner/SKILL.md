---
name: billing-engineer-scanner
description: "Check if an AI/SaaS company is hiring billing engineers or has usage-based pricing. Returns whether billing infrastructure pain signals exist. Called by vayu-agent orchestrator per company, runs in parallel."
---

# Billing Engineer Scanner

## Input

```json
{
  "company_name": "string",
  "domain": "string"
}
```

## Output

```json
{
  "company_name": "string",
  "domain": "string",
  "has_billing_signal": true/false,
  "signals_found": ["list of specific signals"],
  "job_posting_url": "string or null",
  "pricing_model": "usage-based|hybrid|flat|unknown",
  "confidence": "high|medium|low",
  "summary": "one sentence"
}
```

## How to Execute

### Step 1: Search for billing engineer job postings

Use WebSearch:
```
"{company_name}" hiring "billing engineer" OR "monetization engineer" OR "billing infrastructure" OR "revenue engineer" site:linkedin.com OR site:greenhouse.io OR site:lever.co
```

If no direct match, try broader:
```
"{company_name}" hiring "billing" OR "metering" OR "invoicing" OR "usage tracking"
```

### Step 2: Check pricing page

Use WebSearch with allowed_domains:
```
Query: "pricing" OR "plans"
Allowed domains: ["{domain}"]
```

Look for: "usage-based", "per API call", "per token", "metered", "consumption", "pay as you go", "volume-based".

### Step 3: Check for existing billing tools

Search job descriptions or integrations page for mentions of:
- Stripe Billing / Stripe Metered
- Chargebee
- Zuora
- Recurly
- Orb
- Metronome

If found, note as potential disqualifier (they may already have a solution).

### Step 4: Score

- **High confidence signal**: Billing engineer job posting + usage-based pricing
- **Medium confidence**: Usage-based pricing but no billing job posting (may have built it already)
- **Low confidence**: No billing posting, flat pricing, or existing billing tool detected
