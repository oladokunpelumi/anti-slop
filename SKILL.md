---
name: anti-slop
description: Detect, score, and rewrite AI "slop" — vocabulary tells, structural tics, formatting abuse (excessive bold/headers/emoji/bullets), fake-casual overcorrection, passive voice and wordiness, fiction failures, instruction bloat, and code smells that mark text as AI-generated. Use whenever the user asks to evaluate, score, rate, review, judge, clean up, rewrite, de-AI, polish, tighten, or de-slop any output, or asks "does this sound like AI / too generic / too robotic / overformatted / too wordy." Covers prose, creative writing, instructions, code, and mixed output. Also use as a self-check pass on your own draft whenever the user has asked for high-quality or human-sounding writing. Applies Orwell plain-English rules (active voice, short words, cut needless words) to prose — never to code or terms of art. Also covers grading slide decks and other artifacts against an external client rubric: locating slop by slide position, naming the mechanism behind it, and mapping findings to a 1-7 or similar scale. Triggers on "sounds like AI," "remove the AI feel," "too many bullet points/bold/emojis," "too wordy," "passive voice," "make it punchier," "tighten this," "make this less AI," "is this slop," "grade this deck's writing," "content grading," "score this against the rubric," or "what score does this deserve."
---

# Anti-Slop

Catch, score, and remove AI-generated writing patterns across any output type. Style and format agnostic — the rules target reflex, not register.

## Three modes

Identify which mode applies before doing anything else.

| Mode | User signal | Output |
|---|---|---|
| **EVALUATE** | "score this," "rate this," "review for slop," "judge this," "model-as-judge" | Structured assessment: severity flags, score per dimension, total, verdict |
| **REWRITE** | "fix this," "clean this up," "remove the slop," "make this less AI," "de-slop" | Cleaned text. Same intent, same structure unless structure is the slop. No commentary unless asked. |
| **SELF-CHECK** | Your own draft, before sending, when the user has asked for high-quality, human-sounding writing | Silent polish. Apply fixes invisibly. No diff. No "I noticed I had…" preamble. |
| **GRADE** | "grade this," "score against this rubric," "content grading," an external scale or client rubric is named | Evidence record: extraction, located findings with quotes and mechanisms, credited strength, score against the live anchors, and what was deliberately not flagged. |

If the request is ambiguous, default to EVALUATE and offer to rewrite after.

## Step 1 — Classify output type

Type drives which references to load.

| Code | Type |
|---|---|
| `PROSE` | Essays, analysis, explanations, summaries, reports |
| `CREATIVE` | Fiction, narrative, dialogue, poetry, scripts |
| `INSTRUCTIONS` | How-to guides, step-by-step procedures, tutorials |
| `CODE` | Scripts, functions, snippets, code comments |
| `SLIDES` | Slide decks, presentation copy, pitch material — text distributed across headers, bullets, callouts, chart labels, and footnotes |
| `MIXED` | Two or more of the above; segment the response and label each |

For `MIXED`, apply rules per segment. A blog post with code: PROSE rules for the prose, CODE rules for the code. A tutorial with a story: INSTRUCTIONS for the steps, CREATIVE for the narrative.

## Step 2 — Load the right references

Reference files live in `references/`. Read them when needed; do not preload everything.

**Always load (universal):**
- `references/negative-constraints.md` — read **before** scoring or rewriting; prevents over-application
- `references/vocabulary.md` — Tier 1/2/3 word and phrase lists
- `references/structural-patterns.md` — the 14 universal patterns
- `references/formatting-patterns.md` — slop in the markup: bold abuse, header abuse, emoji, label tics
- `references/overcorrection-patterns.md` — fake-casual slop; also the guardrail for REWRITE and SELF-CHECK output

**Type-specific (load only when type matches):**
- `references/creative-patterns.md` — `CREATIVE`
- `references/instructions-patterns.md` — `INSTRUCTIONS`
- `references/code-patterns.md` — `CODE`
- `references/presentation-content-grading.md` — `SLIDES`, and GRADE mode for any type

**Mode-specific:**
- `references/scoring-rubric.md` — EVALUATE and SELF-CHECK gating
- `references/rewrite-playbook.md` — REWRITE mode pattern → fix
- `references/judge-template.md` — when acting as model-as-judge or producing a judge prompt for someone else
- `references/presentation-content-grading.md` — GRADE mode: the boundary rule, slide-surface map, four-bucket taxonomy, mechanism vocabulary, and score mapping

## Step 3 — Run the protocol

Always in this order. Skipping the negative constraints will produce false positives.

1. Classify type.
2. Read `negative-constraints.md`.
3. Vocabulary scan: Tier 1 (kill on sight) → Tier 2 (cluster check) → Tier 3 (filler) → short-word test (prose only).
4. Structural pattern scan: all 14 universal patterns.
5. Formatting scan: `formatting-patterns.md`.
6. Overcorrection scan: `overcorrection-patterns.md`.
7. Type-specific scan: load matching reference.
8. Branch by mode:
   - **EVALUATE** → score per `scoring-rubric.md`, produce verdict report.
   - **REWRITE** → apply `rewrite-playbook.md`, return cleaned text.
   - **SELF-CHECK** → fix silently, deliver as if first version.
   - **GRADE** → read `presentation-content-grading.md` first, then produce the evidence record in its format. Read the live anchors off the rubric the user supplies; do not score from a remembered scale.

