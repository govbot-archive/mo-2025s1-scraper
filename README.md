# Missouri legislature: 2025 1st Extraordinary Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's one scrape of this finished
session (2026-12-10, on Govbot's home runner). It is not the data most people want: **for the bills and text,
use [`govbot-archive/mo-2025s1`](https://github.com/govbot-archive/mo-2025s1)**, which was formatted from this scrape. Its README lists what is missing; its
[PROVENANCE.md](https://github.com/govbot-archive/mo-2025s1/blob/HEAD/PROVENANCE.md) says how the scrape was run, formatted and checked.

## What this repo is
- The scrape: one run of OpenStates' `mo` scraper, `bills`, with a local fix for the House's missing bill list,
  committed here as [`26cb24bf`](https://github.com/govbot-archive/mo-2025s1-scraper/tree/26cb24bf2b8274017aee15149d46b72a4b8eab54). The scraper's two runs in GitHub Actions (2026-12-08,
  2026-12-12) failed and saved nothing.
- It was `govbot-openstates-scrapers/mo-2025s1-scraper` until 2026-12-12, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/mo/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, plus the jurisdiction and
  its 3 organizations).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
