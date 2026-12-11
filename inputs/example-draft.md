# Example Draft: Onboarding Emails

**Type:** Deliberately sloppy sample draft
**Purpose:** Test input for the `ai-de-slop` skill. Expected to trigger most patterns in `context/banned-patterns.md`.
**Word count:** ~85
**Slop density (expected):** High
**Source:** Written for this repo — not a real customer draft.

---

## Draft

In today's fast-paced B2B landscape, onboarding emails are a pivotal touchpoint. It's not just about welcoming new users—it's about unlocking value faster, smarter, and better.

Many teams send a lot of product tips right away, which can sometimes feel overwhelming depending on the user's goals. A thoughtful, seamless sequence can elevate activation and help customers build momentum.

At the end of the day, great onboarding meets users where they are. Agree? What's working for your team?

---

## What this sample should trigger

Use this as a checklist when testing the skill — a passing run should catch every item below.

- **Openers:** "In today's fast-paced…"
- **Banned words:** pivotal, seamless, elevate, unlocking
- **False symmetry:** "It's not just about X—it's about Y"
- **Rule-of-three padding:** "faster, smarter, and better"
- **Hedges:** "can sometimes feel overwhelming"
- **Neat moral wrap-up:** "At the end of the day…"
- **Engagement bait:** "Agree? What's working for your team?"
- **Missing proof:** no number, example, or named result anywhere

## What a good de-slop should preserve
- **The buried point:** send fewer, goal-gated emails instead of dumping every tip at once.
- **The one real observation:** teams front-load product tips and it can overwhelm users.

## Known-good reference
- **Expected output:** see `outputs/example-onboarding/` — a full diagnostic, rewrite, and changelog for this draft.
