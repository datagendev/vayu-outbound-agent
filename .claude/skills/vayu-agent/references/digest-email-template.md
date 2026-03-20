# Digest Email Template

Your output IS the email.

## Template

```
{Greeting},

{N} AI companies showing billing infrastructure pain signals this week.

---

**LEAD 1: {company_name}**

**Signals:** {signal_list}
**Evidence:** {job posting URL, pricing page finding, etc.}
**Company:** {website} | {headcount} employees | {funding_stage}
**Contact:** {contact_name}, {contact_title}
**LinkedIn:** {contact_linkedin_url}

**Draft email:**
> Subject: {subject}
>
> {line_1}
>
> {line_2}
>
> {line_3}

---

[repeat for each lead]

---

REPLY TO ACTION:
- Approve: "approve 1, 3" or "approve all"
- Reject: "reject 2 -- reason"
- Deep dive: "more on 1"
- Monitor: "watch {company_name}"

---

Sourced {N} AI startups. {with_signals} had billing signals -> {qualified} qualified leads.

Let me know which ones hit -- and why or why not.
```

## Rules

1. Number every lead.
2. Always include signal evidence (link to job posting or pricing page).
3. Full LinkedIn URLs.
4. Draft email must reference the specific signal found.
5. Zero leads? Say "no billing engineer signals this round."
