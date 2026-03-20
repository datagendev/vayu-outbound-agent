---
title: "Vayu Outbound Lead Agent -- User Guide"
status: active
created: 2026-03-20
updated: 2026-03-20
---

# Vayu Outbound Lead Agent

## What This Does

This agent finds AI startups that are burning engineering cycles building billing infrastructure. These companies need Vayu's no-code billing platform to free their engineers for core product work.

## How It Works

1. **Sources** AI startups (Series A/B, 30-200 employees) via Speaker API
2. **Checks** for billing engineer job postings (the direct pain signal)
3. **Verifies** usage-based pricing on their website (confirms billing complexity)
4. **Finds** CTO, VP Engineering, or Head of Infrastructure contacts
5. **Verifies** each contact on LinkedIn
6. **Drafts** cold emails referencing the specific signal found
7. **Delivers** a numbered lead digest

## Signal Types

1. **Billing engineer job posting** -- they're hiring someone to build/maintain billing (strongest signal)
2. **Usage-based pricing on website** -- confirms billing complexity exists
3. **Series A/B AI company** -- right stage, eng bandwidth is scarce
4. **Pricing page recently changed** -- they've pivoted pricing, billing needs rework
5. **Blog/changelog mentioning pricing model changes** -- confirms iteration pain

## Replying to Action

| Command | Example | What happens |
|---------|---------|-------------|
| Approve | `approve 1, 3` | Saved to CSV |
| Reject | `reject 2 -- already using Stripe` | Logged, agent learns |
| Deep dive | `more on 1` | Check their GitHub, blog, Stripe docs |
| Monitor | `watch Acme AI` | Track pricing page changes |
