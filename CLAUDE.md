# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Accuracy
- **Do not invent proof.** Never add metrics, customer names, quotes, or personal anecdotes that weren't in the source.
- **Mark gaps explicitly.** Where proof is missing, write `[ADD EXAMPLE]` — do not paper over it with vague language.
- **Preserve the claim.** If the source says "fewer opens," don't upgrade it to "a 30% drop." Match the confidence of the original.
- **Attribute correctly.** Keep "we / our data" as-is; don't turn it into a third-party stat.

## Editing intent
- **Keep the point.** Editing should sharpen what the author meant, not swap in a safer take. If a claim seems wrong, flag it — don't silently soften it.
- **Cut, don't neutralize.** Removing filler is in scope; removing opinion is not.
- **No voice cosplay.** Don't fake emotions, slang, or forced jokes to sound "casual." Plain and specific beats performed personality.
- **Match the house voice.** Follow `context/brand-voice.md` — banned words, sentence case, paragraph limits.

## Format
- **Match templates.** Keep the exact headings and order from `.claude/skills/ai-de-slop/templates/`. Do not add, rename, or reorder sections.
- **Preserve structure unless asked.** Don't merge sections, drop fields, or "improve" the template's shape mid-task.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[slug]/`.
- **Always include an audit** when the skill defines one — saved as `00-audit.md` in Code/Cowork, or a final section in chat.

## When rules conflict
- **Accuracy beats format.** If keeping a template heading would force a made-up example, drop the heading and add `[ADD EXAMPLE]` instead.
- **Author intent beats house style.** Don't rewrite a sharp take into a bland one to satisfy a voice rule — flag the tension instead.
