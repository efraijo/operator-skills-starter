# operator-skills-starter

> Three small skills, two commands, one lesson: how operators package their expertise as small layered packets agents can plug into.

This is the companion repo for [Operator Mode](https://youtube.com/@operatormodeshow) Episode 04 — *Skills as expertise packets*. It's a Claude Code plugin that ships:

- **Three example skills** demonstrating the composition pattern
- **One orchestration command** (`/follow-up`) that stacks the three into a single workflow
- **One generator command** (`/create-skill`) that turns your repeated workflows or your tacit knowledge into new skills

Fork it. Replace the example skills with your own. Run `/create-skill` weekly. Grow your library.

---

## The lesson (read this first)

Most operators try to make their agent useful by writing one giant prompt that captures "everything about my business." It always decays. The context window fills up. The agent forgets what you told it three messages ago. You rewrite the prompt. The cycle continues.

**Skills are the architecture move that breaks the cycle.**

A skill is a small, structured packet of operator judgment — one slice of how your business thinks. Brand voice. Sales playbook. Customer-support tone. Pricing logic. Legal review checklist. Each one is a folder with a `SKILL.md` and optional `references/`. The agent invokes them automatically when context matches. You stop re-explaining; the agent stops re-guessing.

The big move isn't "build one skill." It's **build a library**. Small focused packets, not monoliths. Each one captures one specific judgment surface you'd otherwise hire or train for. When the agent needs to write a follow-up email, it reaches into the library and stacks three skills (research + draft + voice) into one workflow.

Anthropic shipped the reference library for this pattern in `anthropics/knowledge-work-plugins`. They organize skills by department: sales, customer-support, marketing, legal, finance, HR. The architecture is the same. The format is the same. This is the emerging standard for how operators encode expertise for agents.

### The 4-primitive plugin architecture

Anthropic's `knowledge-work-plugins` plugins bundle **four primitives**, not one. This starter ships skills + commands; MCP connectors and sub-agents come later as your library demands them. Knowing the full architecture matters even when you only ship part of it.

| Primitive | What it is | When the agent uses it | This starter ships |
|---|---|---|---|
| **Skills** | Small structured packets of operator judgment, auto-invoked from context | Agent decides — automatically reaches for them when context matches | ✅ 3 example skills |
| **Commands** | Explicit slash-commands you invoke, orchestrating multiple skills | Operator delegates — `/follow-up`, `/create-skill`, `/summary`, `/validate` | ✅ 2 commands (`/follow-up` + `/create-skill`) |
| **MCP connectors** | Wired-in access to external tools — CRM, email, design files, databases | Skill / command needs real-world data or actions | ❌ Add when your library demands it |
| **Sub-agents** | Specialized personas with their own system prompts and tool access | Command spawns one for a narrow task (e.g., a "quality critic" sub-agent that grades the output of another skill) | ❌ Add when your library demands it |

Think of it as a maturity ladder. Start with skills + commands (this starter). Add MCP connectors when an external system enters the picture (your CRM, your email, your Notion). Add sub-agents when one of your commands has gotten complex enough that part of it needs its own focused persona. You don't need all four to ship. You need to know all four exist so you don't under-design.

Operators don't write 150 skills in a single sit-down. They earn them. One workflow at a time. One interview at a time. The `/create-skill` command in this plugin is the engine — it captures expertise from one of two origin paths and turns it into a real skill the agent can use forever.

---

## Quick start

### 1. Install the plugin

```bash
claude plugins add efraijo/operator-skills-starter
```

Or clone and install locally:

```bash
git clone https://github.com/efraijo/operator-skills-starter.git
cd operator-skills-starter
claude plugins add .
```

### 2. Try the composition demo

In any Claude Code session:

```
/follow-up Sarah Chen at Acme
```

The agent runs three skills in sequence:

1. `account-research` — researches Sarah and Acme (recent news, role, plausible pains, archetype)
2. `draft-outreach` — drafts a personalized follow-up email using research + archetype shape
3. `brand-voice` — voice-checks the draft against the example brand attributes

You get back one polished email ready to send. The three skills are scaffolding; the email is the artifact.

### 3. Build your first skill from a repeated workflow

After you do something the second or third time with the agent — drafting a Loom for the team, writing a weekly client update, prepping a board memo, anything you recognize as repeating — run:

```
/create-skill workflow
```

The agent rereads what you just did, identifies the repeatable pattern, and drafts a SKILL.md for review. You commit the file. The skill is now part of your library forever.

### 4. Build your first skill from an interview

For a domain the agent hasn't seen you do yet — your pricing logic, your sales discipline, your customer escalation rules — run:

```
/create-skill interview pricing
```

The agent asks 8-12 structured questions, captures your answers, and drafts the skill from what you said. Tacit knowledge → explicit skill in 10 minutes.

---

## Make the demo your own

The three example skills ship with generic placeholders so the demo runs out of the box. To make them production-grade for YOUR business:

### `brand-voice`

Open `skills/brand-voice/references/voice-attributes.md`. Replace the four example voice attributes with your real ones. Then update `skills/brand-voice/references/tone-spectrum.md` with the surfaces your business actually writes on.

Fastest path: run `/create-skill interview brand voice` and let the agent rebuild it from your answers.

### `account-research`

Open `skills/account-research/references/archetype-template.md`. Replace the four default buyer archetypes with the archetypes that exist in YOUR pipeline. Most operators discover their real archetypes after 20-30 deals worked end-to-end — until then, the default taxonomy produces useful classifications.

### `draft-outreach`

Open `skills/draft-outreach/references/aida-templates.md`. Add one template per archetype you defined in `account-research`. The shape of an email differs by archetype — that's the point.

---

## The two origin paths for every skill

Every skill in your library — yours, mine, Anthropic's — comes from one of two paths:

### Path A — workflow crystallization

You and the agent did something. Then did it again. Then a third time. By the third pass, the agent recognizes the pattern. So do you. You ask the agent to package it:

```
/create-skill workflow
```

The agent rereads the session, identifies the trigger, the steps, the deterministic parts, the judgment calls, and the output shape. It writes a SKILL.md you can review and commit.

This is how `publish-blog` in the Celavii codebase was born. Real blog publishing, done manually a dozen times, crystallized into a deterministic pipeline. The skill IS the trail of what was already done. You're not teaching the agent something new — you're asking it to write down what you both already know.

### Path B — interview extraction

You have tacit knowledge the agent hasn't seen yet. Pricing logic. Customer voice. Legal review rules. The agent can't crystallize a workflow it hasn't witnessed, so instead it interviews you:

```
/create-skill interview [domain]
```

The agent asks structured questions — the artifact, the inputs, the non-negotiables, the defaults, the pitfalls, the references, the handoff. You answer. The agent reflects back what it heard, you confirm or correct, and the skill gets drafted.

This is how every skill in your library that wasn't born from a workflow comes into existence. The interview is the conversion mechanic from "thing you know" to "thing the agent knows."

---

## How skills compose

Skills are small. Skills stack. Commands orchestrate.

A typical operator workflow involves 2-4 skills layered together:

| Workflow | Skill stack |
|---|---|
| Send a follow-up email | account-research → draft-outreach → brand-voice |
| Reply to a support ticket | customer-context → draft-reply → brand-voice |
| Write a LinkedIn post | content-research → social-brief → brand-voice |
| Draft a proposal | account-research → proposal-structure → pricing-logic → brand-voice |
| Triage a customer escalation | escalation-rules → customer-context → draft-reply → brand-voice |

Notice `brand-voice` shows up almost everywhere. That's expected — brand voice is the *foundation layer* for everything user-facing. The other skills stack ON TOP of it.

Your job as the operator-architect is to:

1. Identify the workflows you do repeatedly
2. For each, identify the 2-4 skills it stacks
3. Build the skills as you need them (via `/create-skill`)
4. Write a command that orchestrates them (use `commands/follow-up.md` in this repo as a template)

That's it. That's the whole game.

---

## Why this matters

In 2026, the operators who win are the ones who turn their domain expertise into agent-usable artifacts. Skills are the format. Plugins are the package. Commands are the interface.

If you're reading this, you almost certainly have decades of expertise you've never written down. It's all stuck in your head and in scattered docs. Your agents currently re-guess most of it every conversation.

The operator-skills-starter is the on-ramp. Fork it, customize it, run `/create-skill` once a week for three months, and you'll have a library that compounds. Twelve weeks in, you'll have ~12 skills. A year in, ~50. The agent that was generic in week one will, by month six, be writing in your voice, classifying prospects against YOUR archetypes, applying YOUR pricing logic, defending YOUR brand positioning.

That's the operator-builder bridge. This is the format that walks across it.

---

## Repo structure

```
operator-skills-starter/
├── .claude-plugin/
│   └── plugin.json                Plugin metadata (Anthropic-standard format)
├── README.md                      You are here
├── LICENSE                        MIT
├── skills/
│   ├── brand-voice/
│   │   ├── SKILL.md               Agent-facing skill definition
│   │   └── references/            Static knowledge the skill points the agent at
│   │       ├── voice-attributes.md
│   │       └── tone-spectrum.md
│   ├── account-research/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── archetype-template.md
│   └── draft-outreach/
│       ├── SKILL.md
│       └── references/
│           └── aida-templates.md
└── commands/
    ├── follow-up.md               The composition demo command
    └── create-skill.md            The library-grower command
```

---

## Reference

- **Anthropic's `knowledge-work-plugins`** — github.com/anthropics/knowledge-work-plugins. Production-grade skills organized by department. Inspect `sales/skills/account-research/` and `sales/skills/draft-outreach/` for what mature versions of these skills look like at scale.
- **Operator Mode Episode 04** — *Skills as expertise packets*. The episode that walks the composition demo on screen and teaches the two origin paths.
- **operator-seo-skill** — github.com/efraijo/operator-seo-skill. The Operator Mode Episode 03 receipt. Single-skill example for SEO content — older shape than this plugin (no plugin.json, no commands), useful for comparing single-skill vs. plugin-shaped patterns.

---

## License

MIT. Fork it. Ship it. Build on it.

Built by [Elioth Fraijo](https://x.com/efraijo) for [Operator Mode](https://youtube.com/@operatormodeshow).
