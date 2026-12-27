---
default_model: opus
model_tier_rationale: New route rule on a retry path, a new record in the execution journal, and edits to the itinerary runner that PRD 00071 writes.
lane: full
catchup: force
eligibility: test -f docs/dev/project-management/prds/done/00071-worktree-itinerary-v1.md
---
# OVCAQ itinerary usage-limit failover

Source: the usage-limit rule of the Herdr plan runner, `~/.config/herdr-app/docs/plan-runner.md`, section "A usage limit" (unverified library claim). The person asked on 2026-12-27 to carry it over to OVCAQ. No discovery document.
Scope: repo

## Overview

### Problem Statement
An agent stops a session when the account, or one model, has no usage left until a reset. PRD 00071 gives a session step one session on one agent. When a usage limit stops that session, the step stops for the person, and the itinerary cannot go on until the reset, which can be days away. The Herdr plan runner, which the itinerary replaces, starts such a step again on another agent at the same level. Without that rule here, the lock-out comes back at the replacement.

### Target Users
A person who lets OVCAQ run the session steps of a worktree plan unattended, with more than one agent configured.

### Success Metrics
The named scenarios in Test Strategy pass with fake drivers and a controlled clock. A run that meets no usage limit behaves as PRD 00071 specifies. `./tools/check` passes.

## Functional Decomposition

### Capability: Route locks
Record which agent cannot run which tier, and until when.

#### Feature: Lock a route
- **Description**: A usage limit locks one agent for one tier until the reset.
- **Inputs**: The `SessionSummary` (`src/ovcaq/events/model.py`) of a session that ran a session step, with the failure class `rate_limit`; the agent name, tier, model and effort of that launch; the clock.
- **Outputs**: A lock with the fields agent, tier, `until` and `detail` in the execution journal.
- **Behavior**: The key is the pair of agent and tier. `until` is `rate_limit_reset_at`. When that is null or not later than now, `until` is now plus 3600 seconds. `detail` is `failure_detail`, cut to 200 characters. A new lock replaces the lock with the same key. A lock whose `until` is not later than now is no lock: each reader ignores it. Locks survive a restart. Code decides all of this, with no model call. Why the pair: the summary does not say if the limit is of the account or of one model, and each agent has one model for a tier (`AgentSettings` in `src/ovcaq/config.py`). The pair is exact for a limit of one model. At a limit of the account, the next tier that the agent runs meets the limit at once and is locked then.

#### Feature: Show and clear locks
- **Description**: The person sees each lock and can end all locks.
- **Inputs**: The locks in the execution journal; the command `ovcaq itinerary unlock` (guess).
- **Outputs**: `ovcaq status` prints one line for each lock that is not over, in the form "locked: AGENT TIER until TIME (DETAIL)", with the time in RFC 3339 UTC. The unlock command removes all locks and prints how many it removed.
- **Behavior**: Status reads only. Unlock is the way to try an agent before its reset.

### Capability: Failover
Start a session step again where it can run, at the same tier.

#### Feature: Choose the route
- **Description**: Pick the agent for the next session of a session step.
- **Inputs**: The agent, tier and effort that the itinerary runner resolves for the step (PRD 00071); the config key `failover_agents` in the table `[itinerary]`, an ordered list of agent names, default empty; the locks; the tier table of each agent.
- **Outputs**: A route (agent, tier, model, effort), or the earliest `until` when no route is open.
- **Behavior**: The candidates are the agent of the step, then the agents of `failover_agents` in order, each name once. A candidate is open when no lock has its name with this tier, and its tier table has this tier. The tier table of an agent is the `default_tiers` of its driver (`src/ovcaq/drivers/base.py`) with the tiers of its `AgentSettings` on top. Take the first open candidate, with its model for this tier and the same effort. The tier never changes, so no session gets a lower tier. The runner chooses the route before each launch of a session step, also the first one. When no route is open before a launch, item 5 of the feature "Start again after a limit" applies (wait, or stop). A name in the list that `build_driver` (`src/ovcaq/drivers/edge.py`) cannot build is a configuration error before the first launch. An empty list leaves one candidate. The name and the table of the key are fixed: the user config of the person holds `[itinerary] failover_agents` since 2026-12-27, before this PRD is built, so another name ends the failover without a sign.

#### Feature: Bound steps
- **Description**: A step that only its own agent can do does not move.
- **Inputs**: The step kind; the assignment of a session step.
- **Outputs**: Bound, or not bound.
- **Behavior**: Only session steps move. A PRD step keeps the rule of `_failure_decision` in `src/ovcaq/runtime/decision.py` (wait for the reset, or halt): the workflow and PRD 00059 place its sessions. A session step is bound when its assignment names a host command, which only the agent of the step understands. The test is the regular expression below, with the multiline flag, on the assignment. A bound step has one candidate: its own agent.

