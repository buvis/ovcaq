---
default_model: opus
model_tier_rationale: Provider CLI characterization, cancellation and failure classification require judgment.
lane: full
rework_cap: 3
catchup: force
plan_expansion: allow
eligibility: python3 tools/autopilot-prerequisites --prd 00069 && command -v copilot
---
# OVCAQ Gemini driver adapter

Source: [three-layer design](../../designs/autopilot-optional-supervision.md). Split from OV 00059 on 2026-12-10 by the [backlog review](../../audit-results/backlog-review-2026-12-10.md). Gemini route: AP 00014's [Gemini host adapter](https://github.com/buvis/agent-plugins/blob/ae28c761f699af9553ca91f514e3e758970b9b9c/plugins/autopilot/scripts/gemini.py) (host id gemini, binary copilot, model gemini-4-neon, session id from COPILOT_AGENT_SESSION_ID). Planning only; no publication, live installation, source retirement or hold activation.

## Overview

### Problem Statement
Claude-free completion requires a real Gemini route. OV 00059 routes jobs over the drivers that exist today, Claude and Codex, so a Codex + Gemini profile has no second provider. The native Gemini CLI is discontinued; AP 00014 runs Gemini models through the GitHub Copilot CLI with a pinned Gemini model, and OVCAQ follows that route. No Copilot CLI version is recorded in this repo yet, so the adapter must be built from a recorded version, not from an assumed one.

### Target Users
Users running Autopilot independently or through headless OVCAQ, and maintainers verifying the layer boundary.

### Success Metrics
codex_build_gemini_review and gemini_driver_conformance → Gemini takes the independent review role on OV 00059's routing, through the Copilot CLI version recorded in tests/fixtures/gemini/v1/cli-version.txt and the pinned model `gemini-4-neon`. Named edge/error scenarios must also pass; real-host support requires separate probe evidence.

## Functional Decomposition

### Capability: Characterization
Freeze the supported Copilot CLI version and its observed behavior with the pinned Gemini model before any adapter code.

#### Feature: Copilot CLI characterization
- **Description**: Record the supported Copilot CLI version and its raw launch/event behavior with the pinned Gemini model as fixtures.
- **Inputs**: The copilot executable on PATH, the pinned model `gemini-4-neon`, a temporary project root and sanitized prompts.
- **Outputs**: tests/fixtures/gemini/v1/cli-version.txt (the supported version), tests/fixtures/gemini/v1/cli-help.txt and tests/fixtures/gemini/v1/captures.json (raw argv, stdout, stderr and exit code per family, with provenance).
- **Behavior**: Record the output of `copilot --version` in tests/fixtures/gemini/v1/cli-version.txt as the supported version, then characterize at that version with `--model gemini-4-neon`: invocation, authentication, session identity (the COPILOT_AGENT_SESSION_ID value the Copilot CLI exports to the session), raw events, cancellation and failure classes. Capture one family per shared failure class the recorded version can produce, plus healthy, cancelled and malformed families, and mark each family captured live or synthesized, as the Codex fixtures do. Each live launch spends Copilot credits. Premise: copilot authenticates without interaction. Run each copilot command with stdin closed and a bounded timeout; if any copilot command asks for an interactive login or any other input, stop and report, and record no fixture. Sanitize account identifiers, tokens and home paths before commit.

### Capability: Adapter
Run Gemini through the existing driver contract and OV 00059's routing.

