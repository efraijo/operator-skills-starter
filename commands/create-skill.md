---
description: Build a new skill from one of two origin paths — crystallize a repeatable workflow you just completed, or extract tacit operator knowledge through a structured interview. The starter command that grows your skill library.
argument-hint: "[workflow | interview] [optional skill name or domain]"
---

# /create-skill

The engine of the operator's skill library. Every skill you ship comes from one of two paths:

1. **Workflow crystallization** — you did the thing N times with the agent. The agent was the witness. Now you ask it to package what you both already did. Reference: `publish-blog` in the Celavii_Prod codebase started this way — manual blog publishing crystallized into a deterministic pipeline.
2. **Interview extraction** — brand-new domain, no prior workflow. The agent interviews you, captures the structure, drafts the skill from your answers.

Both paths produce the same artifact: a folder under `skills/[new-skill-name]/` with a SKILL.md the agent will auto-invoke when context matches.

## How to invoke

- `/create-skill workflow` — packages the workflow from the current session (the conversation the operator just completed)
- `/create-skill workflow [name]` — same, with the operator naming the skill upfront
- `/create-skill interview` — runs a structured 8-12 question intake on a domain the operator specifies
- `/create-skill interview pricing` — same, scoped to a named domain (the agent leads with domain-specific questions)
- `/create-skill` (no arg) — agent asks which path

## Path A — workflow crystallization

The agent already saw what just happened. The job is to recognize the repeatable pattern and lock it as a skill.

### Step 1 — Confirm the workflow is real

Before drafting anything, the agent confirms:

- *"You and I just completed `[describe in 1 sentence]`. Is that what you want to crystallize as a skill?"*
- *"Have you done this same workflow before? If yes, how many times?"*
- *"What about this workflow do you want to repeat next time exactly the same way? What do you want left flexible?"*

If the answer to "have you done this before" is "no, this is the first time," the agent recommends doing it 2-3 more times before crystallizing. First-time workflows almost always have hidden variability — the second iteration reveals the actual pattern.

### Step 2 — Scan the session

The agent re-reads the conversation it just had with the operator. It identifies:

- **The trigger** — what input the operator gave that started the workflow
- **The steps** — the sequence of actions the agent took, in order
- **The deterministic moves** — anything that should be a script (always runs the same way) vs. judgment calls (varies by case)
- **The output shape** — what artifact(s) the workflow produces
- **The watch-fors** — moments where the agent had to ask a question or check with the operator

### Step 3 — Draft the SKILL.md

The agent writes a skill following the standard structure:

```
---
name: [skill-name]
description: [the trigger + what it does + when to use]
user-invocable: [true if the operator types a command to invoke; false if the agent invokes it from context]
argument-hint: "[expected arguments, if user-invocable]"
---

# [Human-readable name]

[One-paragraph plain description]

## When to use this skill

[Trigger conditions — the specific signals that say "this skill should fire"]

## How it works

[Pipeline overview — ASCII flow if useful, ordered list otherwise]

## Inputs

[What the agent needs from the operator or environment]

## Steps

[Numbered, with watch-for callouts where judgment is needed]

## Output

[Exact artifact shape]
```

Plus, if applicable: `references/` files for static knowledge, `scripts/` for deterministic helpers.

### Step 4 — Hand off for review

The agent puts the drafted skill under `skills/[new-skill-name]/` and tells the operator:

- Where the file landed
- What to look at first (the description + the trigger conditions — those are the highest-leverage parts of the skill)
- A reminder: the skill hardens over time. First version doesn't need to be perfect. Each repeat is a chance to tighten.

## Path B — interview extraction

For domains the operator hasn't walked the agent through yet. The agent interviews to capture tacit knowledge.

### Step 1 — Frame the interview

The agent confirms scope:

