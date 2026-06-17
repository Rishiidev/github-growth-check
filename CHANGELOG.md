# Changelog

All notable changes documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## [1.0.0] — 2026-06-17

### Added
- Fetch views, clones, referrers, popular paths, and star count in a single run
- Clone rate benchmarked per traffic source (HN vs Reddit vs Google vs github.com vs Twitter)
- Data lag correction — excludes last 2 days from week-over-week to avoid false "declining" reads
- Snapshot saving to `~/.github-growth-check/` for history beyond GitHub's 14-day window
- Repo context awareness — age, star tier, and language used to set appropriate benchmarks
- Edge case handling: sparse data, zero clones, all-github.com traffic, clone rate above 20%
- One specific next action at the end of every report — not generic advice, based on actual numbers
