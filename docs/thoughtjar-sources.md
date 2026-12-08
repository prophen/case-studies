# Thoughtjar editorial and source notes

The case study began with the owner-supplied `CASE-STUDY-DRAFT.md`. The narrative is in [the Thoughtjar study](../content/case-studies/thoughtjar/index.mdx).

## Review scope

Reviewed the clean local repository at `/Users/nikema/.t3/projects/voice-memo`, revision `f422ab59dd00bf414eff712955032fa1832b8fa0`. Its remote is the public repository https://github.com/prophen/voice-memo. Public evidence links are pinned to the reviewed revision or the relevant change.

The evidence section has been reviewed (`evidenceReviewed: true`). The owner requested deployment after reviewing the case study, live screenshots, and both demo videos. The study is now `draft: false` with `evidenceReviewed: true`.

## Firsthand confirmations

Nikema confirmed in this conversation:

- She had a plan before signing up for Harakumo and followed its instructions to create database and storage services manually in the dashboard.
- She initially skimmed past the MCP connection because Codex was not named, despite having connected Codex to MCP servers by URL before.
- The original single-account app used a hard-coded login key stored in environment variables.
- She expanded the app to sign-in and email to experience building through MCP. She directed her coding agent to add those features using MCP; it implemented them.
- She tested recording, saving, and playback on her iPhone. Pip answered from general knowledge because its prompt was insufficiently specific.
- After the prompt was tightened, she retested Pip on her iPhone and it stayed focused on her memos. No exact questions, device model, OS version, or session date were supplied, so none are invented.

Role metadata describes product direction, agent-led implementation, and hands-on iPhone testing. Codex appears in her MCP account; the narrative does not assign every implementation change to a particular agent.

## Checks run for this review

- `npm test` in Thoughtjar: 105 tests passed across 15 files.
- `npm run edge:build`: fresh static UI and worker built; secret scans passed. Build emitted bundle-size and module-directive warnings.
- `npm run edge:test`: packaged workerd integration reported success for static assets, routes, sessions/auth, upload/process/list/search, audio ranges, drafts, reminders/email, sharing/revocation, cited Ask, digest, question upload, speech, and deletion. Providers were synthetic; no real email, account, or data was changed.
- The Pip regression test asserts instruction content, not actual model adherence. Nikema's successful retest is separate firsthand evidence.
- The November 30 real-provider audio check is a historical record reviewed in `docs/DECISIONS.md`, not a newly repeated production check.

## Source map

All paths below belong to Thoughtjar at the reviewed revision.

- `docs/DECISIONS.md`: silent six-second recording, missing sixteen-second upload, successful generated-speech diagnostic, and metadata repair decisions.
- `docs/EDGE-MIGRATION.md`: sleeping server, static UI plus edge worker, preserved resources, rollback, and integration-test boundaries.
- `docs/CHANGELOG.md`: shared-passcode to accounts/email migration and weekly jar evolution.
- `design-explorations/directions.md`: early visual critique and three proposed directions.
- `design-explorations/thoughtjar-theme-brief.md`: historical Porch Light / Night Jar design brief; proposals are not all current behavior.
- `src/server/http/live.ts`, `tests/live-route.test.ts`, commit `2b9b175`: memo-only voice instructions and regression assertion.
- `src/server/services/assistant.ts`, `tests/delight.test.ts`: exact-quote/source validation and newest-memo evidence.
- `tests/api.test.ts`, `tests/auth.test.ts`, `tests/audio-route.test.ts`: ownership, sessions, audio access, and ranges.
- `tests/conversation.test.ts`, `tests/deleted-memo.test.ts`: conversation context and deleted memo cache behavior.
- `scripts/edge/smoke.mjs`: built-worker integration against simulated providers.

## Image provenance

Fresh screenshots were taken from https://thoughtjar.app on December 8, 2026, after Nikema signed in through the shared preview browser. They replace the historical images initially selected from the repository.

| Portfolio asset | Capture | Dimensions |
| --- | --- | --- |
| `library-live.png` | Light-mode recorder, morning rewind, weekly jar shelf, and library filtered by `ThoughtJar` to the existing demo memo. Used as the cover. | 1280 × 1200 |
| `memo-detail-live.png` | Existing Demo Recording of ThoughtJar in dark mode: audio controls, summary, quote, and previously saved X post draft. | 1280 × 1240 |
| `pip-live.png` | Live typed question and answer beside the demo memo, with one supporting source card. | 1280 × 900 |

Screenshots were copied unchanged from browser captures. No DOM content was replaced and no imagery was generated. The current-week recorder is empty; the prior week's shelf shows fourteen memos. The visible search filter narrows the library to the demonstration entry without changing stored memos.

For the Pip capture, the question was: “What did I say in the memo titled Demo Recording of ThoughtJar? Only use that memo.” Pip returned: “I'm just recording a demo of ThoughtJar. This is a sample entry. Let's see what comes out of it.” Its source card showed the same quote from the demo memo. This is one observed typed response, not a live-voice or general grounding evaluation. No new recording, draft generation, sharing, email send, or deletion was performed.

The browser was left open for Nikema, who used it to sign in. The historical screenshots and brand card were removed from the portfolio assets after replacement.

## Remaining editorial work

The study has a live cover and two current product screenshots. Publication was authorized by the owner’s deployment request. No user-research, adoption, measured performance, or universal model-reliability claims are made.

## Demo videos

Nikema supplied https://youtu.be/SKtK-VdL9cM as the Pip demo. It is embedded in the Pip section using the existing privacy-enhanced YouTube component, with a direct watch link. The video was not independently reviewed: the web fetch was unavailable. No new behavioral claims or caption/transcript availability are inferred from the link. Nikema also supplied https://youtu.be/Rqa5wM2QVRs as the overall app demo. It is embedded above the workflow steps and is the frontmatter demo link. Its web fetch was also unavailable; the same review limits apply.
