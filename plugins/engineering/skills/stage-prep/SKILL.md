---
name: stage-prep
description: Brainstorm and lock the next stage of work together with the human, using the architect agent. Produces an approved stage target and scope written into the repo's tracker/docs before any code is planned. Use at the start of a new stage/sprint, when deciding "what should we build next", or when a stage's scope needs to be defined or split. First phase of the engineering SDLC (→ implement → test → deploy).
---

# Stage Prep — decide the next stage, with the human

You are running the **planning phase** of the engineering SDLC. Goal: end with a **stage target and scope
the human has explicitly approved**, written into the repo's own tracker — before anyone plans code. Docs
are the source of truth and come first.

**Control-gate philosophy:** the human is a first-class participant here, not a rubber stamp. This whole
phase is a collaboration with them.

## Step 0 — Project-profile discovery (cheap) → seed `profile.md`

Read the repo's guidance (`CLAUDE.md`/`AGENTS.md`/`README.md`) and locate: the design/product docs, the
stage/cycle tracker if one exists (e.g. `development-cycles/`), the current build stage, and the locked tech
stack. Read only what's relevant. If the repo has no tracker convention, plan to write the stage into a
sensible default (a `docs/` spec file) and mention that choice to the human. Don't read code from the main
checkout without confirming `git branch --show-current` and that it's current with the base; prefer
`git show <base>:<path>`.

**Seed the shared brief for the downstream phases.** Once the stage is approved (Step 3), write what you
learned here into `.engineering/<stage>/profile.md` — stack + manifest facts, build/lint/test/migrate/seed
commands, health endpoint + key routes, where docs/tracker live, the **scale/non-functional target**, the
repo's **testing strategy** (framework, layers, what's worth covering — or "none yet" if undecided), and the
path to the approved stage target — and a **"Known environment facts"** block for testers: the test
tenant/org identifier, where each credential comes from (required vs. optional, per suite), specs that can't
run against the test DB (and why), and the **deploy-freshness gate** (how to know the environment serves the
commit under test). `implement`, `test`, and `deploy` reuse this instead of each re-discovering it, so every
agent starts warm. Keep it terse and factual; date each fact.

## Step 1 — Brainstorm with the architect + human

Dispatch the **`engineering:architect`** agent (model: `opus` — this is judgment work) in **Mode A**, with:
- the profile from Step 0 (paths to the real docs/tracker),
- the current state and what was last completed,
- the human's stated intent for what's next (if any).

The architect proposes the smallest valuable next increment, surfaces the open questions **one at a time**,
and weighs cost/complexity/solo-dev timeline. Relay its questions to the human and carry answers back.
Iterate architect ↔ human until the target is clear.

**Multi-item intake (feedback lists, bug batches).** Don't present every item at once — humans lose the
thread. Interview **one item at a time** in a fixed shape: **Problem → Impact → Proposed solution → T-shirt
size → the human's call**, and lock each item before moving on. For any item that is a *correctness* problem
(wrong data, wrong numbers, a blocked flow), have an agent find the **root cause** in code/docs before
proposing a fix — a UX fix on top of an unexplained correctness bug usually treats the symptom. Treat
interaction rules as provisional until the human has seen them in a mockup; expect the mockup rounds to
change them.

**All mockups come from `engineering:ui-designer`.** Whenever an item has a visual shape, or the architect
returns a mockup request, dispatch **`engineering:ui-designer`** (model: `opus`) with a brief (page/route,
what changes, locked decisions, open parts, states), `profile.md` (seed it early if a mockup is needed
before Step 3) and the `retro.md` path. Independent mockups can be dispatched in parallel. The architect and
you never draw mockups yourselves. Relay the designer's return to the human as: the link/screenshots, the
options with its recommendation (at least three for anything not locked), its open questions, and its
**Warnings** and **Theme deviations** verbatim. Each section's sign-off (and chosen option) becomes a
locked decision in the stage file.

**Scope-too-big check:** if the architect judges the stage too large to build/review/test efficiently in one
cycle, have it propose a split (independent pieces + order). Bring the split options to the human.

