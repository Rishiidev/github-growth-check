---
name: github-growth-check
description: Fetch and analyze GitHub repo traffic data — views, clones, referrers, stars, popular paths — and turn it into a diagnostic growth brief with one clear next action. Trigger immediately when the user says "check growth", "growth check", "github growth check", "how is my repo doing", "check my github traffic", "check my stars", "how many people are visiting my repo", "where is my traffic coming from", "is my repo growing", or any variation asking about GitHub repo performance, visitors, clones, referrers, or growth momentum.
---

# GitHub Growth Check

Pull GitHub's traffic API for the current repo, combine it with saved history if available, and produce a short diagnostic brief — what the numbers actually mean and one specific next move.

---

## Step 1: Resolve the repo

Use `gh` to detect the current repo (handles all git URL formats):

```bash
gh repo view --json nameWithOwner -q .nameWithOwner 2>/dev/null
```

If that fails (not a GitHub repo, not authenticated), ask: "Which GitHub repo? (e.g. `username/repo-name`)"

---

## Step 2: Fetch all data

Run these in parallel — substitute `$REPO` with the `owner/repo` value:

```bash
gh api repos/$REPO/traffic/views
gh api repos/$REPO/traffic/clones
gh api repos/$REPO/traffic/referrers
gh api repos/$REPO/traffic/popular/paths
gh api repos/$REPO --jq '{stars: .stargazers_count, created_at: .created_at, language: .language, topics: .topics, private: .private}'
```

**If any call returns 403:** The traffic API requires push access. Tell the user: "Traffic data requires push/write access to this repo. Run `gh auth status` to confirm you're authenticated as a collaborator."

**If the repo is private:** Note it — private repos still have traffic data, but it won't include organic discovery, so referrer and path data will be sparse by nature.

---

## Step 3: Save a snapshot (for history beyond 14 days)

Before analyzing, save today's raw data:

```bash
mkdir -p ~/.github-growth-check/$REPO
```

Write a JSON snapshot to `~/.github-growth-check/$REPO/YYYY-MM-DD.json`:

```json
{
  "date": "2024-01-15",
  "views": { "count": 342, "uniques": 89 },
  "clones": { "count": 18, "uniques": 11 },
  "stars": 47,
  "top_referrers": [...],
  "top_paths": [...]
}
```

Then check if older snapshots exist:

```bash
ls ~/.github-growth-check/$REPO/ 2>/dev/null | sort
```

If prior snapshots exist, load them for trend analysis beyond GitHub's 14-day window.

---

## Step 4: Analyze — work through each dimension

### 4a. Repo context (set your benchmarks first)

Before interpreting numbers, establish context:

- **Age**: days since `created_at`. Under 14 days = brand new, benchmarks don't apply yet. 14–90 days = early growth phase. 90+ days = settled baseline.
- **Star count**: under 10 = pre-discovery. 10–100 = early adopters. 100–1k = growing. 1k+ = established.
- **Language/topics**: shapes what "normal" looks like (a Python ML library gets different organic discovery than a Rust CLI tool).

### 4b. Traffic scale

- Total views (14-day window) — under 50: early stage. 50–500: meaningful signal. 500+: real traction.
- Views-per-unique = total views ÷ unique visitors. Below 1.5: mostly single-page bounces. Above 3: people are exploring the repo.

### 4c. Clone conversion rate — adjusted by traffic source

Clone rate = total clones ÷ total views × 100.

Interpret it relative to the top traffic source, not a flat benchmark:

| Top referrer type | Expected clone rate | Below this = concern |
|---|---|---|
| HN / Product Hunt / direct launch | 8–15% | Under 5% |
| Reddit (relevant subreddit) | 3–8% | Under 2% |
| Google organic | 0.5–3% | Under 0.5% |
| github.com (browse/search) | 1–4% | Under 1% |
| Twitter/X | 1–3% | Under 1% |

