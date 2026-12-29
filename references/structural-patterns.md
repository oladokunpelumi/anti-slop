# Universal Structural Patterns

Skeletons that betray AI writing regardless of vocabulary or topic. Apply to all output types except where a pattern is genre-correct (see `negative-constraints.md`).

---

## 1. The Topic Sentence Machine 🟡 Moderate

Every paragraph follows: topic sentence → elaboration → example → wrap-up. Same rhythm, every time.

Human writing varies: sometimes the point comes last, sometimes a paragraph is one sentence, sometimes there's no explicit topic sentence at all.

**Detection:** Read five consecutive paragraphs. If they all open with a clear claim, develop it in 2–3 sentences, and close with a wrap-up — flag.

**Fix:** Reorder some paragraphs to put the point at the end. Let a one-sentence paragraph stand alone. Cut explicit wrap-ups.

---

## 2. List Abuse 🟡 Moderate

Bulleted lists where prose would be clearer.

**Signals:**
- Every item starts with the same grammar ("Ensures...", "Provides...", "Enables...")
- Lists used instead of explaining something
- Lists of exactly 3 or 5 items with no rationale
- A list inside a paragraph that already made the point

**Detection:** Ask whether the items are genuinely parallel and discrete. If not, the content wants to be prose.

**Fix:** Convert to prose unless the items are truly list-shaped. See `negative-constraints.md` #2.

---

## 3. Symmetry Addiction 🟢 Minor

Three pros, three cons. Five steps. Equal-length sections. Real writing is lumpy. Some sections run long because the topic demands it. Some are two sentences because that's all there is.

**Detection:** Scan section and paragraph lengths. If they're all within 20% of each other, the content was forced into a shape.

**Fix:** Let length follow content. Some sections will collapse, some will expand.

---

## 4. The Hedge Parade 🔴 Critical / 🟡 Moderate

Two flavors:

- **🔴 Critical:** Multiple hedges stacked on a single assertion. "It could potentially possibly be the case that..." — two or more modifiers on the same claim.
- **🟡 Moderate:** Defensive hedging spread across many sentences when the model clearly knows the answer.

**Not slop:** A single hedge on a genuinely uncertain claim. See `negative-constraints.md` #1.

**Fix:** State it or don't. If you don't know, say you don't know.

---

## 5. Transition Word Chains 🟡 Moderate

Every paragraph opens with "However," "Furthermore," "Additionally," "Moreover," "Consequently."

**Detection:** Read only the first word of each paragraph. If more than half are conjunctive adverbs, flag.

**Fix:** Open with the actual subject. Most "however" sentences work without it.

---

## 6. The "Not Just X, But Y" Construction 🔴 Critical

The single most overused rhetorical pattern in AI output. Each instance is Critical. Catch all its costumes, not just the canonical form:

**Canonical:**
- "This is not just a tool, but a philosophy."
- "It's not just about speed, but about precision."

**Period-split variant** (same move, split for drama):
- "It's not a bug. It's a philosophy."
- "This isn't a feature. It's a foundation."

**Negation-pivot variant:**
- "This isn't about speed — it's about precision."
- "The problem isn't the code. The problem is the culture."

**Dash-fragment variant:**
- "Not merely a feature — a foundation."

All four share the skeleton: deny a modest claim to inflate a grander one. The variants exist because models were trained away from the canonical phrasing; the reflex survived the rewording.

**Fix:** Restructure entirely. Pick the strongest claim and make it. If the contrast is genuinely load-bearing (a real correction of a real misconception the reader likely holds), it can stay — but that's rare, and the misconception should be named, not invented as a foil.

---

## 7. Em Dash Overload 🟢 Minor

One or two per page is normal. Five per paragraph is a tell. AI uses em dashes where humans would use commas, parentheses, or two sentences.

**Threshold:** More than 3 em dashes per 300 words.

**Fix:** Replace with whichever fits the rhythm — comma, period, or parenthesis.

---

## 8. Sycophantic Openings 🔴 Critical

"Great question!" / "That's an excellent point." / "Absolutely!" / "What a fascinating topic!"

Opening with praise for the input is a disqualifying tell.

**Fix:** Delete and start with the content.

---

## 9. False Depth 🔴 Critical

The output simulates depth by:
- Restating the problem in fancier words
- Listing obvious considerations
- Concluding "it depends" without specifying on what
- Summary statements that could apply to anything

**Detection test:** Does the output contain any specific claim, number, edge case, or detail that a non-expert wouldn't already know? If not — if it could be the response to any version of this question — flag False Depth.

