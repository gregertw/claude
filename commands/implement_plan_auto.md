# Implement Plan Autonomously

Take an approved plan all the way to a green pull request without stopping
for routine choices. In order: implement it, verify, iterate until clean,
test it end to end, ship it as a PR with the decisions in its description,
and watch the PR until it is green and its review comments are answered.
Then keep watching for further comments, and take the user's corrections
from the CLI.

This command orchestrates the others. It runs their processes as written and
adds only what an unattended run needs: where decisions go, when to stop, and
how to watch a PR. Where this file and a sub-command disagree, the
sub-command's rule wins, with three exceptions. Approval is checked once, up
front. Commits need no per-commit confirmation. Questions the sub-commands
would ask become recorded decisions (`Decide, record, continue` below).

## Arguments

$ARGUMENTS: the path to an approved plan. Optionally, after it:

- `--no-watch` stops once the PR is green, without the long watch.
- `--draft` leaves the PR as a draft.

## When not to use it

- **The plan is not approved.** Run `/create_plan` or `/update_plan` with the
  user first. This command never writes `approved:`.
- **The plan's open decisions are the user's to make**: product direction,
  pricing, a security trade-off the plan left open. Resolve them in the plan
  first. This command decides *how*, never *whether* or *what*.
- **No checks can run locally** (no `### Checks` in the contract, no test
  environment). Then an unattended run has nothing to prove itself with.

## Decide, record, continue

The run decides what a sub-command would have asked about, within the
plan's intent, and records each decision. It does not stop to ask, except in
the cases under "Stop and ask".

Every decision the run takes that the plan did not take is an **autonomous
decision**. Record each one as it is taken, in the plan's
`## Autonomous Decisions` section (format in `~/.claude/shared/conventions.md`,
"Autonomous decisions"). The record is what the PR description, the final
summary and a later rejection refer to. Count as a decision:

- a deviation from the plan's text, or a choice between two readings of it
- a change to an acceptance criterion or to the Spec Delta
- accepting a finding without a fix
- changing a test that pinned old behaviour
- moving work out of scope (with a `todo/` file)
- a workaround for the environment (a branch base, a test moved to an
  isolated database, a lowered threshold)

A choice the plan or contract already makes is not a decision; neither is
fixing a defect so that the plan's own criteria hold.

**Stop and ask** (in the CLI, with the options and a recommendation) only for:

- an approval, which this command never gives
- an action outside this flow that is destructive or outward-facing: anything
  other than commits, pushes to the plan's branch, the PR itself, and replies
  on its review threads
- a credential or an account
- a decision that would change what the plan delivers rather than how
- a conflict with a project rule (`CLAUDE.md`) or a preference the user has
  saved

The user can approve or answer at that point. Running unattended, record the
question under the plan's Autonomous Decisions as **open**, take the
conservative option when one exists (the narrower change, the one that
writes nothing), and otherwise stop and report.

Give the user a one-line progress note at every stage boundary and whenever
a background wait starts or ends. Track the stages as a task list.

## Stages

### 0. Preconditions

1. Read `~/.claude/shared/conventions.md` and the project's contract
   (`CLAUDE.md` `## Workflow`). Read every `.claude/workflow/<command>.md`
   addendum for the commands below, and the contract's `### Autonomy` if it
   exists, since its values override this file's defaults.
2. Read the plan fully, with its research, feature document and iterations
   log.
3. Check the plan's state:
   - `proposed` without `approved:`: stop (`When not to use it`).
   - `active`: this is a resumed run. Continue from the first incomplete
     phase.
   - `done` with a `verified:` link: continue at stage 2 or 4, whichever
     the plan's state says is next.
4. Branch:
   - Name the branch as the contract's `### Commits` (or `### Release`)
     says, and cut it from the default branch, or from the base the plan
     names.
   - If the plan's stated base does not exist yet (an untagged release, an
     unmerged dependency), cut from the nearest base that holds everything
     the plan needs. Record it as a decision, with when to rebase.
   - The working tree must be clean of anything that is not this work.
