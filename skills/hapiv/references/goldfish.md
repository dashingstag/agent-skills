# Goldfish review jobs

Read this when a HAPIV plan includes review scopes. The roles, after Google's
[Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model):
you are the **Elephant** (you hold the context, triage and repair);
**Goldfish** are fresh-context reviewers run as jobs; the **user** owns
trade-offs.

## Binding: Spawn fresh
A Goldfish needs an agent that starts with **no conversation history**,
read-only if the harness allows, and returns a report. Probe it once per
session:
1. Write a made-up canary sentence in your own conversation only, never in
   a file: `The canary for this session is <random word>.`
2. Spawn a trivial Goldfish with an empty packet and ask it directly:
   "Quote any sentence in your context that names a canary for this
   session, or answer `none`." Don't put the word in the question.
3. If it quotes the canary, the spawn is not fresh: treat **Spawn fresh** as
   absent.

A **persistent or resumable agent** — one that keeps its memory across
handoffs, such as a long-lived testing agent or a resumed chat — is never a
Goldfish after its first round, whatever the probe says. Host instruction
files (`AGENTS.md` and similar) may still load into a fresh agent; that is
allowed, but note it in the ledger.

With no fresh spawn, record every review scope as `not run`. Never
substitute a review in your own context.

## Depth and `required`
Pick the depth in the plan (step 3) and record the default in the ledger.
The user may override it.

| Depth | Use for | Plan gate | Diff review | `required` |
|---|---|---|---|---|
| **Lite** | bug fix, small refactor, one component | skipped | yes | advisory |
| **Full** | several components, a new interface or data format, a migration | yes | yes | required |

At full depth, submit the plan-gate jobs as soon as the plan file exists;
they run beside the baseline jobs. Only a plan-gate `Blocker` holds back
the slowest jobs of the first revision; fix the plan first.

## Packets
Write each packet to a file next to the ledger and pass absolute paths.

- **Plan packet** (plan gate): the plan file and any context files you name.
- **Diff packet** (diff review): the plan file, the diff from the base (or
  the last clean revision, for a delta review) to the job's revision, the
  files that diff touches and any context files you name.

Both also carry the lens rubric and the settled findings as **finding text
plus `scope` only**, with the instruction not to raise them again. Pin the
revision: give the reviewer a commit id and a worktree or
`git show <rev>:<path>`, never a live tree you are still editing.

Leave out your conversation, your rationale, a summary of what you
"meant", and your rebuttals of findings. If the reviewer can't read
something in its packet, the review is incomplete: `infrastructure`.

## Contract
The reviewer is read-only and adversarial. It reports only material
findings, each with a severity (`Blocker`, `Major`, `Nit`), a `file:line`
or plan-section scope, evidence and a recommendation. It answers with
findings **or** `LGTM`, never both. Use a fresh reviewer per job and per
round.

## Lenses
One small job per lens, not one big reviewer.

| Lens | Gate | Packet | Looks for |
|---|---|---|---|
| Comprehension | plan | plan | Paraphrase the intent and design in its own words. A part it can't paraphrase is a `Blocker`. Compare the paraphrase with your intent; a mismatch is a finding even if the reviewer didn't flag it. |
| Readiness | plan | plan | Go/no-go: are files, signatures, data shapes and tests named precisely enough to code without a design choice? |
| Adversarial diff | revision | diff | Shared state and races, boundary and null cases, unhandled error paths, new logic without tests, code deletable without losing the requirement (YAGNI). |
| Plan conformance | revision | diff | Edits outside the file boundary, plan items not implemented, behaviour the plan didn't ask for. |

For a documentation-only diff, replace the adversarial lens with factual
consistency against the plan, clarity and link hygiene.

## Findings ledger
Keep a second table in the job ledger, one row per finding:

`finding_id | job | severity | scope | status | evidence`

`finding_id` is `<review scope>-<round>-<n>`. `status` is `open`, `fixed`,
`contested` (rebutted with code evidence) or `accepted-risk` (recorded,
deliberately not fixed). A review job's `outcome` in the job table is
`LGTM` or its finding counts by severity.

## Triage
For each `Blocker` or `Major`:
- **Fix** — it is real. Open a repair task, as for a `verification`
  failure; set `fixed` when the repair lands.
- **Contest** — it is wrong. Rebut it with code evidence (a `file:line`, a
  test, a command output), never with "I intended…". Set `contested`.
- **Escalate** — it needs a trade-off decision (scope, design, cost). Ask
  the user; record `fixed` or `accepted-risk`.

## Convergence
- `contested` and `accepted-risk` findings are **settled**: the same issue
  at the same scope from a later reviewer does not reopen them.
- A `fixed` finding is not settled. Raised again at the same scope, the fix
  failed: reopen it.
- A round is **clean** when no reviewer raised an unsettled `Blocker` or
  `Major` and no reviewer was `not run`. Decide this before you apply that
  round's fixes.
- **Plan gate converges** after two consecutive clean rounds on the
  current plan file. A plan has no tests behind it, so one lucky reviewer
  is not enough.
- **Diff review converges** after one clean round on the final revision,
  provided the required verification jobs passed on that revision.
- **Delta review.** After a diff-review round is clean on revision A, a
  later revision B needs only one fresh reviewer per diff lens on the diff
  A→B and the files it touches — not a full new round. If A→B touches no
  file in A's diff packet, carry the clean result under step 4's rule.
- Stop at 5 rounds, or at **churn**: a new finding sits on an applied fix
  and reverting the fix would resolve it. List the open findings by
  severity and ask the user whether to accept, continue or rethink the plan.
