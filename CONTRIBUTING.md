# Contributing

## What's welcome

- New referrer interpretations (LinkedIn, YouTube, Product Hunt, Discord, Mastodon, newsletters)
- Better edge case handling (repos under 7 days old, repos with 0 external traffic, repos with 1000+ stars)
- Improved week-over-week logic
- Additional snapshot analysis (monthly trends, star velocity)
- Bug fixes where the skill gives wrong or misleading output

## How to test

1. Copy `skills/github-growth-check/SKILL.md` into your Claude skills directory
2. Open a terminal in a GitHub repo you have push access to
3. Say `check growth` to Claude
4. Verify the output against the expected format in SKILL.md Step 5

Include a before/after in every PR — what the skill said before your change and what it says after.

## PR format

- One clear problem or addition per PR
- Before/after example required (copy/paste Claude's actual output)
- If you're changing benchmark numbers, explain the source (link to data or reasoning)

## What must not change

- The "Do this next" section must always be one specific action, never a list of options
- Clone rate must always be benchmarked relative to the top referrer, not a flat baseline
- The skill must never write to, push, or modify any files in the user's repo
- Snapshot saving must be non-destructive (appends only, never overwrites)

## Good first contribution

See [issue #1](https://github.com/Rishiidev/github-growth-check/issues/1) — adding LinkedIn, YouTube, and Product Hunt referrer interpretations. Takes about 20 minutes and requires no deep knowledge.
