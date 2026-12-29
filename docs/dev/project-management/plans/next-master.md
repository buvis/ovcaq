# Plan for master

- [ ] Run AP PRD 00021 controller-records in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00021-'`
   Why: PRD 00058 needs the installed AP 00021 controller. AP 00020 is in `prds/done/` on
   `origin/master` of agent-plugins (aeb783e0), so AP 00021 is eligible (measured 2026-12-25).
   Do: in buvis/agent-plugins, on an up-to-date `master` checkout, run AP PRD 00021.
   On 2026-12-25 the root checkout was on `feature/seatbelt-codex-review` and still showed
   00020 in `wip/`. Do not trust that copy.
   Check: the PRD is in `prds/done/`, the plugin is installed, and
   `plugins/autopilot/contracts/controller-conformance-v1.json` exists.
- [ ] Pin the controller artifact and contract bundle in ovcaq.toml (waiting for AP PRD 00021)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00021-'`
   Why: `tools/autopilot-prerequisites --prd 00058` reports both as missing. `ovcaq.toml` is absent.
   Do: set `[workflow]` `controller_artifact`, `controller_artifact_sha256`, `contract_bundle` and
   `contract_bundle_sha256`, as `docs/operations.md` describes. Use regular files, no symlinks.
   Check: `python3 tools/autopilot-prerequisites --prd 00058` prints `"ready": true`.
- [ ] Run PRD 00058 autopilot-workflow-extraction
   Why: PRDs 00059 and 00071 need it.
   Check: PRD 00058 is in `prds/done/`.
- [ ] Run PRD 00059 autopilot-mixed-driver-jobs
   Why: PRD 00060 needs it.
   Check: PRD 00059 is in `prds/done/`.
- [ ] Run PRD 00060 autopilot-supervisor-sync
   Why: PRD 00061 needs it.
   Check: PRD 00060 is in `prds/done/`.
- [ ] Run AP PRD 00116 custody-discharge in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00116-'`
   Why: AP PRD 00111 needs it. Its own need, AP 00020, is done.
   Check: the PRD is in `prds/done/` of agent-plugins.
- [ ] Run AP PRD 00111 triage-registry-publication in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00111-'`
   Why: AP PRD 00016 needs it.
   Check: the PRD is in `prds/done/` of agent-plugins.
- [ ] Run AP PRD 00016 controller-integration in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00016-'`
   Why: AP PRD 00017 needs it. It also needs AP 00021 (first step).
   Check: the PRD is in `prds/done/` of agent-plugins.
- [ ] Run AP PRD 00017 profile-conformance in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00017-'`
   Why: PRD 00061 needs the plugin conformance artifact that AP 00017 produces.
   Check: the PRD is in `prds/done/`, and `plugins/autopilot/contracts/plugin-conformance-v1.json`
   has `AP00017` in its `evidence` list.
- [ ] Pin the plugin artifact in ovcaq.toml (waiting for AP PRD 00017)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00017-'`
   Why: PRD 00061 has this gate.
   Do: set `[autopilot]` `plugin_artifact` and `plugin_artifact_sha256`.
   Check: `python3 tools/autopilot-prerequisites --prd 00061` prints `"ready": true`.
- [ ] Run PRD 00061 autopilot-wave-parity
   Why: PRD 00071 needs it.
   Check: PRD 00061 is in `prds/done/`.
- [ ] Run AP PRD 00118 loop-worktree-scope in agent-plugins (waiting for a session there)
   Wait check: `gh api 'repos/buvis/agent-plugins/contents/docs/dev/project-management/prds/done?ref=master' --jq '.[].name' | grep -q '^00118-'`
   Why: PRD 00071 asks the controller `select --prd <file>` before it enters a PRD. AP PRD 00118
   adds that command. Its own need, AP 00020, is done.
   Check: the PRD is in `prds/done/` of agent-plugins and the plugin is installed.
- [ ] Run PRD 00071 worktree-itinerary (waiting for PRDs 00058 and 00061)
   Wait check: `ls docs/dev/project-management/prds/done/00058-* docs/dev/project-management/prds/done/00061-* >/dev/null`
   Why: discovery 00070 (worktree plan as an OVCAQ work source).
   Do: run `/autopilot:run-autopilot` on PRD 00071.
   Check: PRD 00071 is in `prds/done/`.
   Order: its eligibility check needs PRDs 00058 and 00061 in `prds/done/`.
- [ ] Let OVCAQ tick plan steps (waiting for PRD 00071)
   Wait check: `ls docs/dev/project-management/prds/done/00071-* >/dev/null`
   Why: rule 7 of the plan format lets only the working session change a plan.
   Do: in `~/.config/herdr-app/docs/worktree-plan.md`, allow the orchestrator
   that launched the session too, and say which of the two ticks a step.
   Check: rule 7 names the orchestrator.
   Order: the rule describes behavior that PRD 00071 delivers.
