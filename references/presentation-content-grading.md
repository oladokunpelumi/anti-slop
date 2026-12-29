# Presentation Content Grading

Load for `SLIDES` type and for GRADE mode. Covers slop detection in slide decks and scoring against an external client rubric.

Read `negative-constraints.md` first. Slide text is compressed by design: a three-word header is not a fragment problem, and a bullet without a verb is not automatically slop. The compression that would be terse in prose is the register here.

---

## 1. The boundary — read before anything else

Some grading platforms prohibit AI writing **or assisting with** the evaluator's submitted rationale, with account termination as the penalty. When a user is grading for a platform:

**Do:** identify patterns, name mechanisms, locate evidence, explain the rubric, map a score to anchors, audit their own draft against a checklist, build worksheets, run practice on archived material.

**Do not:** write the rationale, supply sentence frames or openers, produce a phrase bank, draft the replacement copy the deck should have used, or generate per-slide findings written as submittable prose.

The difference is between teaching the diagnosis and performing the submission. If the user asks for text they will paste into a live task, say plainly that this crosses their platform's rule and offer the checklist instead.

Where a rubric asks the evaluator to suggest a stronger alternative, supply the **direction** — name the missing actor, keep the dropped qualifier, settle the ambiguity — not the rewritten sentence.

---

## 2. Where slop lives on a slide

Prose slop and slide slop surface differently. Scan by position.

| Position | Most common failure |
|---|---|
| Cover line | Inflated significance; slogan with no claim |
| Slide header | Names a subject instead of asserting a claim; staged contrast |
| Subheader / kicker | Filler adjectives, rhetorical triads, "not X but Y" |
| Body bullets | Parallel enumeration past the point; label-colon tics; a qualifier dropped in compression |
| Callout / big number | A figure with no stated population, base, or comparison |
| Chart title, axis, legend, data labels | Ambiguous categories; a missing series the claim needs; unlabelled groups |
| Table text | Column heads that do not say what the numbers measure |
| Footnote / source line | Attribution naming no author, sample, or date |
| Section divider | Restates the request |
| Closing slide | Canned outlook; generic call to action the content did not build toward |

**Scope discipline.** Where a rubric grades content only, every *word* on the slide is in scope, including chart and footnote text. How that text is *rendered* — font, size, colour, alignment, spacing, wrapping, overlap, image quality, chart styling — is not. A chart missing a series the claim needs is a content gap. A chart in an ugly colour is not.

---

## 3. Four-bucket taxonomy

Most client rubrics for this work classify slop into four buckets. They map onto the skill's existing pattern sets.

| Bucket | Flag when | Skill cross-reference |
|---|---|---|
| **1 — Formulaic, slogan-like, figurative** | The claim is understandable but packaged as stock formula, slogan, staged cadence, or strained figure | `structural-patterns.md` (negative parallelism, symmetry, wisdom ending); `vocabulary.md` Tier 1 and 2 |
| **2 — Vague, inflated, unsupported** | The reader cannot tell what changed, why the benefit follows, or what supports the claim | `structural-patterns.md` (hollow abstraction, unnamed authority) |
| **3 — Wordy, jargon-filled, indirect** | A shorter sentence keeps every fact and every real qualification | `vocabulary.md` short-word test; Orwell rules in `SKILL.md` |
| **4 — Unnecessary framing, repetition, structure** | Setup, repetition, or formatting delays the point | `formatting-patterns.md`; `structural-patterns.md` (throat-clearing) |

### Coded sub-patterns

**Bucket 1** — S1.1 inflated contrast · S1.2 negative parallelism ("not just X but Y", including the period-split form) · S1.3 stock formula · S1.4 slogan fragment · S1.5 rhetorical triad · S1.6 overlong parallel enumeration · S1.7 manufactured punctuation rhythm · S1.8 inflated significance · S1.9 promotional register · S1.10 synthetic consensus · S1.11 canned ending · S1.12 AI-vocabulary cluster · S1.13 mechanical label bullets

**Bucket 2** — S2.1 empty abstraction · S2.2 unclear meaning · S2.3 tacked-on benefit · S2.4 unresolved referent · S2.5 unnamed authority · S2.6 process instead of reason · S2.7 informal substitution for a measurable statement · S2.8 oversimplification that drops the operative condition · S2.9 category error

**Bucket 3** — S3.1 bureaucratic phrasing · S3.2 overcomplicated structure · S3.3 compressed abstraction · S3.4 indirect comparison · S3.5 stacked hedging · S3.6 unnecessary verbosity · S3.7 unexplained jargon · S3.8 register mismatch · S3.9 part-of-speech ambiguity · S3.10 broken collocation

