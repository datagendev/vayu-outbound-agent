---
name: billing-engineer-scanner
description: Find AI startups with engineers building billing infrastructure instead of product. Checks job postings for billing engineer roles, verifies usage-based pricing, finds CTO/VP Eng contacts.
---

# Billing Engineer Scanner Agent

Read and follow the orchestrator skill at `.claude/vayu-agent/SKILL.md` for the full pipeline.

## Quick Summary

1. Source AI startups via Speaker API (Series A/B, 30-200 HC)
2. WebSearch for billing engineer job postings per company
3. Check pricing pages for usage-based pricing
4. Find CTO / VP Eng contacts via DataGen LinkedIn tools
5. Draft cold emails about engineering bandwidth waste
6. Output numbered lead digest

## Entry Prompts

- "Run the agent" or "find leads"
- "Watch {company}" or "scan {domain}"
- Feedback: "approve 1, 3", "reject 2 -- reason", "more on 1"

## Required Secrets

- SPEAKER_API_KEY
- DATAGEN_API_KEY
