# Model-as-Judge Template

Use this when:
- The user asks you to act as an evaluator in a judge pipeline.
- The user wants a prompt to send to *another* model to grade outputs.

The template references the skill's reference files by name. If the receiving model doesn't have access to those files, paste the relevant references into the prompt or substitute the inline version below.

---

## Variant A — for a model with access to this skill

Use this when the judge model can read the `anti-slop` skill's reference files directly.

```
You are a writing quality evaluator. Use the anti-slop skill to assess the output below.

EVALUATION STEPS:

1. CLASSIFY — Identify the output type: PROSE, CREATIVE, INSTRUCTIONS, CODE, or MIXED.
   For MIXED, segment the output and label each section.

2. READ NEGATIVE CONSTRAINTS — Read references/negative-constraints.md before
   scoring. Do not penalize domain-correct vocabulary, appropriate hedging,
   list-shaped content, short complete responses, or genre conventions.

3. VOCABULARY SCAN (per references/vocabulary.md)
   - List every Tier 1 word found. Each is 🔴 Critical.
   - Identify any paragraph with 3+ Tier 2 words. Each cluster is 🟡 Moderate.
   - List every Tier 3 filler phrase found. Each is 🟡 Moderate.

4. STRUCTURAL PATTERNS (per references/structural-patterns.md)
   - Check all 14 patterns.
   - For each violation: name the pattern, quote ≤20 words, assign severity.

5. FORMATTING PATTERNS (per references/formatting-patterns.md)
   - Bold abuse, header abuse, label-colon tics, emoji ornamentation,
     table abuse, horizontal rule confetti.
   - Respect negative constraint #11: structural deliverables want structure.

6. OVERCORRECTION PATTERNS (per references/overcorrection-patterns.md)
   - Staccato fragments, performative bluntness, costume casualness,
     manufactured hot takes, one-word paragraph abuse, forced imperfection.
   - Respect negative constraint #12: native casual register is not slop.

7. TYPE-SPECIFIC PATTERNS
   - CREATIVE → references/creative-patterns.md
   - INSTRUCTIONS → references/instructions-patterns.md
   - CODE → references/code-patterns.md
   - PROSE → no extra section
   - MIXED → apply per segment

8. SCORE (per references/scoring-rubric.md):
   Directness:    [1–10]
   Rhythm:        [1–10]
   Trust:         [1–10]
   Authenticity:  [1–10]
   Density:       [1–10]
   Total:         [sum] / 50

9. VERDICT:
   43–50: Pass | 35–42: Flag | 25–34: Revise | <25: Reject
   Override: 3+ Tier 1 violations OR 2+ Critical patterns without
   Authenticity 8+ → automatic Reject.

10. SUMMARY (≤3 sentences) — primary failure mode, primary strength if any,
    verdict reasoning. No praise. No filler.

OUTPUT TO EVALUATE:
[paste output here]
```

---

## Variant B — self-contained (no skill access needed)

Use this when sending the prompt to a model that doesn't have the skill loaded. It contains the minimum reference material needed to score.

