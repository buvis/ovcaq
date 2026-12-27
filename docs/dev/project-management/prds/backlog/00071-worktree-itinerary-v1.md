---
default_model: opus
model_tier_rationale: New parser and step contract, trust rule for unattended instructions, edits to a file the person writes too.
lane: full
catchup: force
eligibility: test -f docs/dev/project-management/prds/done/00058-autopilot-workflow-extraction-v1.md -a -f docs/dev/project-management/prds/done/00061-autopilot-wave-parity-v1.md
---
# OVCAQ worktree itinerary

Source: [discovery](../../discovery/00070-worktree-itinerary.md)
Scope: repo

## Overview

### Problem Statement
Unattended runs drain the backlog. The person cannot set the order of work for one branch, put other work between PRDs, or set a place to stop. A worktree plan (`docs/dev/project-management/plans/next-<branch>.md`) holds this order, but OVCAQ does not read it.

### Target Users
A person who edits the plan of a worktree and wants OVCAQ to run its steps unattended.

### Success Metrics
The named scenarios in Test Strategy pass with no Herdr process. A project without a plan file behaves as before. `./tools/check` passes.

## Functional Decomposition

### Capability: Plan
Read and change the plan file.

#### Feature: Parse
- **Description**: Turn plan text into ordered steps and format faults.
- **Inputs**: The text of `plans/next-<branch>.md`; `/` in the branch becomes `-`; without a branch the file is `next.md`.
- **Outputs**: Steps (text, open or finished, current, detail lines, declarations) and faults with line numbers.
- **Behavior**: Follow the format specification at `~/.config/herdr-app/docs/worktree-plan.md` (unverified library claim), read once at implementation time. Copy its good, bad, done and open examples into test fixtures. No runtime or test reads that path unless the environment variable `OVCAQ_PLAN_SPEC` names it; then one test compares the fixtures with it.

#### Feature: Step declarations
- **Description**: A step declares how it runs, on detail lines.
- **Inputs**: Detail lines `run: prd <ID>`, `run: session`, `check: <command>`.
- **Outputs**: A step kind: PRD, session, or person.
- **Behavior**: No `run:` line means person. Two `run:` lines, two `check:` lines, an unknown value, or `check:` on a step that is not `run: session` is a fault. `check:` is split with `shlex.split` and runs without a shell. Lines in code fences declare nothing.

#### Feature: Tick
- **Description**: Mark one step finished and move the pointer.
- **Inputs**: The file as read immediately before the write, and the step identity (text plus declarations).
- **Outputs**: A file in which only the lines of that step and the pointer changed; one commit of the plan alone.
- **Behavior**: A step with a box gets `[x]`; else `DONE <date>.` is appended. `>>>` moves to the next open step. If the step identity is missing or appears twice, write nothing and stop. Commit with the message `docs(plan): update worktree plan`, only the plan path, never push. A failed commit stops the run.

### Capability: Itinerary run
Run the steps in order.

#### Feature: Choose the work source
- **Description**: `ovcaq run` follows the plan when the checkout has one.
- **Inputs**: Current branch, plan file, flags `--backlog`, `--branch <name>`, `--dry-run`.
- **Outputs**: Itinerary run, backlog drain, or a printed step list.
- **Behavior**: No plan file means backlog drain, as now. `--backlog` ignores the plan. A plan with faults stops. A plan with no open step ends. Neither falls back to the backlog. `--dry-run` prints each open step, its kind and where the run would stop, and launches and writes nothing.

#### Feature: Open a worktree
- **Description**: Run the itinerary of another branch.
- **Inputs**: `--branch <name>`, config key `[itinerary].worktree_root`.
- **Outputs**: A created or reused worktree at `<worktree_root>/<branch with / as ->`.
- **Behavior**: Use the worktree code of PRD 00061 (`src/ovcaq/runtime/worktrees.py`). Without the config key, exit with a usage error. The config can also hold the key `[itinerary].failover_agents` of PRD 00072 before that PRD is done: accept that key and do not read it. A missing branch starts at HEAD. Reuse a worktree only when it has that branch checked out. A worktree without a plan file stops the run and drains nothing. Never delete a worktree.