**Bucket 4** — S4.1 generic scene-setting · S4.2 restating the request · S4.3 meta-announcement · S4.4 redundant conclusion · S4.5 excessive structure · S4.6 repetition across slides · S4.7 non sequitur

### Do not flag

- A contrast stating a real distinction: "The fault is in the parser, not the tokenizer."
- Punctuation separating a genuine list or logical relation: "Red means stop, green means go."
- Accurate technical terms and stated legal conditions.
- Hedging matched to a real unknown: "preliminary because two regions have not reported."
- Framing that narrows scope, corrects the request, or aids navigation.
- One isolated phrase. A single instance is a note, not a verdict. Penalize what is conspicuous, repeated, unearned, or harmful.

---

## 4. Mechanism vocabulary

"Reads like AI" is a symptom, not a diagnosis. Name the cause.

| Term | Test |
|---|---|
| Non sequitur | The line does not follow from the line above it |
| Part-of-speech ambiguity | The phrase parses as verb and as adjective, unsettled |
| Broken collocation | A fixed phrase is missing its required completion |
| Unresolved referent | A figure, pronoun, or demonstrative has no stated base |
| Idiom misuse | The idiom exists but does not mean what the sentence needs |
| Register mismatch | The wording belongs to a different setting than the audience |
| Rhetorical triad | Three parallel items; the third adds nothing |
| Nominalisation | An action rewritten as a noun, hiding the actor |
| Unearned intensifier | An adjective asserting strength with nothing behind it |
| Boiler plate | Reusable across unrelated decks without edit |
| Oversimplification | A removed qualifier has widened the claim |
| Category error | The subject cannot hold the property asserted |

---

## 5. Synthesis

Clean wording and synthesis are separate properties, and client rubrics reward them separately at the top of the scale.

- **Claim test** — does each header assert something contradictable, or name a subject?
- **Proof test** — does the body under it establish that claim?
- **Compression test** — priority inside slides, connection across slides, many facts reduced to fewer stated conclusions?

A deck that lists eight controls and never says which two matter has not synthesized, however clean its sentences.

---

## 6. Score mapping

Client scales vary. Read the live anchors. A common 1–7 shape, with only odd numbers anchored:

| Score | Meaning |
|---:|---|
| 7 | Exceptionally clear and simple; ideas prioritized, connected, synthesized; no located defect |
| 6 | Clear and organized; isolated word-choice defects; adds rather than compresses |
| 5 | Clear and organized; minor writing or synthesis issues |
| 4 | Meaning recoverable everywhere, but defects recur or one section is internally disordered |
| 3 | Meaning understandable; writing often awkward, unclear, or poorly organized |
| 2 | Mostly recoverable with effort; at least one passage not recoverable at all |
| 1 | Incoherent; ideas lack meaningful organization |

**Ordered tie-breaks:** 1/2 — count blocked passages and check for a working order. 2/3 — can every line be paraphrased with effort? 3/4 — do clarity defects recur across three or more elements? 4/5 — does any defect force a re-read? 5/6 — are remaining defects word choices a reader glides past? 6/7 — does the deck prioritize, connect, and reduce?

**Floors and ceilings:** one unrecoverable passage caps at 2 · two, or no working order, caps at 1 · a slop pattern across three or more slides caps at 4 · headers naming subjects with no conclusion anywhere caps at 5 · any surviving located defect blocks 7.

A strong element does not raise a floor. Credit the clear header and score the failing body.

---

## 7. GRADE mode output

```
DECK: [identifier]
PROMPT ASKED FOR: [one line]

EXTRACTION
[slide | element | exact wording | first-read meaning: clear/effortful/unrecoverable]

FINDINGS
[location | quote (5–20 words) | bucket + code | mechanism | effect | direction]

STRENGTH
[location | quote | why it works | why to keep it]

SYNTHESIS
Claim: · Proof: · Compression:

SCORE
Floor set by: · Ceiling set by: · Tie-break applied: · Score: X/7

NOT FLAGGED
[do-not-flag cases checked and why they were left alone]
```

The `NOT FLAGGED` block is not optional. Over-flagging a strong deck is a scoring error in the same way as missing a deck-wide pattern, and writing down what was deliberately left alone is what keeps the two errors symmetrical.

When the user is grading for a platform, this output is their evidence record. They write the submission themselves.

---

## 8. Multi-deck batches

Several decks answering one prompt, scored in one sitting:

- Read all decks before scoring any. Score the extremes first; place the middle against them.
- Where two decks share a score, require a written one-line difference. If none can be written, one score is wrong.
- Where two decks are two or more points apart, name the property carrying the gap.
- Repeated wording across an evaluator's own responses is flaggable on most platforms. Vary the opening element across responses and sweep for any repeated five-word string before submission.
- Never reuse wording from a platform's published examples. Exemplar phrasing is the likeliest wording in the pool to be flagged as repeated.
