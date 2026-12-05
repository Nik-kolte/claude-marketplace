---
name: test
description: Verify a built stage by running the tester agent against the real app, producing one batched severity-ranked bug report and gating on the human's sign-off. Clean → advance to deploy; bugs → human signs off the report, then it loops back into implement for fixes and re-tests. Third phase of the engineering SDLC. Use after implement is review-clean, before deploying.
---

# Test — catch everything before shipping

You run the **verification phase**. One tester exercises the real software, finds **all** the issues in one
pass, and you gate on the human before anything advances to deploy. The whole point is to catch bugs before
they reach production — cheaply and completely.

**Preview/staging deployments are a standing-approved testing target**, on the same footing as localhost —
no need to ask before deploying to or testing against preview each time. This is distinct from
**production**, which is never a testing target and always needs its own explicit human approval to deploy
to at all (see `engineering:deploy`'s GATE E — a hard rule, no exceptions).

## Step 0 — Orient

Reuse the stage's **`profile.md`** and **`worklog.md`** from the `implement` working dir (e.g.
`.engineering/<stage>/`) — the app's run/exercise commands, health endpoint, and key routes are already
captured there. You (the orchestrator) read the whole worklog to route; hand the tester only `profile.md` +
the `worklog.md` **Status block** (what was built, its current pointer) — not an instruction to read the full
entry log, which has been accumulating since implement started and only grows further across fix rounds.
Read the Status block's **Open gates** line first and list each gate as pass/fail/carried in the report.
Don't re-run project-profile discovery yourself; the tester reads that shared context. If the working dir or
`profile.md` is missing (check on disk — don't assume), have the tester create it as its first step. Read the approved stage
target so the tester
checks against **intended behavior**, not just crashes. Reuse `retro.md` from the same working dir too — it
carries over from `implement`; keep appending to it, don't start a fresh one.

## Step 1 — Run the tester (one complete pass)

Dispatch **`engineering:tester`** (model: `sonnet`) with `profile.md`, the `worklog.md` Status block, and the
stage target, instructing it to **spot every issue in a single pass** and write ONE severity-ranked bug report
itself to a durable path in the working dir (e.g. `bugs-N.md`) plus a thin worklog entry, covering:
- build + lint clean,
- health endpoint returns a real dependency check,
- key APIs for this stage: status, shape, and **data correctness** (right rows/values, not just 200),
- **data integrity & tenancy isolation** (query the DB directly; confirm one tenant can't see another's
  data where applicable),
- **codify those black-box checks as committed automated tests** (per the repo's testing strategy) so they
  persist as the regression suite — plus a manual/exploratory pass **only for surfaces the diff touched
  (or that depend on touched code) and no committed test covers** (never a blanket walk of untouched areas),
- UI flows **only if** there's real UI worth testing (recommend the Playwright upgrade in the report when
  the product reaches that point — don't stand it up prematurely).

Give it the stage's changed-file list (the diff against the base) and instruct it: **manual validation is
scoped to that diff.** Skip manual or exploratory checks for anything the stage did not touch or depend on,
and for anything a passing committed test already proves; every manual check it does run is justified in the
report by the touched code it covers. Ad-hoc specs stay out of the regression tree.

Instruct it too: **a suite that merely loads (`--list`) is not verified** — run one real probe through the
shared helper first; split or fail-fast serial describe chains so one failure can't hide the rest; re-run
failures at a single worker before triaging if parallel runs may rate-limit auth; run a long suite in the
background and poll for the final result line on the second-pass run id (never in the foreground, never
matching on "cleanup"); and list any specs
skipped for missing credentials explicitly in the report.

The tester returns **PASS** or **FAIL** with the report path.

**Regression scope policy.** The **full suite runs once**, in round 1 on the stable test environment. Every
later round (after fix rounds) is **scoped**: the failing specs, the specs mapped to the fix's changed files
(the repo's affected-spec runner), and any spec the fix round's brief names. Never re-run the full suite
because a fix landed. Never enable `DEBUG=pw:api` (it prints secret headers into the transcript).

## Step 2 — GATE D: human sign-off

- **PASS (clean):** present the result; the human signs off to advance to **`engineering:deploy`**. At the
  first PASS, ask "freeze scope now?" — additions after PASS each cost another test round.
- **PASS with carried items:** when the tester reports environment-only failures that are demonstrably
  pre-existing (not caused by this change — e.g. failing on a different branch or environment before the
  change landed), they may be carried unchanged. List each carried item explicitly with the evidence that it
  predates the change. Present this to the human as "PASS with N carried items — human decides acceptance"
  rather than a plain PASS; the human decides whether the carry is acceptable before advancing to deploy.
- **FAIL (bugs found):** present the batched bug report. **The human signs off the bug report before any fix
  work begins** — you approve each batch, then it goes to the developer. (This is deliberate: the human
  stays in control of what gets fixed and how.)
- Before relaying any "blocked pending <credential/env/access>" to the human, check it against the suite's
  own required-env list (README/config) and the failing output. A tester's "blocked" is a hypothesis; if the
  spec marks the variable optional, it isn't a blocker. Relay the evidence, not the claim. Hold your own
  briefs to the same bar: verify any account/credential role you name against the env file or user list first.
- **Attribute agent claims clearly.** When presenting results to the human (e.g. "the suite is passing"),
  name the source — "per the tester, `bugs-N.md`" — and match any task notification the human receives to
  the agent run id (tester dispatch N, run id R) that produced it. Do not present a tester's claim as
  verified until you have read the report yourself.

## Step 3 — Fix loop (bugs → back into implement)

For a signed-off bug batch, re-enter **`engineering:implement`** (Step 4 dev↔reviewer loop) with `bugs-N.md`
as the work item — the same `profile.md` + `worklog.md` carry over, so the developer resumes warm instead of
re-orienting. "Resumes warm" means via the **Status block** (updated to point at `bugs-N.md`) plus that
artifact itself — not by rereading the full accumulated history from every prior round of this stage. Same
escalation ladder (architect for stalls, human at GATE C for real design decisions). The fix-round commit
also updates the stage file's open-follow-ups list (items it resolved). When the fixes are
review-clean, **return here and re-run the tester** (Step 1) to confirm the batch is resolved and nothing
regressed.

**Before Step 4 (hand-off), ask the human once:** "Run the full regression again before deploy, yes or no?"
List the files changed since the last full run and the specs that were run scoped. Default recommendation: no,
unless the fix rounds touched shared code (auth, tenancy, totals, the engine) or more than a handful of files.
Record the answer in the stage file; if the human says no, record the carried verification gap.

Repeat test → sign-off → fix → re-test until the tester returns PASS and the human signs off to proceed.

## Step 4 — Hand off & grow the regression checklist

On a signed-off PASS:
- Update the stage's Execution Log with the test outcome.
- **Grow the durable regression coverage.** Preferably the stage's key conditions were already committed as
  **automated tests** (the tester's integration/e2e tests) — those *are* the regression suite. For anything
  not worth automating, append a terse runnable check to the committed `regression-checklist.md` (or a
  section of the stage tracker) — both live in the repo's committed docs/tests, **never** the ephemeral
  `.engineering/` dir. A clean PASS is exactly when you *know* the condition holds, so this is where coverage
  grows — roughly one condition per stage.
- Tell the human the next phase is **`engineering:deploy`**.

Growing coverage here (not at deploy) means `engineering:regression` later just **runs the suite** — it never
re-derives the cases, and a stage that isn't deployed still contributes its coverage.

## Step 5 — Self-check: what would make this phase run smoother?

Before handing off, take a quick pass over how this run of test actually went — how many test↔fix↔re-test
rounds it took, whether the tester found something that should have been caught back in `implement`, whether
a fix round used the right branch (`feature/<description>` off `release/<stage>`, not a `hotfix`). This is a
cheap check, not an audit — a few bullet points, or "ran clean, nothing to flag" if it did. **Append these
bullets to `retro.md`** (role: orchestrator), same as `implement`'s Step 8 — this closes out the stage's
retrospective board so it's ready to summarize whenever the human asks.

If something real surfaces, propose a **concrete fix** — usually a specific edit to this skill's, the
tester's, or the developer's instructions in this plugin (e.g. "the same class of bug slipped through twice —
add it to the tester's standard checklist" or "the fix loop kept missing regressions — tighten Step 3's
re-test scope"). Present the finding + proposed fix to the human; **don't edit the plugin files yourself** —
that's a change to the SDLC machinery itself, the human's call.
