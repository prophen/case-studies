# Ask the Room: evidence and source notes

The narrative is in [the Ask the Room study](../content/case-studies/ask-the-room/index.mdx). The source of record is the project repository, https://github.com/prophen/ask-the-room, especially its case-study draft and evidence check (`docs/case-study/` on the branch for [ask-the-room PR #30](https://github.com/prophen/ask-the-room/pull/30)).

## Status

Approved for publication (`draft: false`, `evidenceReviewed: true`). On December 12, 2026 Nikema reviewed the local preview and approved the draft, including its claims and four images. She chose not to review more build-log findings for now, so 25 real findings stay labeled unreviewed. Approval of this account does not imply that those findings were reviewed or that the project checks were rerun.

## What was checked, December 12, 2026 (Pacific)

- **Production build log**: the public queries on `beaming-pika-848` were read signed out. They returned 35 records: 34 real findings plus one synthetic authorization fixture labeled "not a finding". Nine real findings are reviewed, there are no queued explain-more requests, and there are 11 history events. The proposed causes among the real findings are other 27 (7 reviewed), tooling-or-env 5 (1 reviewed), docs-unclear 1 (0 reviewed) and docs-outdated 1 (1 reviewed). The agent hit 29 findings and Nikema hit 5. No entry records time lost. The records were identical to `docs/build-log-snapshot.json` in the repository.
- **Upstream skills**: `convex/agent-skills` main was at commit `13849038`, the same commit installed in the project. The pagination rule (`skills/convex-create-component/SKILL.md:209–211`), the ID rule (`skills/convex-expert/SKILL.md:31`) and the patch example (`references/advanced-patterns.md:94`) were unchanged. The Convex 1.51.2 package docs and docs.convex.dev/components/authoring had the contradicting pagination and string-ID text. Nikema asked for the two stronger reports to be filed, and they were filed as [#41](https://github.com/convex/agent-skills/issues/41) and [#42](https://github.com/convex/agent-skills/issues/42).
- **Versions**: the project's `package-lock.json` has convex 1.51.2 and @convex-dev/auth 2.1.0. The other stack entries are dependencies in the same lockfile.
- **Vote burst and acceptance**: taken from `docs/issue-6-voting.md`, `docs/issue-6-vote-results.json` and `docs/issue-11-acceptance.md` in the project repository. They were not rerun.

## Images

- `hero-audience-speaker-vote.png` (0:48) and `answered-both-views.png` (0:57.5) are frames extracted with ffmpeg from the walkthrough's final local export. Its SHA-256 matches `docs/video/issue-13/validation.json`. Both frames show a dedicated production demo talk with labeled demo questions. The blue margin notes are video annotations.
- `build-log-tally.png` and `pagination-packet.png` are signed-out live screenshots of https://beaming-pika-848.convex.site/build-log, captured at 1440×1000. The pagination screenshot shows the entry with its evidence expanded under the Outdated docs filter.

None of the images contain credentials or private personal data. Nikema approved all four on December 12, 2026.

## Attribution

- Nikema confirmed on December 12, 2026 that the Codex harness in T3 Code with gpt-6-astra at medium effort implemented every issue, and that Claude Opus 5.5 did the video's design pass.
- The Convex MCP server ran as `npx -y convex@latest mcp start`, and its resolved version wasn't logged. npm shows convex 1.51.2 published 2026-12-09 and nothing newer through the build, so the study states 1.51.2 as an inference, at Nikema's direction.