## Step 2 — GATE 0: human approves the stage target & scope

Present the proposed stage target and scope to the human plainly (what's in, what's out, why this size).
**Settle every rule now, not after test.** Any rule that is "provisional, waiting on an outside answer" gets an
**interim rule from the human here**, recorded as such, so it is not a post-PASS scope addition (Stage 40 added
three rules after PASS, each costing a docs, code, review and re-test cycle). Any departure from an established
convention (e.g. a formula-set's `{param.x}` pattern) is a Gate 0 question, not a doc note. When a design lets data
authors widen a match or a rule, ask "what does a careless item or row do?" before lock.
**Do not proceed until they approve.** If they want changes, loop back to Step 1. Approval here is what
everything downstream is measured against — take it seriously.

## Step 3 — Write it into the repo (docs first)

Once approved, update the repo's docs to reflect the decision **before implementation**:
- Write/append the stage file in the tracker (or the default location from Step 0): the target, scope,
  in/out-of-scope, open decisions resolved, and an empty **Execution Log** for the build to fill in. The
  architect writes and edits docs directly (Write/Edit, docs only) but has no shell — after it returns its
  list of changed files, commit them (or dispatch a developer, `haiku`, to commit) per the repo's docs rules.
- If the design itself changed or a spec was missing, update the relevant design doc too — never leave code
  intent uncaptured in docs.

**Before locking, run these checks:**
- **Cited things exist.** Verify every file, function, and import path a task file cites actually exists
  and passes the repo's lint restricted-import rules.
- **Gates don't contradict.** Reconcile review gates against data-run/approval rules (e.g. "review before
  merge" vs. "human runs the script first").
- **Write-path audit.** For any stage introducing a frozen/derived snapshot or cached config, ask "which
  write paths consult it — the snapshot or the live value?" and lock the answer as a decision.
- **Production data operations.** For any stage with data migrations/backfills, add a section covering: who
  holds prod credentials (agents may be unable to — then the human runs scripts from a runbook), ordering
  vs. the code deploy, backup/rollback, endpoint guard, and read-only recon first. Scripts over ~100 rows
  must emit progress output and be memoized/resumable.
- **Human-run steps (runbooks) are pre-flight.** Give any runbook a **needed-by batch** column (earliest
  batch or spike that needs each step) and request each step before that batch starts, not at the stall.
  A step describing third-party UI must be checked against the real screen or marked "unverified". Name a
  token handoff path that avoids chat (the human writes it into a gitignored env file and says "done").
- **Flags.** "Is any changed UI/behaviour behind a flag that is off on Preview? If yes, enable it on Preview
  or record the untestable gap up front."
- **Mutation guard.** "Does this stage add an unauthenticated or new-prefix POST route? If so it needs an
  entry in the regression fixtures' mutation guard / allow-list, plus a unit pin."
- **Briefs and spikes.** Cite assertion text, not `file:line`. State the allowed spike-diagnostic mechanism
  up front (e.g. labelled spike-diag commits that are reverted). For redaction designs, cross-check
  existing error paths and string error carriers (e.g. a `result.message` string) before locking.
- **Cheapest faithful implementation.** For any batch whose source of truth is a signed-off static artifact
  (HTML mockup, exported design), ask the human: "can this ship as-is rather than be re-implemented as
  components?" Record the answer as a locked decision. Note any mockup behaviour coupled across regions
  (e.g. focus state driving a scene) so the batch list anticipates a client wrapper.
- **Mockup sign-off.** Every mockup (by `engineering:ui-designer`) is shown at the rendered viewport(s)
  (default 1536 × 864; all three sizes 1280 × 800 / 1536 × 864 / 1920 × 1080 when the brief or layout
  uncertainty warrants it; phone 390 × 844 only when asked), and the states that change on interaction.
  Shipped-as-is or pixel-matched means bugs ship verbatim, so the bar is the same. Any UI batch whose
  mockup isn't signed off yet is listed as a pre-flight item with its needed-by batch. **Sign-off (P1)
  requires a mockup-vs-spec diff table** — for each section, list what the mockup shows versus what the
  spec says; unresolved contradictions block sign-off until the human resolves them.
- **Source-of-truth artifacts are committed before the batch that copies them.** If an acceptance
  criterion says "byte-identical to X", X must be a committed blob (path + commit sha in the task); make
  "commit the signed-off artifacts" Batch 0's last step.

**Task format.** Ask: "are there genuinely concurrent tracks with real file-ownership conflicts?" **Yes** →
a stage folder + per-track task files with a hard-gated foundation batch. **No** (default) → a single flat
stage file with per-batch checklists. Either way keep: per-batch acceptance checklists where each AC names
the layer it's tested at (API vs. UI), a "Reviewer must check" line per batch, a deviations register, and
the locked decisions restated in the task itself (not only in the plan). Write the docs-reconciliation
batch LAST, as a synthesis pass — not up front, and as **scope only** ("reconcile `by-page.sql`/the data
model doc/the roadmap doc with whatever Batches 1-N actually built" — no pre-written spec content). A
docs-reconciliation batch written with detailed content up front goes stale the moment an earlier batch
deviates from plan, and the task file then reads as if it predates the very work it's meant to reconcile
(observed Stage 22 Batch 7); scope-only avoids that because there's nothing in it to go stale.

Keep it reconciled with reality: if the code has already moved past what an old stage file claims, fix the
doc.

**Stage file shape (token cost).** Keep the stage file's top part a **short brief (about 5 KB)**: target, scope,
batch list, decisions index, gates. Put each batch's plan, ACs and test notes in its **own file**
(`stage-N/batch-X.md`), so a developer or reviewer dispatch reads the brief plus one batch file, never a 100 KB
document. The Execution Log stays in the brief as one row per batch. Each agent dispatch is billed for every
byte it re-reads on every turn, so size is cost.

**Facts are copied, not written fresh.** Column types, filter shapes and enums come from the schema, the
existing `by-page.sql` and the code (cite the enum or file the value was checked against); runbook steps that
name a screen control are dry-run in the Test Org before they reach the human. An API batch lists the data
source and role gate for every signed-off picker or dropdown. Put a "next free decision number" line in the
stage file header.

## Step 4 — Cut the stage branch

Before cutting, list the repo's definition-of-done gates (CLAUDE.md rules: regression suite, lint, type
check, coverage script) and confirm each one's files/scripts exist on the base (`git ls-tree <base> --
<path>`). If a gate lives on another branch, tell the human before cutting and propose cutting from the
branch that has it, or merging it first.

**`master`/`main` is never edited directly — no exceptions.** From an up-to-date `master`, create and check
out `release/<stage>` (e.g. `release/stage-2`) — this is the branch `implement` will build on for the whole
stage. If a branch with that name already exists (resuming a stage), check it out instead of recreating it.
Tell the human which branch you cut. See `engineering:implement`'s branching-discipline section for the full
strategy (`release/<stage>` → `feature/<description>` → merge; `hotfix/<description>` is the separate path
for bugs in already-shipped `master` code, not part of this flow).

## Step 5 — Self-check: what would make this phase run smoother?

Before handing off, take a quick pass over how this run of stage-prep actually went — did the architect ↔
human loop stall or go in circles, was Step 0's discovery missing something `profile.md` should have
captured, did the human have to correct course more than once. This is a cheap check, not an audit — a few
bullet points, or "ran clean, nothing to flag" if it did.

If something real surfaces, propose a **concrete fix** — usually a specific edit to this skill's or the
architect's instructions in this plugin. Present the finding + proposed fix to the human; **don't edit the
plugin files yourself** — that's a change to the SDLC machinery itself, the human's call.

## Step 6 — Hand off

Tell the human the stage is locked, where it's written, and which branch (`release/<stage>`) it lives on,
and that the next phase is **`engineering:implement`**. Do not start implementing from this skill.
