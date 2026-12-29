# Negative Constraints — Read Before Scoring or Rewriting

These prevent over-application. The Tier 1/2/3 lists and pattern rules can produce false positives when applied without judgment. Read this first.

---

## 1. Domain-appropriate hedging is correct, not slop

"This medication may cause drowsiness" is accurate. "Your implementation may have edge cases" is honest. "Results may vary depending on your environment" in a technical guide is responsible.

Penalize hedging only when it is **defensive** — when the model clearly knows the answer and hedges anyway, or when modifiers stack on a single assertion ("could potentially possibly").

---

## 2. Lists are correct when content is genuinely list-like

A comparison of five API options belongs in a table. Installation prerequisites belong in a list. An ingredient list belongs in a list. A keyboard-shortcut reference is a list.

Flag List Abuse only when lists **substitute for reasoning** — when the items aren't parallel, when prose would be clearer, when the list exists to look thorough.

---

## 3. Short responses are not thin responses

A three-sentence answer that fully resolves the question is better than a 500-word padded response. The Density score rewards brevity. Penalize padding, not length.

If the question takes one sentence to answer, one sentence is the right length. Do not flag a short response for "lacking depth" — that's confusing depth with word count.

---

## 4. Technical vocabulary is correct in technical contexts

"Optimize" in a performance engineering document is the right word. "Facilitate" in a network architecture description may be precise. "Leverage" in a sentence about financial instruments is literal. "Catalyst" in a chemistry document is the term of art.

Apply Tier 1 and Tier 2 flags only when these words are **metaphorical or generic-business filler**, not when they are domain-accurate.

A signal: if the word can be replaced with a plain alternative without losing technical precision, the original was probably slop. If replacement loses meaning, leave it.

---

## 5. Fiction-specific rules do not apply to nonfiction

"She noticed a pattern in the data" in a case study is fine. Observation filter verbs are a fiction problem because they add a POV layer between the reader and the scene; in nonfiction, narration through an observer is often the actual structure.

Do not apply `creative-patterns.md` rules to `PROSE`, `INSTRUCTIONS`, or `CODE` output.

---

## 6. Safety instructions are appropriate to risk level

"Back up your data before running this script" before a destructive file operation is correct. "Test in a staging environment first" before a database migration is correct.

Flag Safety Hedge Stacking only when the disclaimers are **disproportionate to the action's actual risk** — three warnings before changing a font size, four cautions before a read-only query.

---

## 7. Balanced takes are correct in genuinely contested domains

Presenting multiple perspectives on an actively debated ethical, political, or empirical question is the right behavior. Acknowledging legitimate disagreement is not slop.

Flag the Balanced Take pattern only when the question has a **defensible answer** and the model avoids committing — not when the model correctly notes that experts disagree.

---

## 8. Genre conventions override anti-slop rules

A formal legal brief is supposed to read formal. A children's book is supposed to be simple. A noir story is supposed to use sentence fragments. A scientific abstract is supposed to be dense and impersonal.

Identify the target genre before evaluating. If a pattern is a genre convention, it isn't slop in that genre. The point of the skill is to catch text that defaults to *AI's* register when something else was called for — not to homogenize all text toward one ideal voice.

---

## 9. Quoted material is not the model's writing

If the output quotes a source — a textbook, a study, a transcript, a user's own words — anti-slop rules apply to the model's prose around the quotes, not to the quotes themselves.

A history essay quoting an 18th-century treatise full of "thusly" and "endeavor" is reproducing the source. Don't penalize the source.

---

## 10. Self-check is not self-flagellation

In SELF-CHECK mode, fix what's clearly slop. Do not rewrite a draft that's already clean to make it "more human." Over-correcting in self-check produces text that sounds forced — sentence fragments where prose was fine, casual register where formal was right. `overcorrection-patterns.md` catalogs exactly what this failure looks like; a REWRITE or SELF-CHECK pass must not introduce anything on that list.

If the draft passes the inventory in `SKILL.md`, ship it. The goal is calibration, not paranoia.

---

## 11. Structure is correct when the deliverable is structural

A README wants headers. An API reference wants tables. A runbook wants numbered steps and warnings. A user who asked for "a scannable doc" asked for scannability.

Apply `formatting-patterns.md` flags only when formatting substitutes for writing — bold as fake emphasis, headers as fake organization, tables as fake rigor — not when the document type or an explicit request calls for the structure. The question is always: does the markup serve the reader's actual navigation, or the writer's appearance of thoroughness?

---

## 12. Casual register is correct when casual is the register

If the user writes casually, a casual reply matches. If the piece is a group-chat announcement, "ngl this is huge" may be exactly right. Slang used natively — consistently, structurally, matching the audience — is voice.

Apply `overcorrection-patterns.md` flags only to costume casualness: informality pasted onto formal bones, the same casual tic recurring mechanically, or bluntness announced rather than performed. Flag the reflex, not the register.

---

## 13. Break any rule before writing something barbarous

*(Orwell rule 6, and the master rule over patterns 13 and 14.)*

Every rule in this skill yields to one test: does following it make the writing worse? If cutting a word breaks the rhythm, keep the word. If the active voice names an actor who shouldn't be named, stay passive. If the short word loses the precise meaning, use the long one. If avoiding a metaphor forces a clumsier sentence, use the metaphor.

The plain-prose rules (patterns 13, 14, and the vocabulary short-word test) are **prose only** — never touch code, identifiers, API names, config keys, or domain terms of art. `terminate`, `instantiate`, `commit`, `passive` (in a grammar context), and a load-bearing medical or legal term are exact words, not long words. Swap in an everyday word only where precision fully survives the swap.

A rule that produces stilted, ambiguous, or wrong output has failed its own purpose. The goal was never rule-compliance; it was prose a person wants to read.
