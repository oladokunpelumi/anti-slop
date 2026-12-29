# Formatting Patterns — Universal

Slop that lives in the markup, not the words. Applies to all output types. A response can pass every vocabulary and structural check and still read as AI because of how it's dressed.

Read negative constraint #11 before flagging: formatting is correct when the deliverable is a reference document, when the user asked for structure, or when the platform convention demands it.

---

## 1. Bold Abuse 🟡 Moderate

A bolded phrase in every sentence or every bullet. The model bolds what it considers **the key point** — of every single point. When everything is emphasized, nothing is.

**Detection:** Count sentences or bullets containing bold. If more than a third do, flag. If bold appears mid-sentence on generic phrases ("this is **especially important**"), flag regardless of density.

**Fix:** Strip bold from everything except genuinely load-bearing terms — a defined term on first use, a warning the reader will regret missing, a label in a reference table. In most prose, that means zero bold.

---

## 2. Header Abuse 🟡 Moderate

H2/H3 headers structuring a response short enough to read in one pass. A 150-word answer with three section headers. Headers whose text restates the question. Headers over single paragraphs.

**Detection:** Headers in any output under ~300 words, or any section containing only one paragraph, or more headers than the content has genuine parts.

**Fix:** Delete the headers and let the paragraphs carry the structure. Prose transitions handle a three-part answer fine.

---

## 3. The Label-Colon Tic 🟡 Moderate

"**Bottom line:**" / "**Key takeaway:**" / "**The catch:**" / "**Pro tip:**" / "**TL;DR:**" — a bolded label announcing the sentence's job before the sentence does it.

One per document is a device. More than one is the model reaching for pre-fab signposts instead of writing transitions.

**Detection:** Count bolded label-colon openers. Two or more, flag. A single "TL;DR" atop a genuinely long document is fine.

**Fix:** Delete the label. If the sentence is the bottom line, position and phrasing should make that obvious.

---

## 4. Emoji Ornamentation 🟡 Moderate

Emoji as bullet points, emoji in headers, a themed emoji per section (🚀 for launch, 💡 for ideas, ⚠️ for warnings). Decorative, not communicative.

**Not slop:** Platforms where emoji are the convention (Slack announcements, social posts) when the user's own register uses them. Severity markers in a document whose legend defines them.

**Detection:** Emoji in output the user's own messages don't use, or emoji whose removal loses zero information.

**Fix:** Delete them.

---

## 5. Table Abuse 🟢 Minor

A two-column table whose left column is labels and right column is sentences — prose wearing a grid. Tables for content with one real dimension. A "Comparison" table where every row says a variant of "yes."

**Not slop:** Genuinely tabular data — multiple items × multiple attributes, where the reader will scan and compare.

**Detection:** Ask whether the reader would ever read this table non-linearly. If it only makes sense read top-to-bottom like prose, it's prose.

**Fix:** Convert to prose or a plain list.

---

## 6. Horizontal Rule Confetti 🟢 Minor

`---` between every section of a short response. Dividers doing the job that paragraph breaks already do.

**Detection:** More than one horizontal rule in an output under ~500 words, or rules separating sections that headers already separate.

**Fix:** Delete. Keep dividers only for genuine document-level breaks in long material.

---

## Interaction with List Abuse

List Abuse (structural pattern 2) covers when list *content* should be prose. This file covers the decoration layer on top: a legitimate list can still fail here if every item opens with a bolded phrase and an emoji. Check both.
