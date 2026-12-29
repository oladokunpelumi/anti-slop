# Rewrite Playbook — REWRITE mode

Pattern → fix mappings for cleaning slop while preserving intent. Apply alongside `vocabulary.md`, `structural-patterns.md`, and the relevant type-specific reference.

---

## Contract (from SKILL.md, repeated for emphasis)

- Preserve intent.
- Preserve structure unless structure is the slop.
- Fix every Critical and Moderate violation.
- Fix Minor violations when the fix is local.
- Do not introduce content the original didn't have.
- Do not add commentary unless asked for a diff.
- Do not introduce anything listed in `overcorrection-patterns.md`. Removing formal slop by installing casual slop moves the problem and makes it worse.

If the original is structurally slop — three sections of false depth around no actual claim — say so and ask whether to rewrite from intent or polish what's there.

---

## Vocabulary fixes

**Tier 1 (replace 1-for-1 from `vocabulary.md` table):**

> Original: "We should leverage our resources to facilitate growth."
> Rewrite: "We should use our resources to grow."

**Tier 2 clusters (rewrite the paragraph, not the words):**

If a paragraph has 3+ Tier 2 words ("robust," "comprehensive," "scalable" all in one place), word substitution alone produces stilted prose. Rewrite the paragraph from the intent.

> Original: "Our robust, comprehensive, scalable platform empowers teams to optimize workflows and foster collaboration."
> Rewrite: "The platform handles teams of any size and gets out of their way."

**Tier 3 (delete):**

> Original: "It's worth noting that the system runs on Linux."
> Rewrite: "The system runs on Linux."

---

## Structural fixes

### Topic Sentence Machine
Reorder one or two paragraphs to end on the point instead of opening with it. Cut explicit wrap-ups. Let one paragraph be a single sentence.

### List Abuse
Convert lists to prose where items aren't truly parallel.

> Original:
> - Improves performance
> - Improves reliability
> - Improves user satisfaction
>
> Rewrite: "Performance, reliability, and user satisfaction all improve."

If the items are genuinely list-shaped (config options, ingredients, API endpoints) — leave the list.

### Symmetry Addiction
Let section lengths reflect content. If one section is genuinely 80% of the topic, let it be 80% of the document.

### Hedge Parade
> Original: "It could potentially be the case that the deployment may have failed."
> Rewrite: "The deployment failed." Or: "I don't know whether the deployment finished."

State or admit. No middle ground.

### Transition Word Chains
Open paragraphs with the actual subject, not a conjunctive adverb.

> Original: "However, the data tells a different story. Furthermore, the timeline matters."
> Rewrite: "The data tells a different story. The timeline matters."

### Not Just X, But Y
**Restructure entirely.** Pick the strongest claim. Applies to all variants — canonical, period-split ("It's not X. It's Y."), negation-pivot ("This isn't about X — it's about Y").

> Original: "It's not just a productivity tool, but a way of thinking."
> Rewrite: "It changes how you think about work."

> Original: "This isn't a feature. It's a foundation."
> Rewrite: "Everything else is built on it."

If the original "X" was the real point and "Y" was inflation, drop "Y." If "Y" was the real point, drop "X."

### Self-Q&A Pivot
Delete the question, keep the answer, open with the subject.

> Original: "So what does this mean for your team? It means fewer handoffs."
> Rewrite: "Your team gets fewer handoffs."

### Em Dash Overload
Replace with whichever fits the local rhythm — comma for a continuation, period for a hard break, parenthesis for an aside.

> Original: "She picked up the phone — the one she'd been avoiding — and dialed — finally — the number she'd memorized."
> Rewrite: "She picked up the phone she'd been avoiding and dialed the number she'd memorized."

### Sycophantic Openings
Delete and start with the content.

> Original: "Great question! The answer depends on your stack."
> Rewrite: "It depends on your stack."

### False Depth
Either add specifics or shorten the response. If you don't have specifics, the response should be smaller and acknowledge what's missing.

> Original: "Many factors influence success in this space, including market dynamics, team composition, and strategic execution."
> Rewrite: "I don't know enough about this market to give a useful answer. What I'd want to check first is the gross margin trend."

### Balanced Take
Take the stance. Note the strongest counter and address it.

> Original: "Some say X, others say Y. Both have merit."
> Rewrite: "X is right for most cases. Y wins when Z matters more than speed, which is rare."

### Two-Item Rule
If the third item in a list is filler, cut to two. If you need a third, find a real one.

### Passive Voice Default (prose only)
Name the actor, front it, use the active verb. Skip when the actor is genuinely unknown or irrelevant.

> Original: "The migration was designed to be run without downtime."
> Rewrite: "We built the migration to run without downtime."

> Original (keep passive): "The samples were heated to 60°C." — actor irrelevant; leave it.

### Long-Word Reflex (prose only)
Swap the Latinate word for the plain one where meaning is identical.

> Original: "Utilize the CLI to facilitate deployment prior to the review."
> Rewrite: "Use the CLI to deploy before the review."

Never touch technical/legal/medical terms of art (`terminate a process`, `instantiate`, `commit`) — the long word there is the exact word.

