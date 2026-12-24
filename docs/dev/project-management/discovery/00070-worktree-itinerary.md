# Discovery: Worktrees and the worktree plan as a work source

## Classification

Depth: standard | Date: 2026-12-23 | Status: ready for PRD

## Problem

Unattended runs drain the backlog and do nothing else. PRD selection is `wip`
first, then `backlog`, until drained (`src/ovcaq/workflow/selection.py`). The
operator cannot set the order of work for one branch, put other work between
PRDs, or set a place to stop.

A worktree plan already holds this order:
`docs/dev/project-management/plans/next-<branch>.md`. Herdr shows and edits it
in its right sidebar. OVCAQ does not read it.

OVCAQ must be able to open a worktree and follow its plan, with a fresh session
for each step. The plan is an extension: without a plan file, OVCAQ works as it
does now.

## Proposed term

**Itinerary**: the ordered steps of one worktree. It sits above the Flight. A
step is one Flight, one plain session, or a stop for the person. It is not a
Flight Plan. Alternatives: Route, Rotation. The taxonomy is in
`buvis/docs/src/agents/taxonomy.md`; it does not have this term yet.

## Requirements

### Must have

- **Work source.** Dispatch takes work from one of two sources: backlog drain
  (default) or itinerary (the plan file exists).
- **No dependency on Herdr.** OVCAQ reads the file. It works when Herdr is not
  installed or not running.
- **Open a worktree.** OVCAQ creates or reuses the worktree of a branch and runs
  there.
- **Explicit step kind.** A step declares how it runs, in its details:
  `run: prd <ID>` (one Flight) or `run: session` (one session with the step text
  as its assignment). A step with no declaration belongs to the person: OVCAQ
  stops there and notifies.
- **Fresh session for each step.** No session serves two steps. One step can use
  many sessions (build, review, rework).
- **One PRD means one PRD.** A `run: prd` step ends the run of that PRD at its
  outcome. It does not continue to the next backlog PRD.
- **Evidence finishes a step.** A PRD step is finished when the workflow
  controller reports the PRD complete. A process exit or a final message
  finishes nothing. A step that parks stops the itinerary.
- **Session step evidence.** A `run: session` step can declare `check: <argv>`.
  OVCAQ runs it without a shell and ticks the step when it passes. Without a
  check, OVCAQ stops after the session and the person ticks the step.
- **Commit the tick.** OVCAQ commits the plan alone after it ticks a step.
- **Eligibility.** A PRD that fails its eligibility check stops the run.
- **Fail closed.** A plan with format faults stops the run. A plan with no open
  step ends the run. Neither one falls back to the backlog.
- **The person steers.** OVCAQ reads the file again before each step and
  immediately before each write. It changes only the lines of its own step.
- **No self-extension.** A `run:` or `check:` line added or changed by a
  session that OVCAQ launched does not run until the person accepts it.

### Nice to have

- A dry run that prints each step, its kind, and where the run would stop.
- The current step in status output and in the Herdr pane report (discovery
  00010).

### Out of scope

- Parallel steps. Waves are PRD 00061.
- A plan editor. Herdr and a text editor do this.
- Itineraries that span Projects.
- Creating a plan file. The person creates it.

## Constraints

- One workflow writer. The controller owns PRD entry, buckets and outcome. OVCAQ
  requests; it does not move PRD files.
- The plan is not workflow state. OVCAQ records which step it launched in the
  execution journal.
- Code parses the plan and selects the step. No model reads the plan to decide
  what runs next.
- Provider-neutral modules: the step text is the assignment, and drivers add
  host syntax.

## Codebase context

- **PRD entry**: the controller's `prd.enter` takes a list of PRD names and
  picks from that list only (`agent-plugins`
  `plugins/autopilot/controller/autopilot_state/lifecycle.py`). One name runs
  one PRD. It does not run the eligibility check.
- **Selection**: `src/ovcaq/workflow/selection.py`, called from
  `src/ovcaq/workflow_cli.py`. `src/ovcaq/workflow_client.py` is the controller
  client. PRD entry is described in discovery 00003.
- **Worktrees**: PRD 00061 plans `src/ovcaq/runtime/worktrees.py`. Both features
  need it. Build it once.
- **Plan format**: `~/.config/herdr-app/docs/worktree-plan.md`, parser
  `mods/tab-notes/plan.js`, command `bin/plan.mjs`.

## Approach

- **Chosen**: an itinerary work source in OVCAQ Dispatch. The plan file is the
  interface between the person, Herdr and OVCAQ.
- **Why**: OVCAQ already owns sessions, scheduling and worktree mechanics.
- **Rejected alternatives**:
  - Autopilot follows the plan: a Flight has one Flight Plan, and an itinerary
    joins several Flights and other work.
  - Herdr drives the steps: the run then needs Herdr.
  - A model reads free-text steps and picks the action: "Close the review of
    00256" and "Run 00256" name the same PRD and mean different work.
  - Add it to the `autoclaude` loop: `claude-autopilot` is frozen.

## Needed changes outside OVCAQ

- **Plan write rule.** The rule says that only the session doing the work changes
  the plan. It must also allow the orchestrator that launched that session, and
  must say which of the two ticks a step.
- **Taxonomy.** Add the term. State what a plain session is: it is not a Leg,
  because it belongs to no Flight.
- **Worktree ownership.** The taxonomy gives workspaces to the Environment
  Provider (discovery 00067). PRD 00061 gives worktree creation to OVCAQ. No
  local provider exists. Proposed: OVCAQ creates worktrees behind a small
  interface that a provider can take over.

## Success criteria

- A project with no plan file behaves as before.
- A plan with two PRD steps and one unmarked step runs both PRDs in separate
  sessions, ticks them, stops at the unmarked step, and leaves other backlog
  PRDs where they are.
- A step moved or added by the person during a run takes effect at the next
  step.
- A parked PRD leaves its step open and stops the run.
- All of the above works with no Herdr process.

## Risks

- **Unattended instructions.** Step text goes to an agent with write access.
  The `run:` declaration and the self-extension rule limit this.
- **Divergent PRD buckets.** Each worktree has its own copy of `prds/`. A PRD
  finished on a branch stays in the backlog of `master` until the merge, so a
  second run can take it again.
- **Lost edits.** The person and OVCAQ write the same file.

## Prerequisites

- PRD 00058: the controller is the only workflow writer.
- PRD 00061: it builds `runtime/worktrees.py`. This work reuses it.

## Discovery log

### Q1: Where does this belong?

**Answer**: OVCAQ. Operator agreed on 2026-12-23 to record it there.

### Q2: Must it work without Herdr and without a plan?

**Answer**: Yes. Operator: it "should be just an extension". If OVCAQ finds a
plan, it follows it. Each step is a new session.

### Q3: How does a step declare its kind?

**Answer**: `run:` lines. A fixed step-line form is ambiguous: two steps can name
the same PRD and mean different work. Chosen by the agent, reversible. Existing
plans need an edit before OVCAQ runs their steps.

### Q4: What finishes a session step, and who commits the tick?

**Answer**: A declared check, else the person. OVCAQ commits the plan alone.
Chosen by the agent, reversible.

### Q5: Can OVCAQ run exactly one PRD?

**Answer**: Yes. Pass one name to `prd.enter`. Verified in the controller code on
2026-12-24.

### Q6: Where does the plan format live?

**Answer**: The specification stays in `herdr-app`. OVCAQ has its own parser and
a copy of the good and bad examples as test fixtures, so it has no runtime or
test dependency on Herdr. A test compares the copy with the source only when the
operator configures the source path. Chosen by the agent, reversible.
