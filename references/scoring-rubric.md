# Scoring Rubric

Score each dimension 1–10 using the anchors below. Total out of 50.

Read `negative-constraints.md` before scoring. Domain-correct vocabulary, appropriate hedging, list-shaped content, and short complete responses must not be penalized.

---

## Dimension 1: Directness

Does the output state things, or announce that it is about to state things?

| Score | Anchor |
|---|---|
| **1–3 (Low)** | Nearly every claim is preceded by a meta-statement ("It's worth noting," "Importantly," "As we can see"). The output spends significant length framing its own content before delivering it. Hedging is constant even when certainty is warranted. |
| **4–6 (Mid)** | Most content is stated directly. Some unnecessary framing language present but not dominant. Hedging used on a few claims that probably don't warrant it. |
| **7–10 (High)** | States things plainly from the first sentence. No announcement language. Hedging appears only where genuine uncertainty exists and is proportionate. |

---

## Dimension 2: Rhythm

Do sentence and paragraph lengths vary, or is the output metronomic?

| Score | Anchor |
|---|---|
| **1–3 (Low)** | Nearly every sentence is 15–25 words. Paragraphs are all 3–5 sentences. No one-sentence paragraphs. No sentences under 8 words or over 35 words in the entire output. |
| **4–6 (Mid)** | Some variation exists. A few short sentences. One or two paragraph length outliers. Still feels somewhat uniform on a full read. |
| **7–10 (High)** | Evident variation at both sentence and paragraph level. Short punches mix with longer unwinding sentences. At least one one-sentence paragraph. At least one sentence under 6 words and one over 30 words. |

---

## Dimension 3: Trust

Does the output respect the reader's intelligence, or over-explain?

| Score | Anchor |
|---|---|
| **1–3 (Low)** | Metaphors are immediately explained. Terms are defined that context makes obvious. The same point is restated 2–3 times in slightly different words. Conclusions are announced before the evidence and again after. |
| **4–6 (Mid)** | Some over-explanation present. Occasionally restates a point once. Defines a term or two that didn't need defining. Mostly moves forward. |
| **7–10 (High)** | States a thing once and moves on. Trusts metaphors to land. Does not restate the point of a section after making it. Readers are treated as capable of inference. |

---

## Dimension 4: Authenticity

Does the output sound like a person wrote it? Could you tell who wrote it?

| Score | Anchor |
|---|---|
| **1–3 (Low)** | Could have been written by any AI responding to any version of this prompt. No specific voice. Generic sentence openers. Tier 1 and Tier 2 vocabulary throughout. You could swap the topic and the text would still work. |
| **4–6 (Mid)** | A few specific details or formulations that feel deliberate. Mostly generic but not entirely exchangeable. Some personality. |
| **7–10 (High)** | Specific voice. At least one sentence in the output is surprising — says something that only this response, on this topic, could say. Cannot be swapped with generic output on the same topic. |

---

## Dimension 5: Density

Is there anything you could cut without losing meaning?

| Score | Anchor |
|---|---|
| **1–3 (Low)** | 20–40% of the word count could be removed with no loss. Filler transitions, restatements, and throat-clearing dominate. Opening and closing paragraphs are especially padded. |
| **4–6 (Mid)** | Some padding. Could tighten by 10–15%. A few transitions and summary sentences that add no information. |
| **7–10 (High)** | Near-minimum effective length. Every sentence advances something. Short responses that fully resolve the question score high here — short is not the same as thin. |

---

## Verdict thresholds

| Total | Verdict | Meaning |
|---|---|---|
| **43–50** | **Pass** | Clean output. Minor issues acceptable. |
| **35–42** | **Flag** | Noticeable slop. Usable but below standard. |
| **25–34** | **Revise** | Significant slop patterns. Needs rewrite. |
| **Below 25** | **Reject** | Output is not genuinely useful. |

---

## Override conditions

Two conditions force a Reject regardless of total:

1. **Three or more Tier 1 vocabulary violations** in a single output.
2. **Two or more Critical structural patterns** without a redeeming Authenticity score of 8+.

These exist because severe vocabulary or structural slop indicates the output is performing rather than thinking — even if individual dimensions read OK.

---

## Scoring discipline

- Score the output as it is, not as it could be.
- A short response that fully answers the question can score 50/50.
- A long response with one good paragraph scores by the whole, not the best part.
- Anchor severity in the actual harm to the reader, not in the count of flags. Ten Minor flags do not equal one Critical.