#### Feature: Gemini driver and routing
- **Description**: Implement the Gemini driver on the Copilot CLI and route the Claude-free Codex + Gemini profile.
- **Inputs**: Validated route and launch specification from OV 00059's router, the recorded fixtures and configured models/effort.
- **Outputs**: Shell-free argv, normalized observations with raw evidence, failure classes in the shared vocabulary.
- **Behavior**: Implement `AgentDriver` for Gemini under the driver name gemini (AP 00014 kept host id gemini) and register it in `build_driver`. Agent settings stay generic: `agent_settings` reads the `[agents.gemini]` table with no change to src/ovcaq/config.py; that table sets `command = ["copilot"]`, because `agent_settings` defaults the command to the agent name and no gemini executable is used. The launch argv is the configured command, `-p` with the prompt and `--model` with the resolved model, as AP 00014's adapter builds it; any other flag comes from cli-help.txt. `default_tiers` maps `standard` and `deep` to `gemini-4-neon`. `build_launch` raises `ValueError` and launches nothing when the resolved model does not start with `gemini-` (for example `auto`, or a Claude or GPT model that Copilot also serves); no reserved literal omits `--model`, because Copilot could then pick another vendor. `default_prompt(phase)` raises `ValueError` for build, review and done: no Autopilot skill install is recorded for Copilot, so a Gemini launch needs a configured `[agents.gemini.prompts]` entry or a prompt from the controller job. Session identity is the COPILOT_AGENT_SESSION_ID value, read where characterization recorded it; a session whose id cannot be read stays unknown, never invented. The driver's provider identity is gemini, from its model family, not the copilot binary, so Gemini counts as its own provider in OV 00059's diversity preflight. Gemini supplies the independent doubt voice, including Eve when required; remaining controller-resolved roles use isolated Codex or Gemini sessions. The Codex + Gemini profile is configured role routes; src/ovcaq/runtime/job_router.py names no provider. No Claude fallback in this profile: an unavailable Gemini refuses the profile. A pinned constant in src/ovcaq/drivers/gemini.py holds the first line of tests/fixtures/gemini/v1/cli-version.txt; `probe()` compares the first line of the installed `copilot --version` output with it and, on a mismatch, returns an unhealthy `DriverHealth` that names the observed and pinned versions before any authentication check, as `CodexDriver.probe` does. Runtime code never reads tests/fixtures (the wheel ships only src/ovcaq). The shared runner already launches every agent with stdin closed (src/ovcaq/runtime/process.py), so a login prompt fails as an authentication failure instead of a wait. Unknown events degrade to raw-only observations; unsupported telemetry stays unknown. Provider identifiers stay in src/ovcaq/drivers/gemini.py, src/ovcaq/drivers/edge.py and tests: tests/drivers/test_neutrality.py scans src/ovcaq/*.py and src/ovcaq/runtime.

## Structural Decomposition

### Repository Structure

```text
tests/fixtures/gemini/v1/cli-version.txt
tests/fixtures/gemini/v1/cli-help.txt
tests/fixtures/gemini/v1/captures.json
tests/drivers/test_gemini_fixtures.py
src/ovcaq/drivers/gemini.py
src/ovcaq/drivers/edge.py
src/ovcaq/runtime/job_router.py
tests/fixtures/gemini/v1/fake_gemini.py
tests/drivers/test_gemini.py
tests/drivers/test_conformance.py
tests/drivers/test_neutrality.py
tests/runtime/test_job_routes.py
docs/driver-protocol.md
CHANGELOG.md
```

### Module: Characterization
- **Maps to capability**: Characterization
- **Responsibility**: Freeze the supported Copilot CLI version and its observed behavior with the pinned Gemini model before any adapter code.
- **Exports**: The recorded version, help output and raw capture families with provenance.
New symbols: `tests/fixtures/gemini/v1/cli-version.txt`, `tests/fixtures/gemini/v1/cli-help.txt`, `tests/fixtures/gemini/v1/captures.json`, `tests/drivers/test_gemini_fixtures.py`

### Module: Adapter
- **Maps to capability**: Adapter
- **Responsibility**: Run Gemini through the existing driver contract and OV 00059's routing.
- **Exports**: The Gemini driver, its registration and the Claude-free Codex + Gemini route.
New symbols: `src/ovcaq/drivers/gemini.py`, `tests/fixtures/gemini/v1/fake_gemini.py`, `tests/drivers/test_gemini.py`

## Dependency Graph

### Foundation Layer (Phase 0)
OV 00059 completed (therefore 00058 and 00063), and the copilot executable on PATH (eligibility). OV 00059 creates src/ovcaq/runtime/job_router.py and tests/runtime/test_job_routes.py; recheck them after its merge. No controller or plugin change. Synthetic roles and fake drivers keep core free of plugin content. All workflow, process and git tests use temporary roots; never the implementation batch's state. These interfaces are chosen design requirements, not claims that they already exist.
- **Characterization**: Depends on the prerequisites above.

### Core Layer (Phase 1)
- **Adapter**: Depends on Characterization and the explicit task order below.

### Integration Layer (Phase 2)
- **Installed evidence and documentation**: Depends on Adapter.

## Implementation Phases

### Phase 0: Foundation
**Goal**: Record the supported version and freeze raw inputs.

**Tasks**:
- [ ] Record the output of `copilot --version` in tests/fixtures/gemini/v1/cli-version.txt as the supported version, then characterize at that version with `--model gemini-4-neon`: invocation and help (tests/fixtures/gemini/v1/cli-help.txt), authentication, session identity (COPILOT_AGENT_SESSION_ID), raw events, cancellation and failure classes (tests/fixtures/gemini/v1/captures.json). Premise: copilot authenticates without interaction; run each copilot command with stdin closed and a bounded timeout, and if any copilot command asks for an interactive login or any other input, stop and report and record no fixture. (depends on: declared prerequisites) — Acceptance: gemini_fixture_provenance in tests/drivers/test_gemini_fixtures.py checks that cli-version.txt is not empty and matches the version in captures.json, that every live family records the model gemini-4-neon, that every family is marked captured live or synthesized, and that no fixture holds an account identifier, token or home path.