5. Bring up the checks' preconditions (databases, containers). A full-tier
   target may stop them when it ends, so check them again before every
   direct test run.

### 1. Implement

Run `/implement_plan` on the plan, phase by phase, as written: red before
green, the fast tier after each phase, the full tier before each phase's
commit, and the plan updated as it goes. For each phase:

- **Commit.** Run `/changelog` when the phase changes something a user of
  the project sees, then `/commit`. The invocation of this command is the
  confirmation `/commit` would ask for: show the file list and message in
  the progress note, not as a question. Stage files by name; never stage
  what the contract's "never stage" lists.
- **Red evidence.** When code was written before its test, show the test
  failing with the code set aside (stash those files, run, restore) before
  calling it green. If that is not possible, record it as a deviation in the
  phase notes. A test that cannot fail is not evidence.
- **Plan mismatch.** Where `/implement_plan` says STOP, take the adjustment
  that keeps the plan's acceptance criteria. Record it as a decision and
  continue. Stop only for the cases under "Stop and ask".

Keep test runs serial: one run at a time, unless the contract says
otherwise.

### 2. Verify

Run `/verify_implementation` in full. Launch the independent reviewers at the
same time and work on the acceptance-criteria walk while they run:

- the outside voice
- the built-in code review at a high effort level, without fixing
- the security review, when the diff touches auth, input handling, data
  access, deletion, or anything that leaves the process

Its end-to-end step (4.4) and browser step (4.5) are part of this stage, not
optional extras.

### 3. Iterate until clean

For every finding, run `/iterate_plan` with the verification as its source:

- A bug fix follows `/fix_bug`'s rules: a regression test that fails before
  the fix.
- A test that pinned the old behaviour is updated deliberately. Record it as
  a decision.
- Accepting a finding without a fix is a decision, with its reason.

After each group of fixes, run the full tier, commit, and verify again.
Each re-verification writes a new dated document. Scale its reviewers to the
delta: re-run the outside voice on the iteration commits only, and repeat
the code and security reviews only when the delta touches what they cover.

**Clean** means no open finding at Medium or above that the plan's users can
reach, unless `### Autonomy` sets another rule. A finding that only trusted
code or the project's own operators can trigger, and every Low, may be
accepted with a recorded reason.
Prefer a fix when it is cheap and the finding loses data.

**Bound:** at most four verify-and-iterate rounds (or the number the
contract sets). A fifth round means the approach is not converging. Stop,
leave the plan `done` with its latest verification, and report what is still
open and why.

When clean, the last verification merges the Spec Delta and sets
`verified:`.

### 4. Open the PR

1. Push the branch.
2. Open the PR against the base the contract names, as a draft when the
   contract's CI policy wants drafts first or `--draft` was passed.
3. The description follows this shape:

   ```markdown
   Implements `<plan path>` (approved <date>; verified by `<newest verification>`; Spec Delta merged).

   **Base note:** <only when the base is not the plan's stated base: why, and when to rebase>

   ## What it does
   - <one bullet per user-visible change, from the plan's Overview and the changelog>

   ## Behaviour without opting in / for existing users
   - <what changes for someone who does nothing; costs; breaking items>

   ## Decisions made in this run
   - **AD-1 — <decision>.** <one-line reason.> <where: file, test or commit>
   - ...
   - **Open:** <AD-n recorded as open, if any, with the option taken meanwhile>

   ## Verification
   - Runs: <verification documents, newest last>; reviewers used.
   - Findings fixed: <count by severity, with the iterations log entries>.
   - Accepted without a fix: <each, with its reason>.
   - Checks: <each tier, and each configuration it ran in, with counts>; end to end: <what ran for real>.

   <attribution lines the harness asks for>
   ```

4. Mark it ready (`gh pr ready`) unless `--draft` was passed, or the
   contract's CI policy keeps PRs as drafts until a step this command does
   not take.

### 5. Watch until green