```text
(?:^|[\s`"'(*\[])/(?!(?:tmp|etc|var|usr|bin|sbin|opt|dev|home|private|mnt|proc|sys|root|srv|lib)\b)[a-z][\w-]*(?::[\w-]+)?(?=[\s`"'),;:!?*\]]|\.(?:\s|$)|$)
```

```text
Bound:      /pack:review-work
            Run `/review` on the branch
            Then **/tidy**
            End with /review.
Not bound:  Copy /usr/bin/env and/or src/a.js
            See https://example.com/docs/page
            Write the report to /tmp.
            Read /readme.md first
```

#### Feature: Start again after a limit
- **Description**: A session that a usage limit stops is no failed step.
- **Inputs**: The summary of the session of a session step; the result of the check of the step, if it has one.
- **Outputs**: A tick, a new session on another route, a wait, or a stop with the reason.
- **Behavior**: When the failure class of the summary is `rate_limit`, do this in order:
  1. Lock the route.
  2. Evidence first. When the step has a check and the check passes, tick the step as PRD 00071 says. No further session starts for it.
  3. Else leave the step open and choose the route again. The rules of PRD 00071 for held declarations and session ticks apply to each session as before.
  4. An open route: start a fresh session there. Its assignment is the assignment of the step plus this sentence: "A usage limit stopped an earlier session of this step. Its commits and its changes in the work tree are still there: look at them first, and go on from them."
  5. No open route: when the earliest `until` is at most `rate_limit_wait_seconds` after now (`SupervisorPolicy` in `src/ovcaq/runtime/decision.py`), wait until then and choose again, at most `rate_limit_retries` times for one step. Else stop the run and name the step, each lock and the earliest reset.

  A session with another failure class, or with none, gets the rules of PRD 00071 unchanged. The execution journal gets one entry "limit" for each lock (agent, tier, model, effort, `until`, `detail`) and one entry "moved" for each change of agent (from, to, tier). Each launch keeps its actual agent, model, effort and session id.

## Structural Decomposition

### Repository Structure

```
src/ovcaq/itinerary/limits.py
src/ovcaq/itinerary/runner.py
src/ovcaq/cli.py
src/ovcaq/runtime_cli.py
src/ovcaq/config.py
tests/itinerary/test_limits.py
tests/itinerary/test_runner.py
tests/itinerary/test_limit_commands.py
docs/operations.md
CHANGELOG.md
```

### Module: Limits
- **Maps to capability**: Route locks, Failover
- **Responsibility**: Locks, route choice and the bound test as pure functions; no process or model calls.
- **Location**: `src/ovcaq/itinerary/limits.py`
- **Exports**:
  - `lock_route` - the lock for a summary, a launch and a time
  - `live_locks` - the locks that are not over at a time
  - `choose_route` - the first open candidate, or the earliest reset
  - `is_bound` - the test for a host command in an assignment
- **New symbols**: `lock_route`, `live_locks`, `choose_route`, `is_bound`, `unknown_reset_locks_one_hour`, `expired_lock_is_ignored`, `new_lock_replaces_same_key`, `first_open_candidate_keeps_tier_and_effort`, `agent_without_tier_is_no_route`, `empty_failover_list_leaves_own_agent`, `all_locked_gives_earliest_reset`, `host_command_binds_step`, `path_and_url_bind_nothing`

### Module: Runner
- **Maps to capability**: Failover
- **Responsibility**: Call the limit rules around each session of a session step; keep locks and the entries in the execution journal.
- **Location**: `src/ovcaq/itinerary/runner.py` (built by PRD 00071) (unverified library claim)
- **Exports**: `run_itinerary` (unverified library claim), with the same signature as PRD 00071 gives it.
- **New symbols**: `limit_moves_step_to_next_agent`, `later_step_skips_locked_route`, `passing_check_ticks_despite_limit`, `bound_step_waits_for_its_agent`, `prd_step_is_not_moved`, `all_routes_locked_waits_for_first_reset`, `reset_beyond_policy_stops`, `lock_survives_restart`

### Module: Operator view
- **Maps to capability**: Route locks
- **Responsibility**: The lock lines of status, the unlock command, the config key and the documentation.
- **Location**: `src/ovcaq/cli.py`, `src/ovcaq/runtime_cli.py`, `src/ovcaq/config.py`, `docs/operations.md`, `CHANGELOG.md`
- **Exports**: The command `ovcaq itinerary unlock` and the lock lines of `ovcaq status`.
- **New symbols**: `failover_agents`, `unknown_failover_agent_is_config_error`, `status_lists_live_locks`, `unlock_removes_all_locks`

## Dependency Graph

### Foundation Layer (Phase 0)
No dependencies inside this PRD. PRD 00071 must be done: it builds the itinerary runner. PRD 00058 builds the execution journal.

- **Limits**: locks, route choice, bound test.

### Core Layer (Phase 1)
- **Runner**: Depends on [Limits]

### Integration Layer (Phase 2)
- **Operator view**: Depends on [Limits, Runner]

## Implementation Phases

### Phase 0: Foundation
**Goal**: The limit rules as pure functions.

**Tasks**:
- [ ] Add `lock_route`, `live_locks`, `choose_route` and `is_bound` in `src/ovcaq/itinerary/limits.py`, with `tests/itinerary/test_limits.py` (no deps) - Acceptance: `pytest tests/itinerary/test_limits.py` passes, with tests named `unknown_reset_locks_one_hour`, `expired_lock_is_ignored`, `new_lock_replaces_same_key`, `first_open_candidate_keeps_tier_and_effort`, `agent_without_tier_is_no_route`, `empty_failover_list_leaves_own_agent`, `all_locked_gives_earliest_reset`, `host_command_binds_step` and `path_and_url_bind_nothing`. The last two use each line of the two example lists above.

**Exit Criteria**: Named tests pass.

### Phase 1: Core
**Goal**: A session step that a usage limit stops goes on at the same tier.

**Tasks**:
- [ ] Premise: `src/ovcaq/itinerary/runner.py` has the session-step path of PRD 00071. Check it first; when it is not there, change nothing and report. Call the limit rules in that path: choose the route before each launch, lock after a `rate_limit` summary, then tick, start again, wait or stop as the feature "Start again after a limit" says. Keep the locks and the "limit" and "moved" entries in the execution journal. Tests go in `tests/itinerary/test_runner.py` with fake drivers, a fake controller and a controlled clock (depends on: Phase 0) - Acceptance: every scenario in Test Strategy passes, and `pytest tests/itinerary/test_runner.py` passes with the tests of PRD 00071 unchanged.

**Exit Criteria**: Named tests pass.

### Phase 2: Integration
**Goal**: The person configures the failover, sees the locks and can end them.

**Tasks**:
- [ ] Add `failover_agents` to the itinerary table in `src/ovcaq/config.py`, the lock lines to the status output in `src/ovcaq/runtime_cli.py`, and the unlock command to `src/ovcaq/cli.py`; document the rule in `docs/operations.md` and `CHANGELOG.md`; tests in `tests/itinerary/test_limit_commands.py` (depends on: Phase 1) - Acceptance: `pytest tests/itinerary/test_limit_commands.py` passes, with tests named `unknown_failover_agent_is_config_error`, `status_lists_live_locks` and `unlock_removes_all_locks`.

**Exit Criteria**: `./tools/check` passes. The generated command documentation matches the parser.

## Test Strategy

### Critical Scenarios
- **Happy path**: `limit_moves_step_to_next_agent` → the first session ends with `rate_limit`; a second session runs on the next agent of the list, with the model of that agent for the same tier and the same effort; its assignment has the sentence about the earlier session; the check passes and the step is ticked.
- **Happy path**: `later_step_skips_locked_route` → the next session step starts on the failover agent at once; no session starts on the locked route.
- **Edge case**: `passing_check_ticks_despite_limit` → the step is ticked, the lock stays, and no second session starts.
- **Edge case**: `bound_step_waits_for_its_agent` → an assignment with a host command starts no session on another agent; the run waits until the reset and then starts a session on the agent of the step.
- **Edge case**: `prd_step_is_not_moved` → a PRD step whose session ends with `rate_limit` starts no session on a failover agent.
- **Edge case**: `all_routes_locked_waits_for_first_reset` → both agents are locked; the run waits until the earlier `until` and starts on that agent.
- **Edge case**: `lock_survives_restart` → a second run on the same journal starts the step on the failover agent.
- **Error case**: `reset_beyond_policy_stops` → the earliest `until` is later than `rate_limit_wait_seconds`; the run stops, the step stays open, and the reason names the step and the reset.

## Risks

- **Unequal agents**: a step moves only to an agent that the person names in the list, and only to the model of that agent for the same tier. The tier tables are the statement of the person that those models are equal.
- **No silent substitute (PRD 00059)**: this rule moves session steps only, records each move in the journal and shows each lock in status. It places no job that the controller declares.
- **A lost launch**: at a limit of the account, each other tier of that agent loses one launch before it is locked.
- **Planned code**: the itinerary runner and the execution journal do not exist before PRDs 00058 and 00071 are done. The eligibility check and the premise of Phase 1 cover this.
- **Reset time**: a wrong reset time from a driver gives a wrong lock. Hold item 00039 owns those faults. This PRD takes the summary as given, and the unlock command ends a wrong lock.
- **A path that looks like a command**: a step text such as "open /login" binds the step. The step then waits and does not move, which is the safe side.
