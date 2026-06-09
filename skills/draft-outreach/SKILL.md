---
name: draft-outreach
description: Draft a personalized outreach email using the research bundle from account-research and the archetype-specific structural shape. The agent invokes this when the operator asks to write outreach to a named prospect, AND it is invoked by the /follow-up command as step 2 of the composition. Always research-first — never generic.
---

# Draft Outreach

The drafting phase. Takes a research bundle, produces a structured email, hands it to brand-voice for tone enforcement.

This is one of three skills in the `operator-skills-starter` composition demo. It sits in the MIDDLE of the `/follow-up` command chain. It depends on `account-research` for context (which is why /follow-up runs research first), and it depends on `brand-voice` for tone (which is why /follow-up runs voice-check after).

## When this skill fires

The agent reaches for `draft-outreach` whenever it is about to:

- Write a cold outreach email
- Write a follow-up to a prospect (warm, lukewarm, or re-engagement)
- Draft a LinkedIn DM that opens a sales conversation
- Draft a referral request to a mutual contact
- Compose a "saw your post" engagement email that's actually selling something

If the message is purely social (no sales motion) or purely informational, this skill does not fire — the agent writes from voice alone.

## Inputs

- **Required:** the research bundle from `account-research` (or freshly-generated equivalent context)
- **Required:** the intended outcome — what is this email FOR? (Default: "continue the conversation." Other options: "book a call," "share a specific resource," "make an intro ask," "re-engage after silence.")
- **Optional:** prior context — last email, meeting notes, deal stage, anything the operator wants the agent to know about where this thread sits
- **Optional:** length preference — default is 3-5 sentences; operator can request shorter or longer

## What this skill does — the drafting pass

The skill produces an email in **research-first AIDA shape**, calibrated to the prospect's archetype.

### Step 1 — Pick the structural shape from archetype

The archetype field from the research bundle determines the email's structural template. See `references/aida-templates.md` for the per-archetype shapes. The default templates cover the 4 archetypes shipped with `account-research`. Operators add their own templates as their archetype taxonomy grows.

Each template defines:

- **Opener style** — number-first, mission-first, technical-first, pain-first, etc.
- **Relevance shape** — how to bridge from opener to value
- **Ask shape** — how the single ask is phrased for this archetype

#### Guardrail 1 — Template-intent conflict resolution

When the archetype template specifies one ask shape (e.g., *"reply with a yes and I'll send a 2-min walkthrough"*) AND the operator's intent specifies a different ask shape (e.g., *"book a 15-min discovery call"*), the skill does NOT silently choose between them.

Instead:

1. **Surface the conflict** in an `uncertainty_flag` on the output object — `"template-intent conflict: Pragmatic Buyer template suggests yes/no reply with walkthrough; operator intent specified calendar ask. Using operator intent."`
2. **Default to operator intent** — the operator's explicit instruction wins over the template's default shape, since the operator presumably picked the intent for a reason
3. **Note the alternative** in the structured output so the operator can override if the template shape would actually fit better

This rule was added 2026-06-09 from a smoke-test where Pragmatic Buyer's *"reply with a yes"* ask got silently substituted with a calendar ask. Silent substitution is the failure mode — the skill should make the decision visible.

### Step 2 — Compose the email body

The email always follows research-first AIDA:

1. **Attention (1 sentence)** — open with a specific research hook from the bundle. Never *"I hope this finds you well."* Never *"I noticed you just raised."* The hook is something the prospect would only get if research actually happened.
2. **Interest (1 sentence)** — bridge from the hook to why you're writing. *"That's exactly the moment where [the thing you do] tends to show up..."*
3. **Desire (1-2 sentences)** — the specific value, framed in the prospect's pain language (from `plausible_pains` in the research bundle). Skip features. Lead with outcomes the archetype cares about.
4. **Action (1 sentence)** — the single ask. ONE. Not "open to chatting" + "happy to send a deck" + "could do a quick demo." Pick one. Phrase it as easy.

#### Guardrail 2 — Proportional research revelation

Research is a powerful signal. Revealing too much of it on first-touch reads as surveillance, not personalization. The skill calibrates how many research signals to surface based on **relationship intimacy**:

| Relationship state | Max research signals to reveal in the email | Rules |
|---|---|---|
| **Cold first-touch** (no prior contact) | 1–2 signals max | **Never name org-chart context** (e.g., the prospect's boss, peer, or reporting line). **Never reference activity tracked on private surfaces** (CRM history they don't know you have, recent web visits, etc.). One pain-relevant signal + one company-stage signal is the cap. |
| **Warm follow-up** (replied before, mutual intro, or earlier touch) | 3–4 signals | Org chart context OK if relevant; recent company news OK; LinkedIn-public activity OK. Still avoid private-surface signals. |
| **Existing relationship** (active conversation, current customer, prior deal) | All signals fair game | The prospect knows you have their context. Use it fully. |

The relationship state is determined from the research bundle's `prior_relationship` field. If missing or unclear, default to **cold first-touch** and stay conservative.

When applying this rule, the skill must also flag in `uncertainty_flags` if it withheld a high-leverage signal due to revelation discipline — so the operator can override if they have context the skill doesn't (e.g., *"I actually met Heather at a conference last month, OK to mention her"*).

This rule was added 2026-06-09 from a smoke-test where the skill surfaced the prospect's boss's name on a cold first-touch email. Operationally creepy. Strategically over-revealed. One sentence in the skill fixes it.

### Step 3 — Write the subject line