#### Feature: Run a PRD step
- **Description**: One step runs one PRD and no other.
- **Inputs**: `run: prd <ID>`, the PRD buckets of the checkout.
- **Outputs**: A ticked step, or a stop with the reason.
- **Behavior**: Resolve the ID to exactly one file in `wip/` or `backlog/`; zero or several files stop the run (a PRD in `hold/` or `done/` therefore stops it). Send `prd.enter` with that one name. Start a new session for the step. Launch nothing for another PRD. Tick only when the controller snapshot lists the PRD as completed. A stalled, parked or deferred PRD leaves the step open and stops. `prd.enter` runs no eligibility check, so first run `<controller_argv> --json select --project-root <checkout> --prd <file>` (buvis/agent-plugins PRD 00118). Send `prd.enter` only when the output `prd` is that file name. A null `prd`, another name, a nonzero exit or a controller without `--prd` stops the run, with the `skipped` entry or the error as the reason.

#### Feature: Run a session step
- **Description**: One plain session with the step as its assignment.
- **Inputs**: Step text and detail lines.
- **Outputs**: A ticked step, or a stop.
- **Behavior**: The assignment is the step line and details without the `run:` and `check:` lines. Start a new session through a driver. With `check:`, run it in the checkout; exit 0 ticks the step, any other result or a timeout of 600 seconds stops. Without `check:`, stop after the session for the person to tick. A process exit or a final message ticks nothing. A session that a usage limit stops gets these rules too, until PRD 00072 is done: that PRD starts the step again on another agent at the same tier.

#### Feature: Person steps
- **Description**: Stop where the person has work.
- **Inputs**: An open step without `run:`.
- **Outputs**: A stop and a notification through the existing attention path.
- **Behavior**: Launch nothing. The next `ovcaq run` continues after the person ticks the step.

#### Feature: Held declarations
- **Description**: A session cannot give OVCAQ new work.
- **Inputs**: The `run:` and `check:` lines of each step before and after a session.
- **Outputs**: Held step identities in the execution journal.
- **Behavior**: A runnable step whose identity is new or changed after a session is held: OVCAQ stops at it. `ovcaq itinerary accept <label>` releases it. A moved step keeps its identity. OVCAQ cannot tell who edited the file, so a runnable step that the person adds during a session is held too. The journal keeps holds across restarts.

#### Feature: Session ticks
- **Description**: A tick written by a session is not evidence.
- **Inputs**: The finished state of each step before and after a session.
- **Outputs**: A continued run or a stop.
- **Behavior**: If the session ticked its own step, OVCAQ still requires the PRD completion or the check; without that evidence it stops and names the step. A session step without a check that is already ticked after its session stops the run for the person. If the session ticked any other step, OVCAQ stops and names it, so a person step cannot be skipped by a session.

## Structural Decomposition

### Repository Structure

```
src/ovcaq/itinerary/__init__.py
src/ovcaq/itinerary/plan.py
src/ovcaq/itinerary/runner.py
src/ovcaq/itinerary/holds.py
src/ovcaq/cli.py
src/ovcaq/config.py
tests/itinerary/__init__.py
tests/itinerary/test_plan.py
tests/itinerary/test_runner.py
tests/itinerary/test_holds.py
tests/itinerary/fixtures/plan-examples.md
docs/operations.md
CHANGELOG.md
```

### Module: Plan
- **Maps to capability**: Plan
- **Responsibility**: Parse and edit plan text; no process or model calls.
- **Location**: `src/ovcaq/itinerary/plan.py`
- **New symbols**: `parse_plan`, `tick_step`, `tick_changes_only_its_step`, `tick_refuses_missing_or_double_step`

### Module: Runner
- **Maps to capability**: Itinerary run
- **Responsibility**: Select the next step, launch it, check evidence, tick.
- **Location**: `src/ovcaq/itinerary/runner.py`
- **New symbols**: `run_itinerary`, `no_plan_file_drains_as_before`, `dry_run_writes_nothing`, `two_prd_steps_then_person_step`, `step_moved_during_run`, `session_step_without_check`, `parked_prd_stops`, `faulty_plan_never_drains_backlog`, `eligibility_prd_stops`, `eligible_prd_runs`, `session_tick_without_evidence_stops`
- **Uses**: `ControllerClient` in `src/ovcaq/workflow_client.py`; worktree code from PRD 00061 (unverified library claim).

