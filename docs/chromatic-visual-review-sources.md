# Chromatic visual review: evidence and source notes

The narrative is in [the Chromatic study](../content/case-studies/chromatic-visual-review/index.mdx). This file records what was checked, when, and against which source, so the study's evidence links point somewhere a reader can open.

## Review scope

- **Hire Nikema** is a public repository: https://github.com/prophen/hire-nikema. Links to it are pinned to commits.
- **Impossible Hires** is a private repository. Its pull requests, workflow runs and `docs/chromatic.md` were read directly by the reviewer with owner access, and the findings are summarized below. Commit SHAs are given so the owner can recheck them.
- **Chromatic** results were read through the Chromatic API as the project owner. Build pages require Chromatic access. Build and snapshot counts are recorded here.
- All checks were run on December 8, 2026 (Pacific). Times below are UTC unless noted.

The owner approved the study for publication on December 9, 2026, first in the homepage order. It is now `draft: false` with `evidenceReviewed: true`.

## Impossible Hires PR #109

Chromatic visual capture suite and CI, merged November 27, 2026 (merge commit `e1e6f2f`, head `2a44e8c`).

- GitHub reports 22 of 22 checks passed on the PR.
- Chromatic build 7 (branch `codex/add-chromatic`): 19 tests, 19 accepted by the owner.
- Chromatic build 8 (commit `2a44e8c`, the merged head): 19 tests, 19 passed unchanged.
- Files changed include `.github/workflows/chromatic.yml`, `chromatic-tests/landing.spec.ts`, `playwright.chromatic.config.ts`, `scripts/check-chromatic-archives.mjs` and `docs/chromatic.md`.

## Review corrections

- **Build 4:** 9 tests. All 6 form snapshots (talent and employer forms at 1440, 390 and 320 pixels) were denied by the owner; the 3 landing snapshots were accepted. The denied 390-pixel talent form is the "denied modal replay" image in the study.
- **Build 5:** 9 tests, left pending. The project notes record that owner review found the single viewport image omitted fields below the fold. The fix added overlapping scroll captures.
- **Build 6:** 19 tests, left pending. The project notes record that owner review found a narrow mobile form under a `w1440h1000` label. The fix gave each viewport its own story and added the pre-upload archive check.
- **Build 7:** 19 of 19 accepted, as above. The accepted 390-pixel talent form frames are the "accepted form scroll" image in the study.
- **Source-reported only:** the project notes state that a deliberately corrupted desktop story pointing at the mobile viewport was rejected by the archive check. That test was not repeated for this review.

## Baseline ancestry recovery

- After the squash merges of #109 and #111, Chromatic build 14 (a documentation-only branch) reported 19 of 19 tests pending, re-requesting every baseline.
- PR #112 restored the accepted commit as an ancestor. Its merge commit `3660a6a` has two parents (a normal merge, not a squash). Merged November 27, 2026.
- After the squash merge of #140, Chromatic build 67 reported 3 of 19 tests pending and 16 passed.
- PR #141 restored the accepted ancestry. Its merge commit `a4590e4` has two parents. Merged December 2, 2026.

## Verification timeout

- Chromatic builds 109 and 112 (commit `bd0fb1d`) were created on December 5, 2026 UTC (December 4 Pacific). The project notes record CLI exit 220 (`VERIFICATION_TIMEOUT`) after three minutes. In Chromatic, both builds later show 19 tests and status PASSED, which fits a CLI-side wait limit rather than a failed comparison.
- The fix, commit `e6f1358` ("ci: allow bounded longer Chromatic verification"), is on main. It sets `STORYBOOK_VERIFY_TIMEOUT` to 600000 ms and keeps `exitZeroOnChanges: false`.
- The workflow run on `e6f1358` itself succeeded (GitHub Actions run 47465787566).
- From that run through December 8, 2026: 29 successful Chromatic workflow runs, 1 cancelled, 0 failed.

## Hire Nikema setup

All four commits are on `main` in the public repository:

- [`7c0b79d`](https://github.com/prophen/hire-nikema/commit/7c0b79d84c91f7772a40cd15d0079a6e31413f2f), November 19: Vitest story tests and Chromatic project config.
- [`a3f6e9a`](https://github.com/prophen/hire-nikema/commit/a3f6e9a2ecb09b8532816e4168759610b5cb5d88), November 21: CI workflow with type check, tests and Chromatic.
- [`6865106`](https://github.com/prophen/hire-nikema/commit/68651063b928aa99af3f5d850ca772d57f498e0c), November 21: pinned action SHAs, read-only token, Chromatic skipped for fork pull requests.
- [`86f7a0b`](https://github.com/prophen/hire-nikema/commit/86f7a0bbf766abdfd5dcfb5f090f3441199affd8), November 21: `frozen` prop that holds the game still for stable snapshots.

## Twilio stories in visual review

- Chromatic build 75 (main, November 25, 2026): 25 stories, none of them company stories.
- `src/components/Twilio.stories.tsx` reached main with PR #26, merge commit [`6503af0`](https://github.com/prophen/hire-nikema/commit/6503af0acd4149c44216beb414f5d81301c1b2f9), December 9, 2026 UTC.
- Chromatic build 77 (commit `6503af0`): 33 stories and 43 snapshots, including 15 Twilio snapshots at 1280 and 390 pixels. All 43 accepted by the owner.
- The branded-pages rule in Hire Nikema's `AGENTS.md` was uncommitted at the time of this review.

## Screenshots

Every image in the study is a Chromatic capture downloaded through the API, cropped or placed side by side but not otherwise edited:

- Cover and frozen game: Hire Nikema build 75, Hero and GameConsole Default stories.
- Denied modal replay: Impossible Hires build 4, talent draft form at 390 pixels, cropped from a 780 × 21,350 capture.
- Accepted form scroll: Impossible Hires build 7, talent draft form at 390 pixels, form top, continuation and bottom.
- Twilio hero and chat: Hire Nikema build 77, Twilio Hero Desktop and Chat stories at 1280 pixels.

## Firsthand confirmations

Nikema confirmed in this conversation, December 8, 2026:

- She often reviewed visual changes on her phone.
- Implementation was agent-led: she directed coding agents and reviewed the results.
- She noticed the Twilio page didn't show up in her Chromatic reviews and asked the agent about it. The agent found what was missing from the `body` tag: the page's theme is applied through `body[data-theme]`, which the stories weren't setting.

No dates, devices or review sessions beyond these were supplied, so none are invented.