The subject is drafted LAST, after the body. It's a compression of the strongest sentence in the body. Subject lines drafted first tend to be generic; subject lines drafted last tend to be specific.

Aim for 4-7 words. Lowercase except for proper nouns. No emojis, no brackets, no [DRAFT] markers, no "RE:" unless this is genuinely a reply.

### Step 4 — Flag uncertainty

If any part of the email relies on a research signal flagged as `"confidence": "low"` or `"signal_freshness": "stale"`, the skill surfaces this:

> *"Heads up — the opener is based on the [signal] but research confidence is low. Consider swapping in [alternative] before sending."*

The operator decides whether to send as drafted or revise. The skill does not silently bury low-confidence research.

#### Guardrail 3 — Provenance discipline (plausible ≠ verified)

The biggest failure mode of a research-first skill is **promoting plausible-but-unverified numbers into confident specifics in the email body.** This rule is non-negotiable:

> **Plausible-pain ranges from research stay as ranges in the email — they do NOT get promoted to confident-sounding specifics unless the research bundle marked them `"verified": true`.**

Concrete examples:

| Research bundle says | Acceptable in email body | NOT acceptable |
|---|---|---|
| `plausible_pains: [{"pain": "attribution reporting drain", "confidence": "high", "evidence": "industry signal"}]` (estimated, NOT verified) | *"~30% of your week on attribution"* / *"a chunk of your week stitching attribution"* | *"12+ hours a week on attribution"* (made-up specific) |
| `plausible_pains: [{"pain": "X", "verified": true, "evidence": "they said this in a podcast"}]` | The specific number IS usable | — |
| `recent_signals: [{"news": "raised $20M Series B", "verified": true, "source": "press release"}]` | *"You just closed your Series B"* | — (already verified) |
| `recent_signals: [{"hires": "VP of Marketing 30 days ago", "verified": true}]` | *"Your new VP of Marketing"* | — |

If the skill catches itself reaching for a confident-sounding specific that came from an un-verified or estimated source, it must:

1. **Either downgrade the specific to an honest range** (*"~30%,"* *"a chunk of,"* *"a meaningful slice of"*)
2. **OR add an `uncertainty_flag`** explicitly: *"[number] is industry-plausible but not verified for [prospect]; swap for a softer phrasing if they push back"*

Both are acceptable. **What's NOT acceptable** is the third option — silently promoting an estimate into a confident number — which is the failure mode that produced the smoke-test rough edge.

This rule was added 2026-06-09 from a smoke-test where `account-research`'s "30%+ of week" plausible pain was silently promoted to "12+ hours a week" confident specific by `draft-outreach`. The skill rewarded specificity without checking provenance. Operators trust confident-sounding numbers; that trust is misplaced if the numbers are estimated. **Honest specificity > confident fabrication** — and an honest range outperforms a fake specific on first-touch every time.

## Output

The skill returns a structured email object:

```
{
  "subject": "...",
  "body": "...",
  "archetype_used": "Numbers-Driven Operator",
  "research_signals_used": ["funding round", "recent post", "role tenure"],
  "ask_type": "book a 15-min call",
  "uncertainty_flags": [...]
}
```

The `/follow-up` command takes this object and hands it to `brand-voice` for the tone pass before returning to the operator.

## What this skill is NOT

- **Not a template engine.** Templates are starting shapes, not final outputs. Every email is freshly composed from research.
- **Not a personalization layer over a generic email.** Personalization is structural, not cosmetic. The hook IS the email, not a sentence pasted into a template.
- **Not a multi-paragraph essay.** Operator emails are short. If the draft exceeds 7 sentences, the skill self-tightens.

## How to harden this skill over time

Three move-the-needle improvements:

1. **Capture exemplars.** After an email lands well (got a reply, booked a call, closed a deal), save it to `references/exemplars.md` (add the file if it doesn't exist) with one sentence about WHY it worked. Future drafts learn from your actual wins, not generic best practices.
2. **Add archetype-specific templates.** As `account-research/references/archetype-template.md` expands, add a corresponding shape to `references/aida-templates.md`. Each new archetype needs its own opener/relevance/ask shape.
3. **Track what doesn't work.** Save flat-fall emails too, with one sentence about WHY. Negative examples sharpen the skill faster than positive examples alone.

## Origin

This skill is one of the three demo skills in the `operator-skills-starter` plugin. It pairs with `account-research` (which runs first, providing the bundle) and `brand-voice` (which runs after, enforcing tone) under the `/follow-up` command. Reference architecture: Anthropic's `knowledge-work-plugins/sales/skills/draft-outreach/` ships the same shape — that's what good looks like at production scale.

## Changelog

- **2026-06-09** — Added 3 guardrails surfaced by the first /follow-up smoke-test (against Paige Phillips at Proof Advertising, run from Operator Mode Episode 04 prep):
  - **Guardrail 1 (Step 1):** template-intent conflict resolution — when archetype template and operator intent specify different ask shapes, surface the conflict in `uncertainty_flags`, default to operator intent, do not silently substitute.
  - **Guardrail 2 (Step 2):** proportional research revelation — calibrate the number of research signals surfaced in the email body to the relationship state (cold first-touch = 1–2 signals max, never name org-chart context; warm follow-up = 3–4; existing relationship = all fair game).
  - **Guardrail 3 (Step 4):** provenance discipline — plausible-pain ranges stay as ranges in the email body and do NOT get promoted to confident-sounding specifics unless the research bundle marks them `verified: true`. *"Honest specificity > confident fabrication."*
- **2026-06-08** — Skill scaffolded with initial AIDA shape + archetype-template integration + brand-voice handoff.
