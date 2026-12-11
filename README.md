# ai-de-slop-skill
Claude skill that strips generic AI slop and rewrites drafts to sound natural and opinionated.
# AI De-Slop Skill (Claude)

Run a multi-step editing pass on AI-assisted drafts to strip generic AI slop, tighten structure, and bring back a clear point of view.

## What you get
- **Diagnostic** — the buried point, the hedges, 5–8 quoted slop patterns, and missing proof.
- **Rewrite** — the de-slopped draft, with `[ADD EXAMPLE]` tags where proof is missing and a list of placeholders to resolve.
- **Changelog** — every cut and rewrite tied to a pattern, grouped by pass, plus what was flagged to the author.
- **Three passes** — diagnose → strip and sharpen → read-aloud polish.
- **Opinions preserved** — sharpens what you meant instead of swapping in a safer take.
- **No invented proof** — missing evidence is marked, never fabricated.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/brand-voice.md` and `context/banned-patterns.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `AI De-Slop`.
2. Open `.claude/skills/ai-de-slop/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/brand-voice.md`
   - `context/banned-patterns.md`
   - All 3 files inside `.claude/skills/ai-de-slop/templates/`
4. Start a chat in that project and paste a rough draft (or test with `inputs/example-draft.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the templates into a normal chat along with your draft — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/ai-de-slop-skill.git
   cd ai-de-slop-skill
