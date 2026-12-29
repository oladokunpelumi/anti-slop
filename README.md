# anti-slop

Catch, score, and remove AI-generated writing patterns — across prose, creative, instructions, code, and slides.

This skill detects writing that sounds like it was produced by a language model: Tier 1/2/3 vocabulary tells ("delve," "leverage," "comprehensive"), structural tics (the topic-sentence machine, list abuse, "not just X but Y"), formatting abuse (bold and header spam, emoji ornaments), fake-casual overcorrection, passive-voice default, and wordiness. It applies Orwell's plain-English rules to prose — never to code or terms of art.

## Three modes

| Mode | When to use | Output |
|------|-------------|--------|
| **EVALUATE** | "score this," "review for slop," "is this AI?" | Structured assessment: severity flags, per-dimension score, total, verdict |
| **REWRITE** | "fix this," "clean this up," "de-slop this" | Cleaned text, same intent and structure |
| **SELF-CHECK** | Your own draft before sending | Silent polish — delivered as the first version, no commentary |
| **GRADE** | "grade this against this rubric" | Evidence record: quotes, mechanisms, scored against the live anchors |

If the request is ambiguous, default to EVALUATE and offer to rewrite after.

## How it works

**Step 1 — Classify the output type.** PROSE, CREATIVE, INSTRUCTIONS, CODE, SLIDES, or MIXED. The type decides which reference files to load.

**Step 2 — Load the references.** `references/negative-constraints.md` is always read first — it prevents false positives. Then `vocabulary.md`, `structural-patterns.md`, `formatting-patterns.md`, and `overcorrection-patterns.md`. Type-specific and mode-specific references load only when needed.

**Step 3 — Run the scan.** Vocabulary (Tier 1 → Tier 2 clusters → Tier 3 filler → short-word test), then all 14 structural patterns, then formatting, then overcorrection, then type-specific patterns.

**Step 4 — Branch by mode.** EVALUATE scores Directness, Rhythm, Trust, Authenticity, Density (1–10 each, total out of 50) and returns a verdict (Pass 43–50, Flag 35–42, Revise 25–34, Reject below 25). REWRITE applies the rewrite-playbook fixes. SELF-CHECK fixes silently. GRADE reads the live rubric anchors and produces an evidence record.

## What counts as slop

**Tier 1 vocabulary** (kill on sight): `delve`, `utilize`, `leverage` (non-financial), `facilitate`, `elucidate`, `embark`, `endeavor`, `encompass`, `multifaceted`, `tapestry`, `testament`, `paradigm`, `synergy`, `holistic`, `catalyze`, `juxtapose`, `nuanced`, `realm`, `landscape`, `myriad`, `plethora`. Three or more Tier 1 violations in one output forces a Reject.

**Tier 2** (suspicious in clusters): `robust`, `comprehensive`, `seamless`, `cutting-edge`, `innovative`, `streamline`, `empower`, `foster`, `enhance`, `elevate`, `optimize`, `scalable`, `pivotal`, `intricate`, `profound`, `resonate`, `underscore`, `harness`, `navigate`, `cultivate`, `bolster`, `cornerstone`, `game-changer`, `transformative`, `crucial`, `vital`, `boasts`, `vibrant`, `bustling`, `rich`, `dynamic`, `nestled`, `stands as`, `a hub of`, `ever-evolving`, `whether you're`. Three Tier 2 words in one paragraph = one Moderate violation.

**Tier 3** (filler phrases): "It's worth noting that…", "Importantly, …", "Let's dive into…", "In conclusion, …", "Furthermore, …", "At the end of the day…", "Without further ado…", "Simply put, …", "At its core, …", "Enter [X].", "Think Uber but for Y.", "deep dive," "unpack," "double-click on," and dozens more. Delete on sight.

**14 structural patterns**: topic-sentence machine, list abuse, symmetry addiction, hedge parade, transition word chains, "not just X but Y" (Critical), em dash overload, sycophantic openings (Critical), false depth (Critical), balanced take, two-item rule, self-Q&A pivot, passive-voice default, long-word reflex.

## Negative constraints — read before scoring

The skill deliberately does not flag:

- Domain-accurate hedging ("this medication may cause drowsiness")
- Genuinely list-shaped content (installation prerequisites, ingredients)
- Short responses that fully answer the question
- Technical terms of art (`terminate a process`, `instantiate`, `commit`)
- Fiction rules applied to nonfiction
- Safety warnings proportionate to the risk
- Genuinely contested topics where balance is correct
- Genre conventions (a legal brief reads formal; a noir story uses fragments)
- Quoted material

This guards against over-application. The point is not to homogenize all writing toward one voice — it's to catch text that defaults to AI's register when something else was called for.

## Files

- `SKILL.md` — the skill definition: modes, type table, protocol, severity levels, mode output formats, rewrite contract, self-check inventory, grade contract.
- `references/` — the pattern and scoring references loaded by the protocol:
  - `negative-constraints.md` — guards against false positives (always read first)
  - `vocabulary.md` — Tier 1/2/3 word lists, short-word test
  - `structural-patterns.md` — the 14 universal patterns
  - `formatting-patterns.md` — bold, header, emoji, label, table abuse
  - `overcorrection-patterns.md` — what a bad rewrite looks like (staccato fragments, performative bluntness, costume casualness)
  - `scoring-rubric.md` — Directness / Rhythm / Trust / Authenticity / Density, verdict thresholds, override conditions
  - `rewrite-playbook.md` — pattern → fix mappings for REWRITE mode
  - `judge-template.md` — model-as-judge output format
  - `code-patterns.md`, `creative-patterns.md`, `instructions-patterns.md` — type-specific scans
  - `presentation-content-grading.md` — SLIDES type and GRADE mode

## Using it

When you ask me to evaluate, score, review, rewrite, polish, tighten, or de-slop any output, I run this protocol against the text before I reply. You can also ask me to run SELF-CHECK on my own drafts before I send them.

The rules target reflex, not register. A long sentence is fine if the thought requires it; a formal register is fine if the audience demands it. The negative constraints exist exactly to keep the skill from flattening writing.
