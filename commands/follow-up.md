---
description: Draft a research-first, on-brand follow-up email to a named prospect. Stacks three skills (account-research → draft-outreach → brand-voice) into one orchestrated workflow.
argument-hint: "[person name] at [company]"
---

# /follow-up

Draft a personalized sales follow-up email by orchestrating three skills in sequence. Research first, then draft, then enforce voice.

This is the demo command in `operator-skills-starter` — the moment that shows what skill composition looks like in practice. Operators reading this file: this is also the template for your own multi-skill commands. Replace the skills, replace the artifact, keep the orchestration shape.

## What this command does

Takes a prospect name and produces one polished follow-up email ready to send.

Three skills stack:

1. **`account-research`** gathers the context (recent company news, person background, role-based signals, plausible pain points).
2. **`draft-outreach`** structures the email (research-first AIDA shape, archetype-aware personalization, single clear ask).
3. **`brand-voice`** enforces tone (vocabulary, messaging pillars, what we sound like and what we don't).

The agent does not call the skills in parallel. Each one builds on the prior. Research feeds the draft. The draft is then voice-checked. The output is the final email — not a draft to refine, not three artifacts to merge.

## Inputs

- **Required:** prospect name + company. *("Sarah Chen at Acme", "John Smith at Initech")*
- **Optional:** prior context (last email, meeting notes, deal stage, anything the operator wants the agent to know going in)
- **Optional connectors:** CRM (history), enrichment (verified contact), email (draft directly in inbox)

If no prior context is supplied, the command asks for it once before proceeding — operators don't need full notes, but a sentence or two of "where we left off" sharpens the draft significantly.

## Orchestration steps

1. **Acknowledge.** State what's about to happen ("Researching Sarah Chen at Acme. Drafting in your voice. Will return one email.") so the operator can interrupt before research burns time.

2. **Skill 1 — `account-research`.** Invoke the `account-research` skill. Pass the prospect name + company. Capture:
   - Recent company news (funding, hires, releases, departures, product launches)
   - Person's role, tenure, background, public commentary
   - Plausible pain points based on role + company stage
   - Archetype classification (per the skill's reference taxonomy)
   - Any prior relationship context (if connector available)

   If the research yields nothing usable, surface that as a flag — don't pretend research happened.

3. **Skill 2 — `draft-outreach`.** Invoke the `draft-outreach` skill. Pass the research bundle + the operator's prior-context note + the intended ask (default: "continue the conversation"). The skill returns the email body in research-first AIDA shape:
   - Open with a specific research hook (not a compliment, not generic)
   - One line of relevance (why this person, why now)
   - One line of value (what's in it for them)
   - One line ask (the single specific next step)

4. **Skill 3 — `brand-voice`.** Invoke the `brand-voice` skill on the drafted email. The skill checks the draft against the operator's voice attributes, vocabulary, and messaging pillars. It returns the email rewritten to match brand voice. Common moves: kill hedge words, replace generic verbs with branded ones, enforce sentence rhythm, remove anything that sounds like ChatGPT.

5. **Return.** Output one final email with:
   - Subject line
   - Body (3-5 sentences ideal, never more than 7)
   - One ask
   - A signature stub (operator fills in the rest if not using a connector)

   Then ask if the operator wants to send it (if email connector is configured) or just copy.

## What this command is NOT

- **Not a research report.** The viewer doesn't want a dossier. They want an email.
- **Not three separate outputs.** One artifact. The skills are scaffolding, not deliverables.
- **Not a clever cold email generator.** This is research-first. If account-research yields nothing real, the command flags it instead of fabricating a hook.

## Why this is the demo

This command is the kung-fu moment in Episode 04 of Operator Mode (*Skills as expertise packets*). The point of demoing it on camera: show that composition is the architecture. Three small skills, one command, one polished output. Operators don't write monolithic prompts — they layer.

## Adapt this for your own composition

The orchestration pattern is the IP, not the specific skills. To build your own command:

1. Pick one workflow you do enough to recognize (sales follow-up, support reply, weekly client update, proposal first draft).
2. Identify the 2-4 sub-skills that workflow stacks (context, structure, voice, fact-check).
3. Write the command as an orchestration script over those skills.
4. Ship it.

The `/create-skill` command in this same plugin can interview you about a workflow and draft the orchestration for you.