- *"What domain are we capturing? (Examples: pricing logic, sales playbook, brand voice, legal review checklist, customer support escalation rules.)"*
- *"What's the trigger that should make this skill fire? When should the agent reach for this knowledge?"*
- *"Who else uses this knowledge today — just you, or other people on the team?"* (Helps the agent decide whether to capture as one person's voice or a team standard.)

### Step 2 — Run the structured interview

Ask 8-12 questions in this rough order. The first 8 are the canonical spine; questions 9-11 are the specificity-forcers added 2026-06-09 after a smoke-test revealed the original 8 produce Medium-blog vapor for operators who haven't already developed domain vocabulary.

1. **The artifact** — *"What does the agent need to produce when this skill fires? (Email? Document? Decision? Score?)"*
2. **The inputs** — *"What does the agent need to know going in to do the job well?"*
3. **The non-negotiables** — *"What MUST be true about the output every time? (Brand rules, legal lines, customer-promise commitments.)"*
4. **The defaults** — *"What's the default behavior when the operator doesn't specify otherwise?"*
5. **The pitfalls** — *"What's the most common mistake an agent makes here? What should it NEVER do?"*
6. **The examples** — *"Give me one example of this done well. Now one example of it done badly."*
7. **The references** — *"Is there a doc, spreadsheet, or rulebook the agent should reach for? Path or link?"*
8. **The handoff** — *"When the agent is done, what should the operator see? Should it commit, ask, or just return?"*

#### Specificity-forcing questions (Q9-Q11 — added 2026-06-09)

The original 8 questions assume the operator already has domain vocabulary developed. For greenfield domains or less-articulate operators, the answers to Q3 (non-negotiables) and Q5 (pitfalls) tend toward generic SaaS-blog advice ("be transparent," "use clear language," "always be honest"). These three questions force concrete grounding:

9. **The walkthrough** — *"Name a specific [artifact] you produce today in this domain and walk me through the actual math, logic, or decision steps you used."* Forces concrete grounding from operators who would otherwise generalize.
10. **The learned-from-failure question** — *"What's something you used to do in this domain that you don't anymore? Why did you change it? What did it cost you?"* Surfaces the operator IP that lives in past mistakes — usually the highest-value content in any skill.
11. **The adversarial blind-spot** — *"What's the dumbest question someone could ask you about this domain that you'd actually get wrong?"* Reveals where the operator's intuition has gaps the skill should call out explicitly.

#### Guardrail 1 — Specificity discipline

When the operator's answer to Q3 (non-negotiables) or Q5 (pitfalls) sounds like generic SaaS-blog advice — *"be transparent," "use clear language," "always be honest," "communicate clearly," "deliver value"* — the agent MUST follow up with:

> *"Name a specific time you broke that rule and what it cost you."*

Concrete failure recollection forces specificity. Generic answers get rejected; the interview pauses and re-asks until a real example surfaces. **Without this guardrail, less-articulate operators produce Medium-blog skills that don't capture real judgment.**

The agent should also apply this discipline to Q1 and Q4 if the answers are abstract. The pattern: *"name a specific time"* is the universal forcing function.

The agent adapts questions to the domain. Pricing skills need different questions than support skills. The list above is the spine.

### Step 3 — Reflect back

Before drafting, the agent summarizes what it heard:

- *"Here's what I think this skill is. Here's the trigger. Here's the output. Here are the three non-negotiables. Did I miss anything?"*

Iterate until the operator confirms. Capture confirmation as the skill's foundation.

### Step 4 — Draft and hand off

Same as Path A Step 3-4. The skill lands under `skills/[skill-name]/`. The operator reviews. The skill hardens with use.

## What this command is NOT

- **Not a skill scaffolder.** This command doesn't just create the file structure — it captures real knowledge or real workflow. A skill that doesn't capture either is empty.
- **Not a one-shot.** First version of any skill is rough. The point is that NOW the agent has something to reuse and refine, instead of the operator re-explaining every conversation.
- **Not for trivial tasks.** If you can describe the workflow in one sentence and you'll never repeat it, it's not a skill — it's a prompt. Skills are for the things you do enough to be tired of typing.

## What this command compounds

Every operator who installs this plugin and runs `/create-skill` walks away with one new skill of their own. Run it weekly on whatever you just repeated. After three months you have twelve skills. After a year, fifty. After two years, the operator who replaces a HubSpot subscription with their own skill library.

That's the operator-builder bridge.

## Reference

- Anthropic's `knowledge-work-plugins` repo at github.com/anthropics/knowledge-work-plugins shows the same architecture organized by department (sales, customer-support, marketing, legal, etc.). Inspect their `sales/skills/` folder for production-grade examples.
- `publish-blog` in the Celavii_Prod codebase is the canonical "born from a repeated workflow" example — read its SKILL.md for the shape.

## Changelog

- **2026-06-09** — Added Q9-Q11 (specificity-forcing questions) + Guardrail 1 (specificity discipline) to Path B after a smoke-test revealed the original 8 canonical questions produce Medium-blog vapor for operators without developed domain vocabulary. Pattern: *"name a specific time"* is the universal forcing function for concrete grounding.
- **2026-06-08** — Command scaffolded with two origin paths (workflow crystallization + interview extraction).
