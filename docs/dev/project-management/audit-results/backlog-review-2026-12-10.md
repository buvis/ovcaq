# Backlog review - ovcaq - 2026-12-10

Verdict: GO (0 Blocking open). Every backlog PRD is READY and no reshape is pending. A drain started today still picks nothing: each PRD waits on its eligibility gate (see Gaps).

Mode: report-only (steps 1-7). No PRD was edited, moved or committed. Target: `docs/dev/project-management/prds/backlog/` (6 PRDs: 00058-00061, 00064, 00065). `wip/` is empty. `hold/` holds 48 parked PRDs. Law: `~/.agents/skills/create-prd/SKILL.md` and `assets/` as read today. Budget and tier rules: autopilot plugin 0.10.0 `plan-tasks/SKILL.md`.

Mechanical gates, measured 2026-12-10:

- `check_links.py`: 1374 findings repo-wide, 1 under `backlog/` (00060 line 40), 0 under `wip/`.
- `ground_prd.py`: 1 blocking row (`applied_review_batches`, 00060 line 136, `unresolved`), 0 `missing`, 0 `unverified`.
- `backlog/` holds only `NNNNN-{slug}-v{n}.md` files (`ls -la`).
- `python3 tools/autopilot-prerequisites --prd 00058` from the repo root: exit 1, `controller_artifact` and `contract_bundle` are not configured (no `ovcaq.toml`). 00058 gates every other PRD, so a drain started today picks nothing from this backlog.

## Map

| # | PRD | template | lines | subsystems | depends on | verdict |
|---|-----|----------|-------|------------|------------|---------|
| 00058 | Workflow authority extraction | standard | 135 | workflow_client, cli, workflow_cli, supervisor_cli, runtime, tui, state + workflow (retired), docs | 00057, 00062 (done); `[workflow]` controller artifact + contract bundle (eligibility) | READY |
| 00059 | Mixed-driver job placement and isolation | standard | 124 | runtime, config, drivers (edge), docs | 00058, 00063 (eligibility) | READY |
| 00060 | Headless supervision and controller reconciliation | standard | 156 | runtime (supervisor, session, decision, reconciliation, execution_store, registry, agoge_hold), supervisor_cli, docs | 00059 (eligibility); AP 00014 guard, AP 00016 handoff (stated) | READY |
| 00061 | Waves and worktree collaboration | standard | 121 | runtime (waves, worktrees, wave_recovery, wave_observation), docs | 00060; `[autopilot].plugin_artifact` with AP00017 (eligibility) | READY |
| 00064 | Public operations API | standard | 130 | operations (new), operations_cli, cli, tui, runtime (wave_observation), contracts, tools, docs | 00058, 00061 (eligibility) | READY |
| 00065 | Headless distribution and TUI removal | standard | 132 | pyproject, uv.lock, tui (removed), cli, supervisor_cli, packaging tests, docs | 00060, 00061, 00064; `[operator].client_artifact` with Tower00003 (eligibility) | READY |
| 00069 | Gemini driver adapter on the Copilot CLI (split from 00059 on 2026-12-10) | standard | 131 | drivers (new Gemini adapter, edge), runtime (job_router), test fixtures, docs | 00059; copilot on PATH (eligibility) | READY |

Eligibility DAG in `tools/autopilot-prerequisites` agrees with every PRD's Foundation Layer text. Every stated cross-PRD dependency points at a lower number.

## Findings

### Blocking

