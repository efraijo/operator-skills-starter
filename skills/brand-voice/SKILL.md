---
name: brand-voice
description: Apply and enforce brand voice, vocabulary, and messaging pillars across content. The agent invokes this automatically when writing or reviewing any copy that represents the brand — emails, social posts, landing pages, support replies, sales decks, documentation. Replace the example brand data in references/ with your own to make this skill yours.
---

# Brand Voice

The skill that makes everything the agent writes sound like you instead of ChatGPT.

This is one of three skills in the `operator-skills-starter` composition demo. It sits at the end of the chain in `/follow-up`: the draft is voice-checked before it returns to the operator. It also fires automatically anytime the agent generates user-facing copy.

## When this skill fires

The agent reaches for `brand-voice` whenever it is about to:

- Write an email, message, or DM on the operator's behalf
- Draft social media copy (post, caption, hook)
- Write landing-page or marketing copy
- Reply to a customer or prospect
- Generate documentation, FAQ, or help-center content
- Author any text that will be read by someone outside the operator's team

If the artifact is *internal* (a note to self, a code comment, an analysis), this skill does not fire.

## How to use this skill in your business

The skill is shipped with a generic example brand (`[YOUR BRAND]` placeholders) for the operator-skills-starter demo. To make it yours:

1. Replace `[YOUR BRAND]` and `[your brand]` throughout this file with your actual brand name
2. Replace the content in `references/voice-attributes.md` with your real voice attributes
3. Replace the content in `references/tone-spectrum.md` with how your voice adapts across surfaces
4. Optionally add `references/vocabulary.md` with your canonical terms (the words you use, the words you avoid)

The skill's STRUCTURE is the reusable IP. The example content is just so the demo runs.

## Inputs the agent reads

When applying voice, the agent consults:

- `references/voice-attributes.md` — the brand's defining traits (3-5 attributes, each with what-it-means and what-it-doesn't-mean)
- `references/tone-spectrum.md` — how voice adapts across surfaces (sales email vs. social post vs. support reply)
- `references/vocabulary.md` *(optional)* — canonical terms, brand-specific phrasing, words to avoid

If only one of these files exists, the agent uses what it has and flags the gap.

## What this skill does to a draft

When the agent voice-checks a draft (either its own or one passed in), it does five passes:

1. **Voice attributes** — does the draft sound like the brand's defining traits? If the brand is "direct and operator-flavored" and the draft opens with *"I hope this email finds you well,"* the skill rewrites that line.
2. **Tone calibration** — is the tone right for the surface? Sales-cold needs more warmth than support-reply-to-angry-customer.
3. **Vocabulary** — replace generic verbs with branded ones. Strip hedge words (*"perhaps,"* *"might,"* *"could possibly"*) unless the brand voice specifically uses them.
4. **Rhythm** — sentence length variety. ChatGPT defaults to even-length sentences; brands rarely do.
5. **Final smell test** — would the brand's founder or marketing lead recognize this as their own? If no, mark and explain.

## Output

The skill returns either:

- **The draft, voice-corrected** — the original text rewritten in brand voice. This is the default mode (when called from another skill or command).
- **The draft, plus a voice diff** — same as above, but with a brief inline note of what changed and why. This mode is used when the operator invokes the skill explicitly to learn / iterate on the voice.

## What this skill is NOT

- **Not a style guide.** A style guide is a document. This is a runtime check. The references/ files are the agent-readable distillation of the style guide.
- **Not a grammar checker.** Grammar is downstream of voice. If the voice is right and the grammar is off, fix the grammar separately.
- **Not a fact-checker.** Voice ≠ accuracy. Don't conflate.

## How to harden this skill over time

The first version of brand-voice is rough. Every operator's voice gets sharper through repetition. To improve:

- After the agent writes something on-brand, save a clean example to `references/exemplars.md` (add the file if it doesn't exist).
- After the agent writes something OFF-brand and you fixed it, save a before/after to `references/exemplars.md` with one sentence about why.
- Every 5-10 saved exemplars, ask the agent to read them and propose updates to `voice-attributes.md`. Voice attributes drift as the brand matures.

This is how the skill gets sharper. Not by writing better SKILL.md instructions — by feeding it more examples of what good and bad look like for you specifically.

## Origin

This skill is one of the three demo skills in the `operator-skills-starter` plugin. It pairs with `account-research` and `draft-outreach` under the `/follow-up` command to produce a personalized, on-brand sales follow-up email. The orchestration pattern is in `commands/follow-up.md`.

This skill was authored by hand for the demo. Most production brand-voice skills in operator libraries are created via `/create-skill interview` — the agent interviews the operator about their voice (8-12 questions) and drafts the skill structure from those answers. See `commands/create-skill.md` for the interview pattern.