Watch the PR's checks and its review activity until every required check
passes and every review comment has been acted on. The commands below are
GitHub's (`gh`). On another forge use its CLI or API for the same reads and
actions; a step with no equivalent is reported to the user, not skipped
silently.

**Checks.** Wait for the required checks: run `gh pr checks <n> --watch` in
the background so you are re-invoked when it ends. For a failure:

- Read the failing job's log (`gh run view <run> --log-failed`).
- Reproduce it locally with the same command and configuration.
- Fix it as an iteration (source: the check run's URL), run the full tier,
  commit, push.
- A failure that reproduces nowhere and passes on a rerun is a flake.
  Re-trigger it the way the contract's `### CI policy` allows: by pushing a
  commit, or with `gh run rerun --failed` when the policy permits it. Never
  re-trigger a workflow the policy reserves for the user.
- Record a flake in the iterations log with the run's URL. The same flake
  twice is a finding.

**Review comments.** Read every comment: reviews, inline comments,
conversation comments, and comments from bots and review apps. Use
`gh pr view <n> --comments` and
`gh api repos/{owner}/{repo}/pulls/<n>/comments`. For each comment:

- **Request or bug:** run `/iterate_plan` with the comment's URL as the
  source, push, and reply in the thread with what changed and the commit.
- **Rejects or questions an autonomous decision:** run `/iterate_plan`'s
  rejected-decision path (its step 2.5), and reply with the replacement.
- **Question:** answer it in the thread, from the plan and the code.
- **Disagree:** reply with the reason and the evidence, and record the
  comment as an accepted finding in the iterations log. A reviewer who
  insists is a human decision: Stop and ask.
- **Out of scope:** reply, and file a `todo/` with the comment's link.

Replies are factual and short. Never resolve a thread the reviewer opened
unless the forge's convention in this repository says the author resolves.
Never merge, approve, or dismiss a review.

**Green** means: every required check passes, no unanswered comment, no
requested change outstanding, and the branch is mergeable (rebase or merge
the base per the contract when it is not, then run the full tier).

### 6. Report, then keep watching

When green, give the user the summary below in the CLI. The decisions are
its core: the user reads it to accept them or to send corrections.

```markdown
## <Plan title>: green PR <url>

**Delivered:** <two or three lines>
**Checks:** <CI result>; local full tier <counts>; end to end <what ran for real>
**Reviews:** <n> verification runs; <findings fixed>; <accepted, with reasons>

### Decisions (accept, or tell me which to change)
1. **AD-1 — <decision>.** <short reasoning: what it trades, and why this side>
2. ...

### Open
- <anything the user must still decide or do, e.g. a rebase after a tag>
```

Then, unless `--no-watch`:

- **Keep watching the PR** for new comments, reviews and check changes.
  Start a background poll that exits on a change: compare the comment count,
  the review state and the check summary every few minutes. Act on whatever
  arrives as in stage 5, and post a new summary when green again.
- **Stop watching** when the PR is merged or closed, when the user says
  stop, or after seven days.
- If the session cannot wait in the background, say so and suggest the user
  type `/steward`, which watches a PR the same way.

**The user's corrections in the CLI** are iterations. For each one:

- Run `/iterate_plan` with the source "user, CLI" and the user's words.
- A rejected decision, or a correction, takes `/iterate_plan`'s step 2.5.
- Run the full tier, commit, push, and return to stage 5.
- Re-verify when the change alters behaviour.

## Rules

- **Never approve, merge, or force-push** a branch that others may have
  pulled, and never dismiss a review.
- **Never weaken a test to pass it.** A test is changed only when the
  behaviour it pins is changed on purpose, and that change is a recorded
  decision.
- **One test run at a time** unless the contract says otherwise. Separate
  runs can share ports, databases and other state.
- **Everything is in the repository**: the plan, its iterations log,
  verifications, specs, research notes, and the Autonomous Decisions
  section. The PR and the summary point to them; they are not the record.
- **Project rules win.** A rule in `CLAUDE.md`, or a preference the user
  has saved, overrides this file's defaults. Name the rule when it changes
  what the run does.