- [00059] B Executability: Phase 0 task "characterize the Gemini CLI at a declared supported version" and its Acceptance "preserve raw Gemini launch/event fixtures". No version is declared anywhere in the PRD, and no Gemini CLI is reachable in this environment (`which gemini` exit 1, `mise which gemini` "not a mise bin", measured 2026-12-10 in this session's shell). The eligibility gate checks only 00058 and 00063. -> fails as: wrong-TDD lock-in (the implementor invents argv, event shape, session identity and failure classes for `src/ovcaq/drivers/gemini.py`, and `gemini_driver_conformance` then tests the invention). An interactive Gemini login would also be an unattended hang. Fix: pin the supported Gemini CLI version in the Feature "Role-to-driver routing" text, and gate the PRD on the binary (extend `eligibility` or the prerequisite tool), or move the Gemini adapter to its own gated PRD (see Reshapes). Needs the author.
- [00060] Step 1 grounding + E Collisions: Test Strategy line 136, "the archived `reports/<batch>-state-final.json` stores `applied_review_batches` and every other path repo-relative". `ground_prd.py` reports `applied_review_batches` as `unresolved`; `rg` over `src/` and `tools/` finds no such symbol (control: the same search hit `state-final.json` at `src/ovcaq/workflow/reports.py:750`). That writer sits in 00058's "Existing source retirement" Location list, so by the time 00060 runs the archive writer is controller-owned. -> fails as: wrong-TDD lock-in (a test invents a field and a writer OVCAQ no longer owns). Fix: either name the OVCAQ-owned artifact and field this scenario asserts (and add it to a `New symbols:` line), or delete the scenario here and carry it to the controller (AP) backlog. Needs the author.
- [00060] C Coherence: Critical Scenarios `drain_headline_names_stalled_prds` and `archived_state_has_no_home_paths` (lines 135-136, added 2026-12-06) appear in no `#### Feature:` block and in no task `Acceptance:` clause. The Phase 2 task "Consume AP 00016's pending triage handoff ..." has no Feature either and names no test scenario. plan-tasks copies only task Acceptance clauses, so no task builds the two scenarios, while PRD-level reviewers read them as requirements. -> fails as: rework thrash (review flags them every cycle until the cap; `rework_cap: 3`). Fix: add a Feature for the drain headline, a Feature for post-drain triage synchronization, and one task line each with `Acceptance:` naming the scenario; resolve the archived-state scenario per the finding above. Needs the author (module placement is not stated).
- [00061] E Collisions / G Gaps: Feature "Publish wave outcomes" says "Expose operator facts through the public projection" and Phase 2 says "Run installed plugin/controller wave canaries through public commands", yet "Emit neutral data for OV00064; do not edit or require TUI code". The public projection is `src/ovcaq/operations/` from 00064 (higher number, not in 00061's eligibility DAG). 00064 says "later job/wave capabilities expose unavailable until their producers land". Neither Repository Structure tree wires `src/ovcaq/runtime/wave_observation.py` into the operations projection. -> fails as: order break if 00061 is drained first (it needs 00064's output), and in the other order the wave capability stays "unavailable" forever while `wave_operator_parity` reads two ways. Fix: state in 00061 that it lands after 00064, add 00064 to its prerequisites in `tools/autopilot-prerequisites` (`61: (60, 64)`), and add the operations files it edits to its tree; or state that 00061 emits only `wave_observation` data and add the wiring task to 00064 or 00065. Needs the author.
- [00064] B Executability: Feature "Versioned operations projection", "Implement Contract C command spellings and fields exactly". Contract C is not in the PRD, not in this repo (`rg -i "contract c"` over `src/`, `docs/dev/architecture`, `docs/operations.md`: no hit), and the PRD's Source link (`designs/autopilot-optional-supervision.md`) only says "Exact command/envelope/cursor/control semantics are in canonical Contract C". The text lives in the sibling repo `agent-plugins/docs/dev/project-management/designs/00011-autopilot-standalone-design.md` lines 86-96. The test author sees the task text alone. -> fails as: wrong-TDD lock-in on a public protocol Tower codes against. Fix (in-place, no intent needed): copy into the Feature Behavior the five commands (`ovcaq --json operations contract`, `ovcaq --json operations list`, `ovcaq --json operations snapshot --run ID --epoch N`, `ovcaq operations events --run ID --epoch N --after SEQ` as JSONL, `ovcaq --json operations control --request FILE`), the protocol-major 1 fields (`run_id`, `run_epoch`, `control_revision`, `observed_workflow_revision`, observation sequence), the request fields (`request_id`, `run_id`, `run_epoch`, `expected_control_revision`, `observed_workflow_revision`, `payload`) and the snapshot projections (fleet, PRD, task, review, job, wave, capability, attention, usage, freshness).

### Non-blocking

- [00060] Step 1 citation check: `check_links.py` flags line 40, target `docs/dev/project-management/prds/hold/00371-...`. The path is part of a SHA-pinned `github.com/buvis/claude-autopilot` URL, not a local citation: a tool false positive. Fix: add a `link-ok:` token on that line so the gate runs clean. The URL itself was not fetched.
- [00060] A/F: the frontmatter has no `plan_expansion: allow`, although the 2026-10-25 review recorded applying it to 00060. This is the largest PRD (143 lines, 7 task lines, three Features plus three obligations without a Feature). `check-plan` stalls a loop-mode PRD past 15 planned tasks. Fix: restore `plan_expansion: allow` or split (see Reshapes).
- [00059] F Sizing: one PRD carries a new provider adapter (`src/ovcaq/drivers/gemini.py`), routing, provider-diversity preflight and context isolation. The Codex adapter was a PRD of its own (00009). See Reshapes.
- [00059] C: "Codex builder → fresh Claude review is required" (Feature "Independent collaborative contexts") beside "No Claude fallback in this profile" (Placement). Two profiles are meant; name them so the planner does not read a contradiction.
- [00060, 00058] E: both declare `src/ovcaq/runtime/execution_store.py` on a `New symbols:` line. 00058 creates it; 00060's line is stale by construction. Fix: drop it from 00060's Recovery `New symbols:`.
- [00058] D: `New symbols:` lists `src/ovcaq/workflow_client.py`, `src/ovcaq/tui/app.py` and `src/ovcaq/tui/model.py`; all three exist today. Fix: remove them from the `New symbols:` lines.
- [00058] B: Phase 2 needs an installed controller executable, but the eligibility gate checks only the evidence artifact and the contract bundle, not `[workflow].controller_argv`. A met gate with no runnable controller fails late.
- [00064, 00065] D: "Existing coupling: src/ovcaq/tui/app.py:16 and pyproject.toml:16". Today the imports are at `app.py:22-25` (`RunControlService` at `app.py:73`) and the dependencies at `pyproject.toml:14-15`. The PRDs say to recheck, so the loop survives; fix the line numbers.
- [00058, 00065] A: Module "Existing source retirement" is absent from the Dependency Graph layers. Add one line under Core Layer.
- [all] A: Success Metrics lines carry a doubled period ("launch modes.. Named").
- Hygiene, outside the backlog: discovery files 00001-00010 share numbers with `done/` 00002-00009 and `hold/` 00010 (pre-existing); `prds/implementation-plan-coverage.md` sits in `prds/` root, not in `backlog/`. No selection effect.

### Questions

- [00060, 00061] "source" (as in "Characterize source supervision/limit/drain behavior", "Map all source wave behaviors/options", "source loop rows R13/R14") has no path or version in either PRD. 00060 mentions "Source 0.10.0" once. Which tree and version is the parity source, and where is the row inventory? `rg` for `R13|R15` in `src/`, `docs/dev/architecture` and `docs/operations.md` found nothing.
- [00065] `ui_crash_survival → killing Tower leaves supervisor alive`: is "Tower" a fake operations-API client subprocess in this repo's tests, or the installed Tower? The eligibility artifact is an evidence file, not an executable.
- [00060] Who owns the archived batch state and the drain headline after 00058: OVCAQ's supervisor or the controller?

### 00069 (reviewed 2026-12-10)

Lenses A-H on `00069-gemini-driver-adapter-v1.md` (standard template, 131 lines after the fixes and the Q1/Q2 rewrite, 4 task lines); lens E against 00058-00065. Template walk, `#### Feature:` names, `Acceptance:` on every task line and the frontmatter keys pass lens A. Gates, re-run after the Q1/Q2 rewrite:

- `ground_prd.py` over `backlog/`: 0 blocking, 0 unverified; every 00069 row is `ok`.
- `check_links.py`: 1376 rows repo-wide, 1 under `backlog/` (00060 line 41, the known URL false positive; R1's frontmatter line moved it from line 40), none in 00069.
- `python3 tools/autopilot-prerequisites --prd 00069` from the repo root: exit 1, `{"ready": false, "prd": "00069", "missing": ["PRD 00059 is not in docs/dev/project-management/prds/done"]}`. This is the expected order gate, not a finding. Second eligibility clause in this shell: `command -v copilot` resolves (`mise which copilot` too); the native `gemini` is absent (`command -v gemini` exit 1, `mise which gemini` "not a mise bin").

Blocking, fixed in 00069:

- B1 [C Coherence, B Executability] Quote: "register it in `build_driver` (src/ovcaq/drivers/edge.py) and src/ovcaq/config.py" in the same task as "`FORBIDDEN_IMPORT_MARKERS` in tests/drivers/test_neutrality.py includes gemini"; task 2 "Route the Claude-free Codex + Gemini profile through src/ovcaq/runtime/job_router.py". `FORBIDDEN_SOURCE_MARKERS` includes the import markers, and `shared_modules()` scans `src/ovcaq/*.py` (config.py) and `src/ovcaq/runtime/` (job_router.py). config.py names no provider today (`rg -c -i "claude|codex"`: 0; control edge.py: 8), and `agent_settings` already reads any `[agents.<name>]` table. A Gemini entry in config.py or a Gemini profile in job_router.py fails the task's own acceptance. Fails as: rework thrash. Fix: task 1 registers in `build_driver` only and keeps config.py unchanged; the Feature and task 2 say the profile is configured role routes and job_router.py names no provider; config.py left the Repository Structure tree.
- B2 [B Executability, D Grounding] Quote: "Check the installed version against tests/fixtures/gemini/v1/cli-version.txt and report a mismatch." The wheel ships only `src/ovcaq` (`pyproject.toml`: `packages = ["src/ovcaq"]`), so runtime code cannot read a test fixture, and "report" reads as warn-and-launch or refuse. No task acceptance tested it. Precedent: `CodexDriver.probe` compares a pinned constant and returns unhealthy before the authentication check; docs/driver-protocol.md says unhealthy version evidence rejects the launch; the PRD's own Risks say "instead of decoding blind". Fails as: wrong-TDD lock-in. Fix: the Feature pins a constant that holds the first line of cli-version.txt, an unhealthy `DriverHealth` that names both versions before authentication, and no runtime read of tests/fixtures; task 1 acceptance adds gemini_version_mismatch_unhealthy.

Blocking, settled by decision (Q1 and Q2 under "Decisions applied"):

- B3 [D Grounding, E Collisions, H Goal alignment] Quote: "the gemini executable on PATH (eligibility)", `eligibility: ... && command -v gemini`, "Record the output of `gemini --version`". The done AP 00014 host adapter routes Gemini through the GitHub Copilot CLI: agent-plugins `plugins/autopilot/scripts/gemini.py` says "The native Gemini CLI is discontinued; Gemini models run via `copilot --model`", pins `COPILOT_MODEL = "gemini-4-neon"` ("never `auto`, which may pick another vendor") and reads the session from `COPILOT_AGENT_SESSION_ID`; the plugin CHANGELOG records the switch (commit dd2794a, 2026-11-28). This machine has `copilot`, not `gemini`. Fails as: goal reversal (OVCAQ would build the native route the plugin dropped, while AP 00017 binds its receipts to the plugin's Gemini host identity), and on this machine the eligibility gate never passes, so the PRD never runs. The answer also settles `default_tiers`: native gemini can use Codex's reserved `default` literal and omit `-m` (agent-plugins `skills/work/references/gemini-integration.md`: "With no `-m`, the CLI uses its default model"); Copilot must pin a Gemini model. Settled by Q1.
- B4 [B Executability] `AgentDriver` requires `default_prompt(phase)`, and `test_exact_launch_and_default_prompt` in tests/drivers/test_conformance.py asserts it for every adapter; task 1 adds Gemini to that suite. docs/driver-protocol.md: the native prompt invokes the external skill `run-autopilot`, and "A different installed name requires an explicit verified phase prompt override". No Autopilot install for Gemini or Copilot is recorded; the plugin's Gemini adapter puts the whole job request in `-p`. Fails as: wrong-TDD lock-in (the test author invents a skill invocation). Settled by Q2.

Non-blocking:

- N1 [D Grounding] Quote: "document the Gemini driver in docs/operations.md". Provider contracts live in docs/driver-protocol.md ("## Codex exec contract"); docs/operations.md names no provider and points to the driver protocol reference. Fixed: the Phase 2 task and the tree name docs/driver-protocol.md.
- N2 [C Coherence] Quote: "Launch with stdin closed". `OwnedProcess.spawn` in src/ovcaq/runtime/process.py already starts every agent with stdin from `/dev/null`, and `LaunchSpec` has no stdin field. Fixed: the Feature says the shared runner does it, so nobody widens `LaunchSpec`.
- N3 [F Sizing] 4 task lines for a full provider adapter; the Codex adapter (done 00009) had 17 task lines and its per-task reviews reach task 30. `check-plan` stalls a loop-mode plan of 13 or more tasks here (over 8 planned at more than 3.0x). Fix: split Phase 1 task 1 into launch, decode and probe task lines, or add `plan_expansion: allow` (`rework_cap: 3` is already set).
- N4 [B Executability] captures.json has no pinned keys for the recorded version or the live/synthesized marker. Fix: mirror `tests/fixtures/codex/v1/provenance.json` (`cli_version`, `families[].source_kind`).
- N5 [B Executability] Quote: "no fixture holds an account identifier or home path". "Account identifier" has no definition. Fix: name the markers, at least those of `test_evidence_has_no_personal_paths_or_credentials` in tests/drivers/test_codex_fixtures.py.
- N6 [B, G Gaps] Quote: "gemini_host_probe ... is opt-in and records actual driver/provider/model/session evidence ... for AP 00017". Neither the opt-in switch nor the evidence location and shape is named. The same gap exists in 00059 (driver_identity_recorded) and 00060 (codex_gemini_managed).
- N7 [E Collisions, G Gaps] 00060 line 35 names 00069 for real-host certification. Drained first, 00060's codex_gemini_managed can only record unavailable, and no PRD runs it again after 00069 lands. Fix: 00069 Phase 2 runs 00060's canary once, or 00060 says the operator runs it after 00069.
- N8 [H Goal alignment] designs/autopilot-optional-supervision.md line 21 and agent-plugins design 00011 line 82 still say OV 00059 adds the Gemini driver. Fix: name OV 00069 and the Copilot route. Follow-up only; the design docs were not edited.
- N9 [C Coherence] The Integration layer names "Installed evidence and documentation", which is no Module (the same pattern is in 00059 and 00060).
- N10 [B Executability] The eligibility line checks the binary, not authentication. On an unauthenticated host the gate passes and the Phase 0 premise stops the PRD (a stall, not a skip). Fix: add a read-only check of the Copilot token variables that AP 00014 reads (COPILOT_GITHUB_TOKEN, GH_TOKEN, GITHUB_TOKEN) to `eligibility`.
- N11 [B Executability] After Q2, a phase route that names the gemini driver with no configured prompt reaches `default_prompt` only in `Supervisor._attempt` (src/ovcaq/runtime/supervisor.py), after preflight, so the `ValueError` ends the run there instead of at start. No process starts. Fix, if wanted: preflight resolves the prompt for each phase and turns the `ValueError` into a usage error.

Verdict for 00069: READY after the fixes and the Q1/Q2 rewrite (lens A re-run: headings in template order, 4 task lines, each with `Acceptance:`, frontmatter keys valid).

## Reshapes

- 00059: split the Gemini adapter (driver, CLI characterization, `tests/drivers/test_gemini.py`) into its own PRD ahead of routing and isolation, gated on the Gemini binary. Reason: separate subsystem, its own test surface, and the only part that needs an external tool.
- 00060: split the agoge push hold (`src/ovcaq/runtime/agoge_hold.py`, seven named scenarios) and the post-drain items (triage merge, drain headline, archived state) from supervision and recovery. Reason: loosely coupled, self-contained module, and the PRD is at the size where the plan gate stalls. Alternative: keep whole with `plan_expansion: allow`.
- 00061 / 00064: fix the order per the Blocking finding (prerequisite edit or move the wiring task). No renumber is needed if the DAG is extended.

## Gaps

- No PRD wires wave observations into the operations projection (see 00061 Blocking).
- The whole backlog waits on artifacts from other repos: AP 00021 controller (00058), AP00017 (00061), Tower00003 (00065). Nothing here is drainable today.
- Hold stub 00066 (429 reclassification, a deferred HIGH from 00063) stays parked while 00059 says "preserve 00063 default-tier/failure classification".
- The prior review's open gap stands: discovery topics without PRDs (public preview, end-to-end verification, operator experience, hold retriage). Recommend `/assess-evolution`. Not re-verified today.

## End state after this batch

With all seven done, OVCAQ is a headless package: the external controller is the single workflow writer, `state/` and `workflow/` are gone, jobs route across Codex, Claude and Gemini (through the Copilot CLI) with isolated contexts, supervision reconciles claims and processes, waves run and the operations API exposes them, and Textual/Rich are removed. Left open: the Non-blocking items above, chiefly the undefined AP 00017 evidence format (N6), the 00060 real-host canary that nothing re-runs after 00069 (N7) and the stale design-doc lines (N8). Still outside the batch: provisioning, cutover and release (held 00010, 00011, 00014).

## Frontmatter tuning

| PRD | suggestion | why |
|-----|------------|-----|
| 00060 | `plan_expansion: allow` | recorded as applied on 2026-10-25, absent today; largest PRD |
| 00064 | `catchup: force`, `rework_cap: 3`, `design_gate: user` | runs after 00058 rewrote `cli.py` and the TUI; public protocol another repo consumes |
| 00065 | `catchup: force` | three predecessors rewrite `cli.py`, `supervisor_cli.py` and the TUI |
| 00058-00061 | none | recognized keys only; values valid |

All frontmatter keys in the six PRDs are recognized names with valid values (checked by reading against create-prd's list, not with the live parser).

## Decisions applied

Apply pass 2026-12-10, limited to Blocking findings that need no author input (1 of 5).

- [00064] B Executability (Contract C not in the PRD): applied. Copied the five commands, the protocol-major 1 fields, the control request fields and the snapshot projections into the Feature "Versioned operations projection" Behavior. Checked against `agent-plugins/docs/dev/project-management/designs/00011-autopilot-standalone-design.md` lines 88-92. `ground_prd.py` after the edit: no new row for 00064 (2 `ok` citations), 1 blocking row left (00060 line 136). `check_links.py`: no row for 00064.
- [00059] B Executability, [00060] grounding + collisions, [00060] C Coherence, [00061] E/G order: not touched. Each needs the author.

Decision walk 2026-12-10 (the user decided D2-D5; an agent applied them):

- D2 [00059] Gemini split: applied. 00059 lost the Gemini characterization task, the Gemini driver, the Claude-free profile text, `src/ovcaq/drivers/gemini.py` and `tests/drivers/test_gemini.py` (tree and New symbols), and the codex_build_gemini_review and gemini_driver_conformance clauses and metric. Routing now covers Claude and Codex; the real host probe is Codex + Claude. New PRD `00069-gemini-driver-adapter-v1.md` (standard template) depends on 00059: Phase 0 records `gemini --version` in tests/fixtures/gemini/v1/cli-version.txt as the supported version and then characterizes at that version; a premise stops the task and reports on any interactive login; eligibility is `python3 tools/autopilot-prerequisites --prd 00069 && command -v gemini`. Tool commit 737127e adds `69: (59,)` to DEPENDENCIES and the test data. 00060's certification sentence now names 00059 (routing) and 00069 (Gemini adapter).
- D3 [00060] archived_state_has_no_home_paths: applied. Deleted from Test Strategy. Recorded for the controller as agent-plugins intake 00121 (`intake/new/00121-archived-state-repo-relative-paths/idea.md`, commit 92a605b on master; upstream took 00120 during the walk).
- D4 [00060] coherence: applied. Added Features "Drain headline" and "Post-drain triage synchronization" under Supervision. New Phase 1 task: Acceptance drain_headline_names_stalled_prds in tests/runtime/test_controller_supervision.py, module src/ovcaq/runtime/decision.py. The Phase 2 triage task's Acceptance now names post_drain_triage_sync in the same test file, module src/ovcaq/runtime/supervisor.py. No new file.
- D5 [00061, 00064] wave wiring: applied. 00061 now only emits wave_observation data: the Feature and Module no longer expose the public projection, and the Phase 2 task drops "through public commands" and wave_operator_parity. 00064 gains Phase 1 task 3 (Acceptance wave_operator_parity in tests/operations/test_projection.py), which wires src/ovcaq/runtime/wave_observation.py into projection.py and events.py; the file is in its tree, Feature Behavior and Module Observations, and the unavailable-until-producer rule stays. Tool commit 737127e sets `64: (58, 61)`; 00064's Foundation text now says 00058 and 00061 completed and no longer says it can run beside 00059/00060.
- Resolved with D2 and D5: the 00059 and 00061/00064 Reshapes and the first Gap.
- Checks after the walk: `ground_prd.py` over `backlog/`: 0 blocking, 0 unverified. `check_links.py`: 1 row under `backlog/` (00060 line 40, the pre-existing URL false positive), none in 00059, 00061, 00064 or 00069. Prerequisite tool tests (`tests/workflow_client/test_prerequisites*.py`, `test_contract_conformance.py`): 356 passed.
- Open Blocking after the walk: 0. The verdict then waited on two items: the 00069 review and the 00060 reshape. R1 below settled the reshape. The 00069 review (Findings, block "00069 (reviewed 2026-12-10)") fixed 2 Blocking findings and settled the other 2 through Q1 and Q2 below. Verdict: GO with 0 Blocking open, as on line 3.
- R1 [00060] reshape: decided by the agent (reversible PRD text): keep 00060 whole and restore `plan_expansion: allow` in its frontmatter. Reasons: the 2026-10-25 review already chose this for 00060; at 155 lines it is under create-prd's split rule of about 200; a split would add a full review cycle for one module. Rejected: the split of the agoge hold and post-drain items into a new PRD.

00069 review, 2026-12-10 (an agent applied the fixes that the evidence settles):

- B1 [00069] config.py and job_router.py vs the neutrality scan: applied. Task 1 registers the driver in `build_driver` only and keeps src/ovcaq/config.py unchanged; the Feature and task 2 say the Codex + Gemini profile is configured role routes and job_router.py names no provider; src/ovcaq/config.py left the tree.
- B2 [00069] version check: applied. The Feature pins a constant in src/ovcaq/drivers/gemini.py that holds the first line of cli-version.txt; `probe()` returns an unhealthy `DriverHealth` naming both versions before the authentication check; runtime never reads tests/fixtures. Task 1 acceptance adds gemini_version_mismatch_unhealthy.
- N1 [00069] driver documentation target: applied. The Phase 2 task and the tree name docs/driver-protocol.md instead of docs/operations.md.
- N2 [00069] stdin: applied. The Feature says the shared runner already closes stdin, so the driver adds no stdin handling.
- B3 and B4 [00069]: first recorded as Q1 and Q2; settled below. N4-N11: recorded only.
- N3 [00069] plan size: applied by the main session. `plan_expansion: allow` added to the frontmatter, as for 00060 (R1). The "stall" mechanism is likely here, because the comparable Codex adapter planned 17 tasks.
- Checks after the fixes: `ground_prd.py` over `backlog/`: 0 blocking, 0 unverified. `check_links.py`: 1 row under `backlog/` (00060 line 41, the known false positive), none in 00069. Lens A re-run on 00069: headings in template order, 4 task lines, each with `Acceptance:`.

Q1 and Q2, 2026-12-10: the main session decided both under the user's standing authorization for reversible PRD edits, following the recorded strategy of AP 00014 (agent-plugins `plugins/autopilot/scripts/gemini.py` line 3 and `plugins/autopilot/CHANGELOG.md` line 7, verified by the main session; `mise which gemini` fails on this machine). An agent applied them to 00069.

- Q1 [00069] Gemini route (B3): decided, Copilot CLI with a pinned Gemini model. Rejected: the native `gemini` CLI (discontinued per AP 00014, absent here) and a two-backend driver (two pins and fixture sets; a fallback hides which route ran). Applied: the Source line cites AP 00014's adapter at commit ae28c761 (host id gemini, binary copilot, model gemini-4-neon, session id from COPILOT_AGENT_SESSION_ID); eligibility ends in `command -v copilot`; the Problem Statement, Success Metrics, Capability, Feature (renamed "Copilot CLI characterization"), Module text, Foundation Layer, Phase 0 task, Phase 2 task and Risks name the Copilot CLI; Phase 0 records `copilot --version` in cli-version.txt and characterizes with `--model gemini-4-neon`; the premise stops on an interactive login or any other input. The driver keeps the name gemini; `[agents.gemini]` sets `command = ["copilot"]`; argv is the command, `-p` and `--model`; `default_tiers` maps both neutral keys to gemini-4-neon; `build_launch` raises `ValueError` for a resolved model that does not start with `gemini-`, tested by gemini_driver_refuses_non_gemini_model in tests/drivers/test_gemini.py (also a new Test Strategy error case); session identity is the COPILOT_AGENT_SESSION_ID value; B2's pinned-version rule now compares `copilot --version`; `FORBIDDEN_IMPORT_MARKERS` gains copilot beside gemini (no shared module names copilot today: `rg -l -i copilot` over src and tests is empty, control `rg -l -i codex` over src hits 3 files).
- Q2 [00069] default prompt (B4): decided, refuse. `default_prompt(phase)` raises `ValueError` for build, review and done; a Gemini launch needs a configured `[agents.gemini.prompts]` entry or a prompt from the controller job. Test: gemini_default_prompt_refused in tests/drivers/test_conformance.py; the shared suite keeps running Gemini's launch and decode cases. Rejected: a native skill invocation (no Autopilot install is recorded for Copilot) and bare handoff text (a phase without the skill).
- N8: follow-up only, design docs not edited. N11 added (the refusal surfaces after preflight).
- Checks after Q1 and Q2: `ground_prd.py` over `backlog/`: 0 blocking, 0 unverified. `check_links.py`: 1376 rows repo-wide, 1 under `backlog/` (00060 line 41, the known false positive), none in 00069. `python3 tools/autopilot-prerequisites --prd 00069`: exit 1, missing only "PRD 00059 is not in docs/dev/project-management/prds/done" (expected order gate). Lens A re-run on 00069: pass (131 lines).

## Skipped or unverified

- Steps 8-9 (interactive resolution, apply pass): report-only.
- External references not verified: AP 00012-00021, Tower 00001-00003, agoge PRD 00006, claude-autopilot 00371 and both GitHub URLs in 00060.
- Eligibility tool run for 00058 only; the other five gates were read from the tool source.
- Per-task 150K budget estimates were not computed.
- Frontmatter not parsed with the live autopilot parser.
- `done/` and `hold/` PRDs were inventoried by name, not read. "Not already implemented" rests on file absence (`src/ovcaq/operations/`, `drivers/gemini.py`, `runtime/job_router.py`, `runtime/agoge_hold.py`, `runtime/waves.py`, `runtime/execution_store.py` do not exist).
- Lens H discovery traceability: the PRDs cite the design doc, not a discovery doc; the discovery files were not read.
- Gemini availability was measured in this session's shell only.
- README not read as a goal source (AGENTS.md, project capsule, design doc and git log were).
- 00069 review: the claim that the native Gemini CLI is discontinued comes from the agent-plugins source and changelog, not from an upstream source. No Gemini or Copilot command was run, so no CLI behavior (login, version output, default model) was observed. Warden and Seatbelt behavior for `gemini` or `copilot` in the loop was not checked. The prerequisite tool ran for 00069 only in this pass.
