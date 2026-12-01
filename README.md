# Claude Configs

> By [Greger Teigre Wedel](https://stuff.greger.io) inspired by works from https://
> github.com/humanlayer/humanlayer and https://github.com/garrytan/gstack.

## Why another Claude workflow?

There are very elaborate workflows and then there are workflows that rely on services outside Claude. There are very agentic workflows with lots of autonomy. And then there are workflows that make you spend tokens like crazy.

And there is this workflow. It is built on principles of good product craft without being too opinionated. It stores all parts of the workflow in documents in the git repo so humans can inspect, correct, and interact with agents and each other. It builds on Claude's capabilities and can use your installed tools and preferences through simple configuration, but there aren't any dependencies.

This makes the workflow good to explore what works for you. It can be turned into an
autonomous agent workflow (by reusing the prompts from the commands in agent
instructions). And you don't even have to build code, you can use this workflow to
build something else.

You guide the workflow through slash commands and there are a few sub-agents and tools that support each workflow step. The output ends in the thoughts/ directory in your repo (yes, it makes sense to check it in). You can then review and inspect, before triggering the next step. More details on the workflow can be found below.

## Install

Two steps: once per machine, once per project.

**1. Per machine**, put the files in `~/.claude`:

```bash
git clone https://github.com/gregertw/claude.git /tmp/claude-workflow
bash /tmp/claude-workflow/bin/install
```

This copies `commands/`, `agents/`, `tools/`, `templates/`, `shared/` and `bin/` into
`~/.claude`, plus this README as `~/.claude/WORKFLOW-README.md`, and touches
nothing else there. Re-run it to update. (If
`~/.claude` is empty you can clone straight into it instead; the repo's
`.gitignore` ignores everything except these directories.)

**2. Per project**, from the project root:

```bash
bash ~/.claude/bin/init-project
```

This creates `thoughts/` with its README, appends a `## Workflow` section to
`CLAUDE.md` from the template, creates `.claude/workflow/` for per-command
addenda, and prints which tools were detected. It never overwrites a file that
exists. Then fill in the placeholders in `CLAUDE.md`, starting with `### Checks`
(the commands to run) and `### App` (how to start it), and commit.

That is all. Type `/plan_feature` for a new feature, `/research_codebase` for
a question about the code, or `/fix_bug` for a bug.

### For an AI installing this workflow

If you are an AI assistant asked to install this workflow into a project:

1. Run the two commands above (the second one from the project root).
2. Open `CLAUDE.md`, find `## Workflow`, and fill in every placeholder in
   square brackets from what the project actually uses: read `package.json`,
   `pyproject.toml`, `Makefile`, CI workflows, and any existing `CLAUDE.md`
   text for the check commands, the dev server command and port, the changelog
   style, and the release steps. Delete subsections that do not apply. Do not
   guess a value you cannot find; leave the placeholder and say so.
3. If `CLAUDE.md` already described a development workflow, merge it into the
   new section rather than keeping two.
4. If `thoughts/README.md` already existed, compare its directory table with
   the default in `~/.claude/templates/thoughts-README.md` and ask before
   adding a row.
5. Run `bash ~/.claude/bin/detect-tools` and report which provider each
   capability will use; add `### Tools` pins only when the project needs a
   different one.
6. Report what you created, what you filled in, and what is still a
   placeholder.

## The work process

The idea is simple: the thinking behind a piece of work is worth as much as the
code, so it lives in the repository next to the code, as dated markdown files
under `thoughts/`, written by the commands as the work moves along. A reviewer
reads the thought process, not only the diff. A teammate picking the work up
in three months finds what was decided and why. Every command in this repo is
one step in that process, and every step leaves a document behind.

### The chain

A feature runs through five steps, each with its own command and its own
document. One slug, minted at the start, ties them together:

```mermaid
flowchart TB
  F["/plan_feature<br/>→ thoughts/features/"]
  R["/research_codebase<br/>→ thoughts/research/"]
  P["/create_plan<br/>→ thoughts/plans/"]
  U["/update_plan<br/>(substantial change before work starts)"]
  I["/implement_plan<br/>(updates the plan as it goes)"]
  V["/verify_implementation<br/>→ thoughts/verifications/"]
  IT["/iterate_plan<br/>(refinements, recorded in the iterations log;<br/>loops with verification)"]
  CS["/create_spec<br/>→ thoughts/specs/"]
  B["/fix_bug<br/>→ thoughts/research/"]
  S["/changelog → /commit → /release"]

  F --> R --> P --> I
  I --> IT
  I --> V
  IT <--> V
  P -. new facts .-> U -.-> I
  CS -. baseline .-> P
  V -. merges Spec Delta .-> CS
  IT -. a bug .-> B
  V -. clean .-> S
```

```
thoughts/features/2026-09-17-offline-sync.md      what we want, and how we will know
thoughts/research/2026-09-19-offline-sync.md      what the code and the world say about it
thoughts/plans/2026-09-20-offline-sync.md         what we will do, in phases
thoughts/plans/2026-09-20-offline-sync.iterations.md  what changed after implementation
thoughts/verifications/2026-09-28-offline-sync.md what actually landed
thoughts/specs/sync.md                            how sync behaves today (living)
```

1. **Feature definition: `/plan_feature`.** It's not mandatory, you can go straight
   to `/research_codebase`. But this step happens before anyone looks at the
   code, on purpose. Starting in the codebase anchors the thinking on what
   exists; this step anchors it on the users. It is a conversation, one topic
   at a time: who has the problem and what it costs them, a premise check (is
   this the right problem, what if we do nothing), the outcome as an
   observable change in the user's world, the 10x version and the smallest
   version that still delivers, the user experience as a narrative, numbered
   acceptance criteria (pass/fail, one per behaviour-changing step and edge
   path), success measures with how each is observed, two or three hypotheses with one
   chosen, what is out of scope and why, and the open questions that research
   must answer. It mints the slug used in document naming.
2. **Research: `/research_codebase`.** Takes the feature document or your
   question, derives research questions from the hypothesis and open questions,
   and fans them out to sub-agents that read the code and the web. Given a plain
   question instead of a feature document, it investigates that. It maps what
   can be reused (as-is, embedded in one place, or missing), names the nearest
   existing analogue for each new surface, and flags options that would add a
   new paradigm. It estimates the size of the work from the repository's own
   merged PRs, as lean and as-written scopes, and gives every decision's
   options a size delta. The output ends with the decisions that need a human
   before planning can start.
3. **Planning: `/create_plan`, then `/update_plan`.** Resolves the decisions
   with the user, agrees the phasing, writes a draft, and then evaluates the
   draft from six angles: architecture, security, scalability, usability,
   tests and code quality, and an outside voice that looks for what the other
   five missed. Every concern must quote the line that motivates it. The plan
   lists what already exists and is reused, one realistic production failure
   per new codepath, and the reason behind every item that is out of scope.
   It maps every acceptance criterion to a phase and a named test, and carries a
   Spec Delta: what the change adds, modifies or removes in the living spec.
   The plan is approved explicitly (an `approved:` date) before it is built.
   `/update_plan` is for when new facts change a plan that has not started;
   it re-runs the same evaluation on the changed phases, and a substantive
   change needs a new approval. Small changes (one phase, a handful of files,
   no data model, auth or integration) can take a lighter lane straight from a
   description: no research document and no evaluator team.
4. **Implementation: `/implement_plan`, then `/iterate_plan`.** Phase by
   phase, tests first (each acceptance test is seen failing on the behaviour
   before the code is written), all checks green after each phase, the plan updated as it goes so it
   always reflects reality. Agents can take separate phases. `/iterate_plan`
   is for the refinements that follow your own look at the result, or a
   verification's findings: wording, flow, small missing pieces, bugs. Each
   change is a short entry in the plan's sibling iterations log, and a change
   in behaviour brings its acceptance criterion, its test and its spec
   statement with it.
5. **Verification: `/verify_implementation`.** Treat it the way you would
   review a junior's work: assume something was missed. It reads the actual
   code against the plan, runs every check itself, exercises any UI in a real
   browser, checks that every acceptance criterion has a test that would fail
   without the behaviour, checks that every success measure from the feature document can
   actually be observed, hunts for defects with a named checklist and an
   adversarial second opinion, and writes a verification document. Iterate and
   verify form a loop: run it again after fixes, and each run is a new dated
   document that reports the fate of the previous run's findings. The latest
   clean verification closes the plan, linked from the plan's frontmatter,
   and merges the plan's Spec Delta into the living spec, so the spec always
   says what the verified code does.

Three side entries:

- **Specs: `/create_spec`.** Builds living specs in an existing repository,
  one capability at a time, when work needs them. With no argument it proposes
  the capability map and writes the index. With a capability it gathers
  behaviour from tests, docs, plans and code, drafts the spec with the source
  of every statement, and reviews with you every discrepancy between sources
  and every behaviour only the code shows, so today's bugs do not become
  requirements. `/create_plan` offers it when a plan touches a capability with
  no spec.

- **Bugs: `/fix_bug`.** Root cause before any change: reproduce, trace, bisect
  when it worked before, write a testable hypothesis, confirm it with
  instrumentation, then fix with the smallest diff and a regression test that
  fails before and passes after. The investigation is a dated record in
  `thoughts/research/`, and if the bug belongs to an implemented plan it is
  also logged in that plan's iterations log. When the bug shows the expected
  behaviour was never written down, the fix adds the acceptance criterion and
  the spec statement too.
- **Shipping: `/changelog`, `/commit`, `/release`.** The changelog is
  written from the branch diff, the commit refuses to run until the changelog
  covers the changes, and the release command decides the version, bumps and
  promotes, lands it through a PR, tags, and runs any publish step the
  project's recipe names. It works for apps, libraries, packages, and repos
  with nothing versioned, where the PR is the release.

One umbrella:

- **Unattended: `/implement_plan_auto <plan>`.** Steps 4 and 5, then
  shipping, as one run, for an approved plan:
  - It implements, verifies (end to end included) and iterates until clean,
    in bounded rounds.
  - It opens the PR with every decision it took in the description, marks
    it ready, and watches the checks and review comments until the PR is
    green. It fixes failures, answers comments, and re-triggers flaky
    checks as the CI policy allows.
  - When green, it gives you a summary with each decision and its
    reasoning, and keeps watching.
  - It never asks about routine choices: it records each one as an `AD-n`
    in the plan's Autonomous Decisions. A decision you or a reviewer reject
    goes back through `/iterate_plan`, which replaces it, its tests and its
    docs together.
  - It stops to ask only for an approval, a credential, a destructive or
    outward-facing action outside the PR, or a change to what the plan
    delivers.

### Where documents live

Seven directories under `thoughts/`. A directory is a *kind* of document, never
a *status*; nothing moves when it is finished.

| Directory | Holds | Dated? |
| --- | --- | --- |
| `features/` | What we want to achieve | yes |
| `research/` | What we found out, including bug investigations | yes |
| `plans/` | What we intend to do | yes |
| `verifications/` | Evidence a plan landed | yes |
| `specs/` | How each capability behaves today | no |
| `reference/` | Durable knowledge: protocol flows, runbooks | no |
| `todo/` | Known work not yet scheduled | no |

Dated files are snapshots and are not edited afterwards; `specs/` holds the
current truth, updated through each plan's Spec Delta. Undated files are
living and are edited in place, then deleted when they stop being true. Only
plans carry a `status:` in their frontmatter, from a closed vocabulary of
`proposed`, `active`, `done`, `superseded`, so that a grep for `active` always
answers "what is in flight" truthfully. An `approved:` date records your
go-ahead, and `/implement_plan` does not start a plan without it. A plan's
refinements go to a sibling `*.iterations.md` log. The full rules are in
`shared/conventions.md`.

### Tools

The commands describe their own process and never depend on another skill
suite or plugin. Where an installed tool does a job better, a headless browser
for QA or a second model for review, a command names a *capability* and
`tools/<capability>.md` says which providers supply it, how to detect them,
and what to do when none is present. First available provider wins; a
project's `CLAUDE.md` can pin one under `### Tools` in its `## Workflow` section;
absence is always a documented degradation, never a silent skip. See
`tools/README.md`.

## Customizing the workflow in a project

The commands are shared and live at user level, so a project cannot shadow one
by name (measured on Claude Code 2.1.274: the user-level command wins when both
exist; the docs say the same for skills, and command precedence is
undocumented). Every
customization is therefore something the commands **read from the project**:

- **The contract: `## Workflow` in `CLAUDE.md`.** Fixed subsections the
  commands read before their first step: `### Checks` (a fast tier after each
  phase and a full tier before commits, verification, and release, plus
  preconditions the commands obey), `### App` (start commands for checks and
  for browser QA, base URL, allowed hosts, seed), `### Test account`
  (throwaway credentials the browser agent may type, or `none`),
  `### Commits` (attribution lines kept or stripped), `### CI policy` (what
  triggers CI, who re-triggers, the local pre-PR gate), `### Tools` (pins),
  `### Changelog`, `### Release`, `### Dependencies`, `### Thoughts` (layout,
  where the user-facing docs and the living specs live, and any rule for
  writing there). The template is
  `templates/CLAUDE-workflow.md`.
- **Tool pins** under `### Tools`: `use <provider>`, `run <project script>`,
  or `none`. The accepted strings are tabled in `tools/README.md`.
- **Per-command addenda** in `.claude/workflow/<command>.md`, read after the
  contract. For rules that belong to one command: "after a follow-up push,
  stop and hand the CI re-trigger to the user", "keep the what's-new file in
  sync with the changelog".
- **The layout of `thoughts/`** is whatever the project's `thoughts/README.md`
  says. A command that needs a directory the README does not list asks before
  creating it.
- **Autonomous runs.** When no user is available, the commands do not block:
  they derive what they can from documents, mark those decisions "deduced, not
  confirmed", and list them as undecided.

## Agents

Sub-agents keep long or noisy work out of the main context and give the
commands a single place to change when a tool changes. Two kinds live in
`agents/`: research agents that read, and adapter agents that wrap a
capability so that the fallback is the agent itself.

| Agent | Used by | What it does |
| --- | --- | --- |
| `codebase-analyzer` | plan_feature, research_codebase, verify_implementation | Explains how a specific component works today, with `file:line` references. Documents, never suggests. |
| `web-search-researcher` | research_codebase, fix_bug | Finds current information outside the codebase and returns sources with quotes and dates. The web-search capability. |
| `browser-qa` | verify_implementation, iterate_plan, fix_bug | Exercises a running app in a real browser: console after every interaction, forms three ways, states, mobile width, the feature's paths end to end. Picks the browser provider per `tools/browser.md`, reports which one it used, and returns findings with severity and evidence. Types only the throwaway credentials the contract permits; never fixes. |
| `outside-voice` | create_plan, update_plan, verify_implementation, fix_bug | The reviewer who was not in the room. Given a plan or a diff and the findings so far, it looks for what was missed. Runs a second model when one is installed, per `tools/second-opinion.md`, and is the fresh-context reviewer otherwise. Findings only, each with the line that motivates it. |

The built-in `Explore` agent is used alongside these for broad read-only
searches.

## bin

- **`bin/install`** copies this repo's directories into `~/.claude` (or
  `$CLAUDE_HOME`). Re-run to update. Touches nothing else.
