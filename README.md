# github-growth-check

A Claude Code skill that pulls GitHub's traffic API for any repo and turns the raw numbers into a short diagnostic brief — what's working, what's not, and one specific next move.

## What it checks

- **Views** — total and unique visitors over the last 14 days
- **Clones** — how many people actually installed it (strong intent signal)
- **Referrers** — where your traffic is coming from (Reddit, HN, Google, direct, etc.)
- **Popular paths** — which pages in your repo get the most hits
- **Stars** — current count, and trend if you've run the check before
- **Week-over-week trend** — growth, flat, or fading (with data lag correction)

## What makes it different

Clone rate is benchmarked **per traffic source** — not a flat "2–5% is healthy" that ignores where visitors came from:

| Source | Expected clone rate |
|---|---|
| HN / Product Hunt | 8–15% |
| Reddit | 3–8% |
| Google organic | 0.5–3% |
| github.com browse | 1–4% |

It also saves a snapshot on every run to `~/.github-growth-check/`, so you can track trends beyond GitHub's 14-day data window.

## How to use

Install this skill in Claude Code, then from any GitHub repo directory say:

```
check growth
```

or

```
github growth check
```

Claude will auto-detect the repo from your git remote, pull all the data, and give you a report ending with one specific action to take today.

## Requirements

- [Claude Code](https://claude.ai/code)
- [GitHub CLI](https://cli.github.com/) (`gh`) — authenticated with push access to the repo you want to check

## Install

Copy `SKILL.md` into your Claude skills directory:

```
~/.claude/skills/github-growth-check/SKILL.md
```

Or install via the Claude Code skill system if your setup supports it.
