---
name: account-research
description: Research a prospect (company + person) before any outreach. Gathers recent company news, person background, plausible pain points, archetype classification, and prior relationship context. The agent invokes this automatically whenever the operator names a prospect, AND it is invoked by the /follow-up command as step 1 of the composition. Works standalone with web search; supercharged with CRM and enrichment connectors.
---

# Account Research

Never send generic outreach. Research first, draft second. This skill is the research phase.

This is one of three skills in the `operator-skills-starter` composition demo. It runs FIRST in the `/follow-up` command — the draft-outreach skill needs research signal to write a personalized opener, and the brand-voice skill needs context to enforce tone correctly.

## When this skill fires

The agent reaches for `account-research` whenever it is about to:

- Draft outreach to a named prospect (the `/follow-up` command always calls it)
- Prep for a sales call or discovery meeting
- Answer the operator's question *"what should I know about [person / company] before I reach out?"*
- Update a CRM record with fresh context
- Compose a referral or warm intro

If the operator names someone without context — *"draft a follow-up to Sarah Chen at Acme"* — the agent should silently invoke this skill before drafting. Don't ask permission for research that's about to happen anyway.

## Inputs

- **Required:** prospect name + company. *("Sarah Chen at Acme.")*
- **Optional:** role, last touch context, deal stage, mutual connections, prior emails
- **Optional connectors:** CRM (relationship history), enrichment (verified contact + firmographic data), email (prior thread)

## What this skill does — the research pass

The skill runs four research lanes in parallel and returns a structured bundle.

### Lane 1 — Company intel

Recent (last 90 days) signals from public sources:

- **Funding** — round, amount, lead investor, valuation if disclosed
- **Hires + departures** — execs and key roles, especially in the buyer's function
- **Product launches** — new features, new SKUs, new markets
- **Strategic moves** — partnerships, M&A, geographic expansion, layoffs
- **Public commentary** — CEO / exec posts on LinkedIn/X, press, podcast appearances

If web search returns nothing in the last 90 days, expand to 180 days and flag the signal as stale. If still nothing, flag the company as a low-signal account — outreach can still happen but the opener has to come from a different angle (industry trend, mutual connection, problem-first).

### Lane 2 — Person intel

The specific human being you're writing to:

- **Role + tenure** — title, time in role, time at company
- **Background** — prior roles, education, geography, public bio
- **Recent activity** — posts, articles, podcasts, conference talks (last 90 days)
- **Mutual context** — shared connections, shared interests, shared past employers

If the person is below VP and has limited public presence, flag this and shift to company-level personalization.

### Lane 3 — Pain mapping

Plausible pain points based on role + company stage + industry:

- **Role pain** — what does this title typically own and struggle with at this company size?
- **Stage pain** — early-stage CEOs don't have the same problems as Series C CEOs
- **Industry pain** — what's broken in this industry RIGHT NOW that this person likely feels?

This lane is judgment, not facts. The skill returns 2-3 plausible pains, each with a confidence note. The draft-outreach skill picks one based on what the email is selling.

### Lane 4 — Archetype classification

Classify the person against `references/archetype-template.md`. The default template ships 4 generic buyer archetypes. Operators replace the template with their own taxonomy as they learn what archetypes actually exist in their pipeline.

The archetype matters because draft-outreach uses it to pick the email's structural shape — a Numbers-Driven CFO archetype wants different opener language than a Mission-Driven Founder archetype.

## Output

The skill returns a research bundle:

```
{
  "prospect": "Sarah Chen at Acme",
  "company": {
    "name": "Acme",
    "stage": "Series B",
    "recent_signals": [...],
    "signal_freshness": "fresh" | "stale" | "low"
  },
  "person": {
    "name": "Sarah Chen",
    "role": "...",
    "tenure_at_company": "...",
    "background": "...",
    "recent_activity": [...]
  },
  "plausible_pains": [
    {"pain": "...", "confidence": "high" | "medium" | "low", "evidence": "..."}
  ],
  "archetype": "Numbers-Driven Operator",
  "prior_relationship": "...",
  "recommended_opener_angle": "..."
}
```

The `recommended_opener_angle` is the highest-leverage field. It's the one-sentence answer to *"if you only had one sentence to start this email, what would it be?"* Draft-outreach uses it as the seed.

## What this skill is NOT

- **Not a dossier.** Operators don't need 20 fields. They need the 5 signals that change what the email says.
- **Not a fabrication engine.** If research turns up nothing, the skill says so. It does not invent plausible-sounding signals.
- **Not a CRM lookup.** CRM context is layered IN where available, not substituted for fresh research.

## How to harden this skill over time

After each outreach cycle, the operator can refine:

- `references/archetype-template.md` — add archetypes as they emerge in your real pipeline (the default 4 are starting points, not gospel)
- `references/pain-library.md` *(add this file)* — capture real pain points you've heard prospects voice, indexed by role + company stage. The next research pass uses your captured pains as ground truth, not generic guesses.
- `references/signal-priorities.md` *(add this file)* — operators in different industries care about different signals. Capture which signals actually moved deals forward for you.

This is how account-research stops feeling generic. The default skill is a starting point; the captured library is what makes the research feel like *yours*.

## Origin

This skill is one of the three demo skills in the `operator-skills-starter` plugin. It pairs with `brand-voice` and `draft-outreach` under the `/follow-up` command. Reference architecture: Anthropic's `knowledge-work-plugins/sales/skills/account-research/` ships the same shape — that's what good looks like at production scale.