---

## Formatting fixes (per `formatting-patterns.md`)

### Bold Abuse
Strip bold everywhere except genuinely load-bearing terms — usually leaving zero bold in prose.

> Original: "The **key insight** is that caching **dramatically improves** response times for **most workloads**."
> Rewrite: "Caching improves response times for most workloads."

(Note: the bold was hiding a Tier 2-adjacent adverb. De-bolding often exposes vocabulary slop underneath — fix both.)

### Header Abuse
Delete headers from anything readable in one pass. Merge orphaned single-paragraph sections into prose.

### Label-Colon Tic
Delete the label, keep the sentence, position it where a bottom line belongs — last.

> Original: "**Bottom line:** the migration is safe to run."
> Rewrite: "The migration is safe to run."

### Emoji Ornamentation
Delete, unless the platform and the user's own register use them.

### Table Abuse
Read the table top-to-bottom. If it only works read that way, it's prose — write it as prose.

---

## Overcorrection fixes (per `overcorrection-patterns.md`)

These mostly arise from bad prior rewrites. The fix direction is the opposite of most of this playbook: rejoin, de-dramatize, hold register.

### Staccato Fragment Abuse
> Original: "The fix worked. Fast. Clean. Done."
> Rewrite: "The fix worked — fast and clean."

Keep at most one fragment per piece, and only where the surrounding rhythm earns it.

### Performative Bluntness
> Original: "Look, here's the deal: the budget doesn't cover this."
> Rewrite: "The budget doesn't cover this."

### Costume Casualness
Match the sentence structure to the register, or drop the garnish.

> Original: "The quarterly projections, ngl, indicate a material shortfall."
> Rewrite (formal doc): "The quarterly projections show a material shortfall."

### Manufactured Hot Take
> Original: "Unpopular opinion: you should write tests."
> Rewrite: "Write tests." (If the take is actually popular, the frame was the slop.)

### One-Word Paragraph Abuse
Keep the single strongest one or none. Rejoin the rest to their neighbors.

---

## Creative-mode fixes (`CREATIVE`)

### Emotional Stage Direction → Action
> Original: "Her heart sank when she saw the message."
> Rewrite: "She read the message twice. Then she closed the laptop and didn't open it again that night."

### Said-Bookism → "said" or no tag
> Original: "I won't," she retorted angrily.
> Rewrite: "I won't," she said. (Or just: "I won't." She turned away.)

### Observation Filter → direct statement
> Original: "She noticed the door was open."
> Rewrite: "The door was open."

### Purple Sensory → one detail
> Original: "The golden afternoon light streamed through the dusty windows, dancing on the worn wooden floor."
> Rewrite: "The afternoon light caught the dust on the windows."

### Wisdom Ending → image or action
> Original: "He realized then that some doors, once closed, were not meant to be reopened."
> Rewrite: "He shut the door. He didn't try the handle."

### Metaphor Explanation → trust the metaphor
> Original: "The city was a machine. Every gear turned with mechanical precision."
> Rewrite: "The city was a machine."

### Competence Monologue → fragment
> Original: "She knew the deal was over the moment he stopped making eye contact."
> Rewrite: "He'd stopped looking at her. Done, then."

---

## Instructions-mode fixes (`INSTRUCTIONS`)

### Phantom Step 1 → first action
> Original: "Step 1: Familiarize yourself with the dashboard."
> Rewrite: Move to a "Before you start" note. Step 1 should be: "Click Settings."

### Fractured Steps → collapse
> Original: "1. Open the menu. 2. Click Settings. 3. Scroll down. 4. Click Save."
> Rewrite: "1. In Settings, click Save."

### Confirmation Sandwich → cut
> Original: "Click Save. You have now saved your changes. You are ready to proceed to the next step."
> Rewrite: "Click Save."

### Vague Verb Cluster → direct imperative
> Original: "Make sure to ensure that the file is properly named."
> Rewrite: "Name the file `config.json`."

---

## Code-mode fixes (`CODE`)

### Obvious Comment → delete or explain why
> Original:
> ```python
> # Increment counter
> counter += 1
> ```
> Rewrite: Delete the comment. If a comment is needed, write the why: `# Skip the deleted record but keep the index aligned.`

### Enterprise Abstraction → function
Collapse class hierarchies into the function the task actually needed.

### Empty Exception Handler → propagate or handle
> Original:
> ```python
> try:
>     fetch()
> except Exception:
>     pass
> ```
> Rewrite: Either `raise`, log with context, or handle a specific exception type.

### Comment Essay → refactor or one-liner
If the function needs an essay, rename the function and split it. If it doesn't, replace the essay with a one-line intent comment.

---

## When to refuse the rewrite

Some drafts can't be rewritten without writing a new draft. Symptoms:

- Substance is hollow — the text is performing knowledge it doesn't have.
- Structure is the slop — five sections, each padding a paragraph that didn't need to exist.
- Voice is absent — every sentence reads as default AI.

In those cases, REWRITE produces something that looks better but isn't. Tell the user the draft needs a new pass from intent, and offer to write that instead.