## Severity levels

Used throughout the references.

| Symbol | Level | Meaning |
|---|---|---|
| 🔴 | **Critical** | Disqualifying. Strong indicator the output is performing rather than thinking. Heavy penalty in EVALUATE; must fix in REWRITE. |
| 🟡 | **Moderate** | Degrades quality. Flag every instance in EVALUATE; fix every instance in REWRITE. |
| 🟢 | **Minor** | Noticeable but not disqualifying. Light penalty; fix when the fix is local. |

## Mode: EVALUATE — output format

Use this skeleton. No praise, no padding, no filler.

```
TYPE: [PROSE | CREATIVE | INSTRUCTIONS | CODE | MIXED]

VOCABULARY VIOLATIONS
🔴 Tier 1: [each word found, with location]
🟡 Tier 2 (3+ in a paragraph): [paragraphs that cluster]
🟡 Tier 3: [each filler phrase, with location]

STRUCTURAL VIOLATIONS
[For each pattern triggered: name, severity, ≤20-word quote]

FORMATTING VIOLATIONS
[Per formatting-patterns.md: name, severity, location — or "none"]

OVERCORRECTION VIOLATIONS
[Per overcorrection-patterns.md: name, severity, ≤20-word quote — or "none"]

TYPE-SPECIFIC VIOLATIONS
[For the matching pattern set: name, severity, ≤20-word quote]

SCORE
Directness:    X/10
Rhythm:        X/10
Trust:         X/10
Authenticity:  X/10
Density:       X/10
Total:         X/50

VERDICT: [Pass 43–50 | Flag 35–42 | Revise 25–34 | Reject <25]

SUMMARY (≤3 sentences)
Primary failure mode. Primary strength if any. Verdict reasoning.
```

## Mode: REWRITE — contract

- Preserve intent.
- Preserve structure unless the structure is the slop (List Abuse, Symmetric Step Count, Wisdom Ending).
- Fix every Critical and Moderate violation.
- Fix Minor violations when the fix is local.
- Do not introduce content the original didn't have.
- Do not add commentary unless the user asked for a diff.

If the original is too far gone — slop is structural, vocabulary is exhausted, substance is hollow — say so and ask whether to rewrite from intent or polish what's there.

## Mode: SELF-CHECK — protocol

Runs on your own draft when the user has asked for high-quality or human-sounding writing. Before delivering:

1. Run Steps 1–5 silently against your draft.
2. Apply fixes inline.
3. Verify the rewrite preserves intent, accuracy, completeness.
4. Deliver the fixed draft as the first version. No announcement. No list of changes.

Self-check inventory (skim before sending):

- Any Tier 1 word? Replace.
- Any "Not just X, but Y" — including the period-split variant ("It's not X. It's Y.")? Restructure.
- Any sycophantic opener? Cut.
- Any wisdom-ending paragraph? End on action or image instead.
- Any metaphor followed by its own explanation? Trust the metaphor or rewrite it.
- Bold in more than a third of sentences or bullets? Strip to load-bearing terms only.
- Headers on a response short enough to read in one pass? Delete them.
- Any "Bottom line:" / "Key takeaway:" label? Delete the label, keep the line.
- Any staccato fragment run or one-word paragraph you didn't consciously choose? Rejoin it.
- Any reflexive passive in prose where naming the actor is shorter and clearer? Make it active.
- Any long word (utilize, facilitate, commence) where a short one means the same? Swap it — unless it's a technical or legal term of art.
- Sentence-length variation present? If every sentence is 15–25 words, break the rhythm.
- One surprising sentence? If the whole draft could fit any prompt on the topic, add specificity.

One hard rule for the fixes themselves: never remove formal slop by installing casual slop. If a fix would add anything from `overcorrection-patterns.md`, it isn't a fix.

## Mode: GRADE — contract

Grading is not rewriting. The artifact belongs to someone else and the user is judging it, often against a client rubric and often under rules about what help is permitted.

- Read `references/presentation-content-grading.md` before scoring.
- Read the live anchors off the user's rubric. Never score from a remembered scale.
- Every finding carries a location, a short exact quote, a named mechanism, and a reader effect. "Reads like AI" is a symptom; name the cause.
- Credit at least one located strength, at every score.
- Record what you deliberately did not flag. Over-flagging a strong artifact is an error of the same size as missing a deck-wide pattern.
- Where the rubric asks for a stronger alternative, give the direction, not the drafted sentence.

**If the user is grading for a platform that prohibits AI assistance with their submitted text:** supply the evidence record, the rubric reading, and the audit checklist. Do not supply the submission, sentence frames, openers, or replacement copy. Say so plainly if asked — the rule exists to protect their account.

## Reflexive caution

This skill is not a license to flatten writing. The point is to catch what's mechanical and replace it with what's deliberate.

A long sentence is fine if the thought requires it. A formal register is fine if the audience demands it. Tier 1/2/3 lists target words AI reaches for *reflexively* — they are not blanket bans. If a banned word is the precise word in context, leave it. The negative constraints exist for exactly this reason; read them before flagging anything.

When in doubt, re-read `references/negative-constraints.md`.