### Module: Holds
- **Maps to capability**: Itinerary run
- **Responsibility**: Record and release held declarations in the execution journal.
- **Location**: `src/ovcaq/itinerary/holds.py`
- **New symbols**: `find_new_declarations`, `session_added_step_is_held`, `moved_step_is_not_held`, `hold_survives_restart`

## Dependency Graph

### Foundation Layer (Phase 0)
No dependencies inside this PRD. PRD 00058 and PRD 00061 must be done, and the installed controller must have `select --prd` (buvis/agent-plugins PRD 00118).

- **Plan**: steps, faults, ticks.

### Core Layer (Phase 1)
- **Holds**: Depends on [Plan]
- **Runner**: Depends on [Plan, Holds]

### Integration Layer (Phase 2)
- **CLI, config, documentation**: Depends on [Runner]

## Implementation Phases

### Phase 0: Foundation
**Goal**: A parser that agrees with the format specification.

**Tasks**:
- [ ] Add parser, declarations and fixtures in `src/ovcaq/itinerary/plan.py`, `tests/itinerary/test_plan.py`, `tests/itinerary/fixtures/plan-examples.md` (no deps) - Acceptance: `pytest tests/itinerary/test_plan.py` passes the good, bad, done, open and fence examples.
- [ ] Add `tick_step` (depends on: parser) - Acceptance: tests named `tick_changes_only_its_step` and `tick_refuses_missing_or_double_step` pass.

**Exit Criteria**: Named tests pass.

### Phase 1: Core
**Goal**: Steps run in order with evidence.

**Tasks**:
- [ ] Add holds in `src/ovcaq/itinerary/holds.py`, `tests/itinerary/test_holds.py` (depends on: Phase 0) - Acceptance: `session_added_step_is_held`, `moved_step_is_not_held`, `hold_survives_restart` pass.
- [ ] Add the runner in `src/ovcaq/itinerary/runner.py`, `tests/itinerary/test_runner.py` with a fake driver and fake controller in temporary repositories (depends on: holds) - Acceptance: every scenario in Test Strategy passes.

**Exit Criteria**: Named tests pass.

### Phase 2: Integration
**Goal**: The installed command follows a plan.

**Tasks**:
- [ ] Wire `--backlog`, `--branch`, `--dry-run`, `itinerary accept` and `[itinerary].worktree_root` into `src/ovcaq/cli.py` and `src/ovcaq/config.py`; document in `docs/operations.md` and `CHANGELOG.md` (depends on: Phase 1) - Acceptance: `no_plan_file_drains_as_before` and `dry_run_writes_nothing` pass.

**Exit Criteria**: `./tools/check` passes.

## Test Strategy

### Critical Scenarios
- **Happy path**: `two_prd_steps_then_person_step` → two sessions for two PRDs, both ticked, stop at the third, other backlog PRDs untouched.
- **Edge case**: `step_moved_during_run` → the new order applies at the next step.
- **Edge case**: `session_step_without_check` → stop, step open.
- **Error case**: `parked_prd_stops` → step open, no further launch.
- **Error case**: `faulty_plan_never_drains_backlog` → stop, no session.
- **Error case**: `eligibility_prd_stops` → `select --prd` returns a null `prd`; stop before `prd.enter`.
- **Happy path**: `eligible_prd_runs` → `select --prd` returns the name of a PRD with eligibility; `prd.enter` follows.
- **Error case**: `session_tick_without_evidence_stops` → a session ticks its own or a later step; the run stops and names it.

## Risks

- **Unattended instructions**: only steps with `run:` execute, and session-made declarations are held.
- **Divergent PRD buckets**: a PRD finished on a branch stays in the backlog of `master` until the merge. Document this; the plan, not the backlog, selects the work.
- **Lost edits**: read immediately before each write and change only the lines of one step.
- **Who ticks**: the global plan rule lets only the working session change a plan, so a session can tick its own step. The feature Session ticks covers this. The rule text outside this repository changes separately.
