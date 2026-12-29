# Instructions Patterns — `INSTRUCTIONS` only

Apply only to how-to guides, step-by-step procedures, tutorials.

---

## 1. Phantom Step 1 🟡 Moderate

"Step 1: Understand the problem." / "Step 1: Familiarize yourself with the interface." / "Step 1: Make sure you have the right tools."

These add nothing. Real instructions start with the first **action** the user takes.

**Detection:** Any step that is cognitive preparation rather than a concrete action.

**Fix:** Move prerequisites to a "Before you start" callout. Step 1 should be something the user does.

---

## 2. Safety Hedge Stacking 🟡 Moderate

A cluster of disclaimers before a low-risk action: "Please note that results may vary. Be sure to back up your data first. Consult a professional if needed." Before a config change. Before a three-line code edit.

**Not slop:** Disclaimers that match the action's actual risk. "Back up your database before this migration" is correct. See `negative-constraints.md` #6.

**Detection:** Compare the disclaimer count to the actual blast radius of the action. If the action is reversible and local, one disclaimer max.

**Fix:** Cut disclaimers that aren't proportional to risk. Keep the ones that are.

---

## 3. Fractured Steps 🟡 Moderate

A single continuous action broken into 4–5 "steps" that are really one sentence carved up. The step count inflates to look thorough.

**Example:**

> Step 1: Open the menu.
> Step 2: Click on Settings.
> Step 3: Scroll to the bottom.
> Step 4: Find the Save button.
> Step 5: Click Save.

This is one step: "Open the Settings menu and click Save."

**Detection:** If three consecutive steps could be collapsed into one sentence without losing information, flag.

**Fix:** Collapse. Use sub-bullets only when the sub-actions genuinely diverge.

---

## 4. The Confirmation Sandwich 🟢 Minor

Ending every step with: "You have now completed X. You are ready to proceed to Y."

The reader knows what they just did. The heading and the action told them.

**Detection:** Closing sentences that restate what the step just said rather than advancing to new information.

**Fix:** Cut the confirmations. Move to the next step.

---

## 5. Symmetric Step Count 🟢 Minor

Exactly 5 steps. Exactly 3 tips. Exactly 4 warnings. Real procedures have as many steps as the task requires.

**Detection:** Suspiciously round numbers. Especially 3, 5, or 7.

**Fix:** Let the task decide the count. If a task is 4 steps, don't pad it to 5. If it's 9, don't trim it to 7.

---

## 6. The Preamble That Restates the Title 🟢 Minor

Title: "How to Set Up SSH Keys"
Opening line: "In this guide, we'll walk through how to set up SSH keys."

The opening adds zero information. The reader saw the title.

**Fix:** Open with the actual content — what they need before starting, or the first action.

---

## 7. The "Why This Matters" Padding 🟡 Moderate

A 200-word section explaining why the user should care, before the actual instructions. The user already decided to read this — they care.

**Not slop:** A one-line note when context genuinely changes how the steps should be approached. "Note: this procedure permanently deletes data."

**Fix:** Cut to one line, or move to a brief intro that doesn't pad.

---

## 8. Vague Verb Clusters 🟡 Moderate

"Make sure to," "be sure to," "ensure that," "verify that you" — repeated across steps.

These soften imperatives that should be direct.

| Slop | Fix |
|---|---|
| "Be sure to save your work" | "Save your work" |
| "Make sure to check the box" | "Check the box" |
| "Ensure that the file is named correctly" | "Name the file `config.json`" |

**Fix:** Direct imperatives. Specifics over softeners.