**Exit Criteria**: Named task scenarios pass. Recheck observed-state premises; preserve already-satisfied behavior, skip and report conflicting edits.

### Phase 1: Core
**Goal**: Implement the Gemini driver and its route.

**Tasks**:
- [ ] Implement the Gemini driver in src/ovcaq/drivers/gemini.py and register it in `build_driver` (src/ovcaq/drivers/edge.py); src/ovcaq/config.py stays unchanged and names no provider. (depends on: Phase 0) — Acceptance: gemini_driver_conformance in tests/drivers/test_gemini.py verifies argv/model/effort, session identity, events, cancellation and failure classes against captures.json; gemini_unknown_event_raw_only, gemini_interactive_login_fails_fast and gemini_version_mismatch_unhealthy pass (with tests/fixtures/gemini/v1/fake_gemini.py printing the first line of cli-version.txt the version check passes; with any other first line `probe()` is unhealthy before the authentication check); gemini_driver_refuses_non_gemini_model in tests/drivers/test_gemini.py asserts that `build_launch` raises `ValueError` for a resolved model that does not start with `gemini-` (`auto`, a Claude model, a GPT model) and that `default_tiers` maps both neutral keys to `gemini-4-neon`; gemini_default_prompt_refused in tests/drivers/test_conformance.py asserts that `default_prompt(phase)` raises `ValueError` for build, review and done, while the shared suite runs Gemini's launch and decode cases through tests/fixtures/gemini/v1/fake_gemini.py; `FORBIDDEN_IMPORT_MARKERS` in tests/drivers/test_neutrality.py includes gemini and copilot and the neutrality tests pass.
- [ ] Route the Claude-free Codex + Gemini profile through src/ovcaq/runtime/job_router.py, which stays provider-neutral: the profile is configured role routes, and no provider name enters the router. (depends on: Phase 1 task 1) — Acceptance: codex_build_gemini_review and claude_free_profile_has_no_claude_fallback in tests/runtime/test_job_routes.py: Codex builds, a fresh Gemini session takes the independent doubt role (Eve included when required), and an unavailable Gemini refuses the profile with no Claude fallback.

**Exit Criteria**: Named task scenarios pass. Recheck observed-state premises; preserve already-satisfied behavior, skip and report conflicting edits.

### Phase 2: Integration
**Goal**: Prove installed behavior and record evidence.

**Tasks**:
- [ ] Exercise a real Codex + Gemini host probe when available and document the Gemini driver contract in docs/driver-protocol.md, beside the Codex exec contract, including the `[agents.gemini]` command and prompt configuration. (depends on: Phase 1) — Acceptance: gemini_host_probe in tests/drivers/test_gemini.py is opt-in and records actual driver/provider/model/session evidence (model gemini-4-neon, COPILOT_AGENT_SESSION_ID session) and the installed Copilot CLI version for AP 00017; a host whose version differs from cli-version.txt, or that is not authenticated, stays uncertified and cannot satisfy cutover. Ordinary CI needs no provider credentials.

**Exit Criteria**: Named integration scenarios and `./tools/check` pass. Generated CLI documentation matches the parser; no hold is released.

## Test Strategy

### Critical Scenarios
- **Happy path**: codex_build_gemini_review → Codex builds and a fresh Gemini session reviews through OV 00059's routing.
- **Edge case**: gemini_unknown_event_raw_only → an event the recorded version did not show degrades to a raw-only observation and supervision continues.
- **Error case**: gemini_interactive_login_fails_fast → a login prompt fails as an authentication failure, never a wait.
- **Error case**: claude_free_profile_has_no_claude_fallback → with Gemini unavailable, the Claude-free profile refuses to start.
- **Error case**: gemini_driver_refuses_non_gemini_model → a gemini route that resolves to a non-Gemini model fails before any process starts.

## Risks

- The supported version is what `copilot --version` printed at characterization. A later CLI can change argv or events; the version check makes the driver unhealthy instead of decoding blind.
- An interactive login or any other prompt is an unattended hang. Characterization stops and reports; the driver fails fast.
- Copilot also serves non-Gemini models. The model check refuses them, so the Claude-free profile cannot run a Claude or GPT model under the gemini driver.
- Every live Copilot launch spends Copilot credits; ordinary CI uses the fake.
- Native sessions must be proved by supported driver identity, not agent declarations.