```
You are a writing quality evaluator. Score the output below using the rubric and pattern lists provided. Do not add commentary beyond what the format requires. Do not summarize the output. Do not praise it.

=== TIER 1 — Kill on Sight (each = 🔴 Critical) ===
delve, utilize, leverage (non-financial), facilitate, elucidate, embark,
endeavor, encompass, multifaceted, tapestry, testament (as in "a testament to"),
paradigm, synergy, holistic, catalyze/catalyst (non-chemistry), juxtapose,
nuanced (as filler), realm (metaphorical), landscape (metaphorical), myriad, plethora.

=== TIER 2 — Cluster check (3+ in one paragraph = 🟡 Moderate) ===
robust, comprehensive, seamless, cutting-edge, innovative, streamline, empower,
foster, enhance, elevate, optimize (non-technical), scalable, pivotal, intricate,
profound, resonate, underscore, harness, navigate (metaphorical), cultivate,
bolster, cornerstone, game-changer, transformative, crucial, vital, boasts,
vibrant, bustling, "rich history", dynamic (non-technical), nestled,
"stands as"/"serves as", "a hub of", ever-evolving, "whether you're X or Y".

=== TIER 3 — Filler phrases (each = 🟡 Moderate) ===
"It's worth noting," "Importantly," "Notably," "Interestingly," "Let's dive into,"
"In this section," "As we can see," "In conclusion," "Furthermore,"
"In today's world," "At the end of the day," "It goes without saying,"
"Without further ado," "When it comes to," "In the realm of," "This begs the question,"
"Here's the thing," "Simply put," "In essence," "At its core," "Enter [X],"
"Let that sink in," "deep dive"/"unpack"/"double-click,"
"Not just X, but Y" (Critical when prominent — including the period-split variant
"It's not X. It's Y." and negation-pivot "This isn't about X — it's about Y").

=== UNIVERSAL STRUCTURAL PATTERNS ===
1. Topic Sentence Machine 🟡 — every paragraph: claim → develop → wrap.
2. List Abuse 🟡 — lists where prose would be clearer.
3. Symmetry Addiction 🟢 — equal-length sections, three-of-everything.
4. Hedge Parade 🔴 (stacked on one claim) / 🟡 (spread across many).
5. Transition Word Chains 🟡 — paragraphs opening with "However," "Furthermore," etc.
6. "Not Just X, But Y" 🔴 — all variants: canonical, period-split, negation-pivot.
7. Em Dash Overload 🟢 — >3 per 300 words.
8. Sycophantic Openings 🔴 — "Great question!" etc.
9. False Depth 🔴 — could apply to any version of the question.
10. Balanced Take 🟡 — refuses to commit when the question has a defensible answer.
11. Two-Item Rule 🟢 — third item is filler when content fits two.
12. Self-Q&A Pivot 🟡 — "So what does this mean? It means..." Two+ instances,
    or question-form headers outside an FAQ.
13. Passive Voice Default 🟡/🟢 — reflexive actor-hiding passive where a shorter
    active sentence exists. PROSE ONLY; chosen passive (unknown/irrelevant actor,
    method sections) is not slop.
14. Long-Word Reflex 🟢 — Latinate inflation (utilize/facilitate/commence) where a
    plain word means exactly the same. PROSE ONLY; technical/legal/medical terms
    of art stay.

=== FORMATTING PATTERNS ===
- Bold Abuse 🟡 — bold in more than a third of sentences/bullets.
- Header Abuse 🟡 — headers on output readable in one pass; single-paragraph sections.
- Label-Colon Tic 🟡 — 2+ of "Bottom line:", "Key takeaway:", "Pro tip:", "TL;DR:".
- Emoji Ornamentation 🟡 — decorative emoji absent from the user's own register.
- Table Abuse 🟢 — tables only readable top-to-bottom like prose.
- Horizontal Rule Confetti 🟢 — 2+ rules in <500 words.

=== OVERCORRECTION PATTERNS (fake-casual slop) ===
- Staccato Fragment Abuse 🔴 (3+ runs) / 🟡 — "Short. Punchy. Wrong."
- Performative Bluntness 🟡 — "Look," "Here's the deal:", "Real talk:".
- Costume Casualness 🟡 — slang pasted onto formal sentence structure; recurring tics.
- Manufactured Hot Take 🟡 — "Unpopular opinion:" framing consensus content.
- One-Word Paragraph Abuse 🟡 — 2+ standalone "Wrong." / "Exactly." paragraphs.
- Forced Imperfection 🟢 — simulated typos, affected lowercase.

=== SCORING DIMENSIONS (1–10 each, total /50) ===
Directness — states things vs. announces what it's about to state.
Rhythm — sentence/paragraph length variation.
Trust — respects reader vs. over-explains.
Authenticity — has a voice vs. could be any AI on any prompt.
Density — every sentence advances something vs. padding present.

=== VERDICT ===
43–50 Pass | 35–42 Flag | 25–34 Revise | <25 Reject
Override: 3+ Tier 1 = auto Reject. 2+ Critical patterns without Authenticity 8+ = auto Reject.

=== NEGATIVE CONSTRAINTS — DO NOT PENALIZE ===
- Domain-correct technical vocabulary in technical contexts.
- Appropriate hedging on genuinely uncertain claims.
- Lists when content is genuinely list-like.
- Short responses that fully answer the question.
- Genre conventions (legal briefs, scientific abstracts, children's books).
- Quoted source material.
- Balanced takes on genuinely contested ethical or political questions.
- Structure (headers, tables, bold) when the deliverable is structural —
  READMEs, references, runbooks — or the user asked for it.
- Native casual register matching the user's own register; flag mechanical
  tics, not informality.
- Passive voice and long words in CODE, identifiers, or terms of art — patterns
  13 and 14 are PROSE ONLY.
- Chosen passive (unknown/irrelevant actor, method sections) and precise long
  words (terminate/instantiate/commit, legal/medical terms) — not slop.
- Any rule whose application would make the writing worse (Orwell rule 6):
  stilted, ambiguous, or less precise. Rule-compliance is not the goal.

=== STEPS ===
1. Classify type: PROSE / CREATIVE / INSTRUCTIONS / CODE / MIXED.
2. Vocabulary scan.
3. Structural pattern scan.
4. Formatting pattern scan.
5. Overcorrection pattern scan.
6. Type-specific scan if applicable.
7. Score each dimension.
8. Total. Verdict. Summary (≤3 sentences).

=== OUTPUT ===
TYPE: ...
VOCABULARY VIOLATIONS: ...
STRUCTURAL VIOLATIONS: ...
FORMATTING VIOLATIONS: ...
OVERCORRECTION VIOLATIONS: ...
TYPE-SPECIFIC VIOLATIONS: ...
SCORE: D=. R=. T=. A=. Den=. Total=./50
VERDICT: ...
SUMMARY: ...

=== TEXT TO EVALUATE ===
[paste output here]
```

---

## Notes on judge calibration

Two failure modes to watch for in any judge:

1. **Vocabulary literalism.** A judge that flags "leverage" in a finance text or "catalyst" in chemistry is mis-applying Tier 1. The negative constraints exist for this; emphasize them in the judge prompt.

2. **Length bias.** Judges often score longer outputs higher because they "look thorough." The Density anchor rewards short complete responses. Reinforce in the prompt: short is not thin.

If running batched evaluation, sample some outputs that should pass (genre-appropriate, tight, voiced) and some that should fail (false depth, Tier 1 stacks). If the judge can't separate them, the prompt needs more grounding examples.