- **`bin/init-project`** sets a project up: `thoughts/` and its README, the
  `## Workflow` contract appended to `CLAUDE.md`, `.claude/workflow/`, and a
  tool report. Idempotent; never overwrites.
- **`bin/detect-tools`** prints one line per capability with the provider that
  will be used: a `### Tools` pin from `CLAUDE.md` if present, otherwise the
  first available provider, for example `BROWSER=pinned:use gstack browse` or
  `SCOPE_LOCK=self-check`. It checks paths and executables only, starts
  nothing, and never fails. Adding a provider is one case here plus one entry
  in the capability file.

## Contents

- **commands/** - The slash commands, one per step of the process
- **agents/** - Sub-agent definitions: two research agents, two adapter agents
- **tools/** - Capability contracts: which installed tools a command may use, how to detect them, and the fallback
- **shared/** - `conventions.md`: the rules every command reads at its first step (project conventions, layout, plan frontmatter, acceptance criteria, living specs, iterations log)
- **templates/** - The `## Workflow` contract for `CLAUDE.md`, the `thoughts/README.md`, and the addenda README that `init-project` installs
- **bin/** - `install`, `init-project`, `detect-tools`
- **CHANGELOG.md** - What changed in the workflow, and when

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to use, share, and adapt these configurations for any purpose.