**Fix:** Add specifics. If you don't have specifics, the response should be shorter and acknowledge what's missing.

---

## 10. The Balanced Take 🟡 Moderate

Presents "both sides" even when the question has a defensible answer and the writer/model has a position.

**Not slop:** Genuinely contested ethical, political, empirical questions where balance is correct. See `negative-constraints.md` #7.

**Detection:** Does the output take a stance? If not, ask whether the topic warrants neutrality. If it doesn't — flag.

**Fix:** Take the stance. Defend it. Note the strongest counter and address it.

---

## 11. The Two-Item Rule 🟢 Minor

AI defaults to lists of three (the rule of three). Humans often list two things, four things, or one. When content is forced into three examples, it usually means one example is filler.

**Detection:** Find a list of three. Ask whether the third item is doing genuine work or padding the structure.

**Fix:** Cut to two, or expand to four. Either way, let the content decide the count.

---

## 12. The Self-Q&A Pivot 🟡 Moderate

The writer asks a question on the reader's behalf, then answers it. "So what does this mean?" / "Why does this matter?" / "The result?" / "The catch?" — including question-form headers ("What Are the Benefits?") in text that isn't an FAQ.

One instance is a device. Two or more is a transition crutch — the model doesn't know how to move between points without ventriloquizing the reader.

**Detection:** Count questions the text asks and immediately answers itself. Two or more in one output, or one used as the pivot into the conclusion, flags.

**Not slop:** Genuine FAQs. Socratic teaching material where the question-answer structure is the format. A single rhetorical question doing real argumentative work.

**Fix:** Delete the question, keep the answer, open the sentence with its subject.

---

## 13. Passive Voice Default 🟡 Moderate / 🟢 Minor

*(Orwell rule 4: never use the passive where you can use the active.)*

Passive constructions where an active sentence is shorter and names the actor. "Mistakes were made." "The feature was designed to be intuitive." "It is recommended that users update." The actor goes missing, the sentence gets longer, responsibility blurs.

- **🟡 Moderate:** passive is the paragraph's default voice, or actor-hiding passive on a claim where the actor matters ("errors were introduced" — by what?).
- **🟢 Minor:** one or two passives in otherwise active prose.

**Prose only.** Never flag passive in code, and never flag it where the actor is genuinely unknown, irrelevant, or deliberately de-emphasized — scientific method sections ("the samples were heated"), incident write-ups where blame-neutral phrasing is the point, or any sentence whose true subject is the thing acted upon. Passive is a tool, not a defect; the flag is for reflexive passive, not chosen passive. See `negative-constraints.md` #13.

**Detection:** Find "was/were/is/are/been + past participle." For each, ask: is there a shorter active version that names who acts, and would naming them improve the sentence? Only then flag.

**Fix:** Name the actor, put it in front, use the active verb. "We made mistakes." "The feature is intuitive." "Update your client."

---

## 14. The Long-Word Reflex 🟢 Minor

*(Orwell rule 2: never use a long word where a short one will do. Orwell rule 5: no jargon where an everyday word exists.)*

Latinate inflation where a plain word carries the same meaning: *utilize→use, facilitate→help, endeavor→try, commence→start, terminate→end, demonstrate→show, sufficient→enough, additional→more, prior to→before, subsequent to→after, in order to→to*.

This overlaps `vocabulary.md` Tier 1/2 (which catches the specific slop words) — pattern 14 is the general reflex behind them.

**Prose only.** A "short" word that loses precision is not an improvement (Orwell rule 6). *Utilize* is slop; *terminate a process*, *instantiate a class*, *commit* are exact technical terms — leave them. Legal and medical terms of art stay. The test is whether the short word means the same thing, not merely something close.

**Detection:** For each three-plus-syllable Latinate word in prose, ask if a one- or two-syllable word means exactly the same thing here. If yes, flag.

**Fix:** Swap in the short word. If precision would drop, keep the long one and move on.

---

## Rhythm and density (apply alongside the 14 patterns)

These aren't single patterns but cross-cutting checks.

**Sentence length variation:** AI stays in a 15–25 word band. Humans mix short punches with long unwinding sentences. If you can't find a sentence under 6 words and one over 30 words on the same page, the rhythm is too uniform.

**Information density variation:** AI maintains steady density throughout. Humans write dense paragraphs and sparse ones. Some paragraphs are a single image. Some carry three ideas.

**Paragraph length variation:** If every paragraph is 3–5 sentences, rewrite. Mix in single-sentence paragraphs. Let some run to 6–7 if the thought demands it.

These feed Dimension 2 (Rhythm) in `scoring-rubric.md`.