If top traffic is a mix, use 2–5% as a general baseline but caveat it.

### 4d. Referrer analysis — weighted by volume

Sort referrers by count. Focus on top 1–2 by volume. Ignore sources under 5 views — they're noise.

**Interpretation by source:**
- `github.com` — people finding you via GitHub search, trending, or explore. Action: improve repo topics and sharpen the one-line description.
- `google.com` / `bing.com` — organic search is working. Action: write a blog post targeting the exact search terms bringing people in.
- `reddit.com` — a post is driving traffic. Check if the full subreddit URL is in the data. Action: engage the comments, or plan a follow-up post.
- `news.ycombinator.com` — HN traffic. High intent, technical audience. Action: make sure your README has a clear "how it works" section — HN readers want to understand the mechanism.
- `t.co` / `twitter.com` — tweet traffic, usually spike-and-fade. Action: find the tweet, reply or quote-tweet to extend the tail.
- `direct` (no referrer) — someone is sharing your link privately (Slack, Discord, email, DM). Action: DM a recent stargazer and ask how they found you.
- Unknown domain — a blog, newsletter, or forum linked to you. Worth noting.

### 4e. Hot paths

Which pages in the repo are getting views:

- `/` or README top: it's your landing page — optimize the headline, make the install path obvious.
- `/releases` or `/releases/tag/...` top: release notes are a discovery channel. Add a CTA at the top of each release.
- A specific file (`/blob/main/...`) top: someone linked to that file. Understand why — it might deserve more prominence.
- Multiple paths with balanced views: people are exploring. Strong interest signal.

### 4f. Week-over-week trend

**Important:** GitHub's traffic API has a 1–2 day reporting delay. The most recent 2 days are always undercounted. Exclude them to avoid false "declining" signals.

Compare days 1–7 vs days 8–12 (not 8–14):

- Up 20%+: organic growth happening. Find what changed — new referrer, new post, GitHub trending.
- Flat (±10%): baseline established. Needs a new distribution push.
- Down 20%+: launch spike faded. Normal. Plan next distribution event.

If historical snapshots exist: compare current star count and clone totals against previous snapshots for a longer-horizon view.

---

## Step 5: Output

Adapt the output to what's actually interesting — omit sections that are empty or meaningless. Lead with the signal, not the structure.

```
## GitHub Growth Check — owner/repo
[date range] · [repo age] · [language if notable]

**Numbers**
Views: X total / Y unique (Z views per visitor)
Clones: A total / B unique — C% clone rate ([below / on par / strong] for [top source] traffic)
Stars: D ★
[If history available: +N stars since last check on DATE]

**Traffic sources**  (top 2–3 by volume only, skip if under 5 views)
source — N views — [one-line diagnosis]
source — N views — [one-line diagnosis]

**Hot pages**  (only if distribution is interesting)
/path — N views
/path — N views

**Trend**
Week 1: X views → Week 2: Y views (+Z% / flat / -Z%)
[If historical data available: longer trend line]

**What this means**
[2–3 sentences. Specific to this repo's actual numbers. Point out the most interesting signal.]

**Do this next**
[One action. Specific enough to start today. Name the subreddit, the outreach move, the exact page to fix. No hedging.]
```

---

## Edge cases

**Under 10 views total:** Tell the user the data window is too small to diagnose. Give a distribution checklist instead: "Have you posted to relevant subreddits? HN Show HN? Your language's Discord? A newsletter in this space?"

**Zero clones despite views:** Almost always a README problem — unclear value prop, missing install instructions, or the tool looks unmaintained. Say this directly.

**All traffic from github.com, no external referrers:** The repo hasn't been distributed yet. Only getting internal GitHub discovery. Recommend one external distribution action based on the repo's language/topic.

**Clone rate above 20%:** Traffic is very targeted — someone shared a direct link to their team or community. Good signal. Find that channel and get more of it.
