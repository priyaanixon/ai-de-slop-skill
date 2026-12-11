---
name: ai-de-slop
description: Run a multi-step editing pass that strips generic AI slop and rewrites drafts to sound natural and opinionated.
---

# AI De-Slop Editing Pass

## Step 1: Load voice rules
1. Read `context/brand-voice.md` and `context/banned-patterns.md` if available. If either is missing, proceed but flag it in the changelog.
2. Read the draft once without rewriting. Identify and record:
   - **The argument:** what the draft is actually claiming, in one sentence.
   - **The hedges:** every place it takes both sides or softens a claim.
   - **The proof gaps:** every claim that needs an example or number and doesn't have one.
   - **The core:** the one paragraph that carries the point — protect it.

## Step 2: Pass 1 — Diagnose (`templates/diagnostic.md`)
Flag the top 5–8 habits making the draft read like AI slop. For each, quote the draft verbatim and name the pattern.

Patterns to check:
- **Throat-clearing intros:** "In today's fast-paced world…"
- **Padded transitions:** "Moreover," "That said," "It's worth noting"
- **False symmetry:** "not just X, but Y" / "It's not about X, it's about Y"
- **Vague nouns:** "solutions," "insights," "value," "leverage"
- **Fence-sitting:** "both approaches have merit"
- **Forced tricolons:** three-item lists where two or four would do
- **Empty intensifiers:** "truly," "incredibly," "genuinely"

Do not diagnose more than 8 — past that, the rewrite becomes a different draft.

## Step 3: Pass 2 — Strip and sharpen
1. **Cut the warm-up.** Start with the claim, friction, or observation. Delete the first paragraph if it only clears its throat.
2. **Replace abstractions.** Swap abstract labels for plain verbs and concrete objects ("use" not "leverage," "cut time" not "drive efficiency").
3. **Force a stance.** Where the draft hedges, pick the side the author was leaning toward. Name the main trade-off or exception so the stance stays honest — a forced stance with no caveat is just a different kind of slop.
4. **Vary sentence length.** Break stacked three-item lists. Mix short with medium; avoid four long sentences in a row.
5. **Mark missing proof.** Insert `[ADD EXAMPLE]` where a claim needs evidence. Do not invent one.
6. **Protect the core.** Leave the paragraph identified in Step 1 largely intact — sharpen it, don't rewrite it.

## Step 4: Pass 3 — Read-aloud polish (`templates/rewrite.md` + `templates/changelog.md`)
1. Check every line against `context/banned-patterns.md`. List any pattern that appeared and was cut.
2. Read for rhythm: any sentence that trips when read aloud gets split or shortened.
3. Keep length within ±15% of the original unless the draft is pure padding — if you cut more than 20%, say why in the changelog.
4. Log every change in `templates/changelog.md` with **what changed and why** — one line per change, grouped by pass.

## Step 5: Output
- **In Claude web / Projects:** Return diagnostic, final rewrite, and changelog in one reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-diagnostic.md`
  - `02-rewrite.md`
  - `03-changelog.md`

## Rules
- **Never invent proof.** Mark gaps with `[ADD EXAMPLE]`.
- **Keep the point.** Sharpen what the author meant; don't swap in a safer take.
- **No voice cosplay.** Plain and specific beats performed personality.
- **Flag, don't silently soften.** If a claim seems wrong, note it in the changelog rather than quietly removing it.
