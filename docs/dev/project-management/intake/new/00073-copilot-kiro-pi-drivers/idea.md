# Drivers for Copilot, Kiro and Pi

Status: new. Recorded 2026-12-27 by an agent, after the person said "you forgot
we also have copilot, kiro and pi" about the failover list.

## Problem

PRD 00072 moves a session step to the next agent of `[itinerary] failover_agents`
at a usage limit. `build_driver` (`src/ovcaq/drivers/edge.py`) builds `claude` and
`codex` only, and PRD 00072 makes a name that it cannot build a configuration
error. So the list of the person is `["claude", "codex"]`
(`~/.config/ovcaq/config.toml`), and three agents that the person has are no
route: Copilot, Kiro and Pi. When Claude and Codex are both at a limit, a run
waits, though Kiro has usage of its own.

The Herdr plan runner has all five agents since 2026-12-27
(`~/.config/herdr-app/lib/plan-runner/agents.mjs` and `limits.mjs`; the rules are
in `~/.config/herdr-app/docs/plan-runner.md`, "A usage limit"). It is interim:
this item carries its findings to OVCAQ.

## Measured for the plan runner (this machine, 2026-12-27)

- **Launch.** `kiro-cli chat --trust-all-tools --model M --effort E "<words>"`.
  `copilot --allow-all --model M --reasoning-effort E --session-id <uuid> -i "<words>"`.
  `pi --model <provider>/<model> --thinking E "<words>"`. Each started a
  session with a first message of more than one line.
- **Limit of Copilot.** The record `~/.copilot/session-state/<uuid>/events.jsonl`
  has the event `session.error` with `errorType` `quota` (HTTP 402, "You have
  exceeded your monthly quota", seen live) or `rate_limit` (HTTP 429, from the
  text of the program 1.0.129, not seen live). The quota notice has no time: the
  month ends at the first of the next one, 00:00 UTC.
- **Limit of Kiro.** On the screen only, from the text of the program 2.37.1, not
  seen live: "You've reached your monthly usage limit" (also weekly, daily,
  hourly, or no period), "You've reached your overage limit", "You're using
  credits faster than your rate limit allows. Please wait up to 2 hours".
- **Limit of Pi.** On the screen only: a line `Error: <HTTP status> <words>` of
  its provider ("Error: 429 quota exceeded", seen live with a model of GitHub
  Copilot). 429 and 402 count as a limit; "402" for OpenRouter with no credits
  comes from its documentation. Pi keeps its last lines at the bottom of the
  terminal, with empty rows above.
- **Whose usage Pi takes.** The person, 2026-12-27: "why Pi would take from
  Copilot usage? Let Pi use either local models or my openrouter sub". So the
  models of Pi are `openrouter/<model>` or `llamacpp/<model>`, and a limit of Pi
  belongs to the provider, the first part of the name. A model of GitHub Copilot
  in Pi takes the usage of Copilot (both stopped in the same minute): do not
  count it as a route of its own.
- **Pi can be not ready.** OpenRouter was not logged in (`pi auth check --model
  <model>` gives exit 1; the login is `pi auth login openrouter --api-key`; the
  person logged in on 2026-12-28), and the llama.cpp server of the local models
  did not run (Pi says "Connection error"; `pi auth check` says "ready" all the
  same). A driver must check the provider before it counts Pi as a route. For a
  local model the check is the preflight of the `use-qwen` skill
  (`qwen-run.sh --approved-only --preflight`): it names the approved model that
  answers now, as `preflight: healthy (provider 'X', model 'Y')`.
- **The order of the routes.** The person, 2026-12-28: "pi is our most versatile
  harness now as it can work with local models and use openrouter. Local models
  use is unrestricted and preferred in case the task is likely to be completed
  by a local model without issues - make sure this is followed, it is important,
  it saves my money. Openrouter access is a fallback when we need to use a model
  otherwise not available due to limits being reached." So a local model in Pi
  is the first route for a small task (the `use-qwen` skill measured such models
  as trusted for work in one file), and a model of OpenRouter in Pi is the last
  route: only when a limit stops that model on each other agent. The plan runner
  has both rules since 2026-12-28: a level `local` below `light`, which its judge
  picks; a local session that does not finish is no failed try, and its step
  goes to `light`; Pi with OpenRouter is the last agent at a limit, also for a
  session that ran in Pi. Tried live: a typo step ran in Pi with
  Qwen4-35B-A3B on this machine in 42 seconds.
- **No default agent.** The person, 2026-12-28: "I'm noticing Claude being
  selected in all the cases. You seem biased". In the plan runner 9 of 9
  sessions went to Claude, because the prompt of its judge said "claude by
  default". Since that day the code decides, not a model: a step that names no
  agent goes to the next agent of a list in the settings (`turns`: claude and
  codex, the two agents that finished steps of a run), the state keeps the
  last one, and a locked agent loses its turn. Kiro stopped at its trust
  prompt in a new folder in the trial, as Codex and Claude do: a driver must
  expect that prompt for each agent. The judge names an agent only when the
  step needs that one. A routing rule of OVCAQ must not name a default agent
  either.
- **Effort of Kiro.** Its Claude models take `low`, `high` and `xhigh`. They
  refuse `medium` with a warning, and the call goes on.
- **Kiro with no tool.** `kiro-cli chat --no-interactive --trust-tools= --model M
  --effort E`, prompt on stdin, answer alone on stdout. A tool call is refused.
- **Not proven.** GitHub Copilot had no usage left, so no turn of Copilot ran:
  its model names passed its check, their efforts are not tried. Pi answered in
  one short turn with each OpenRouter pair of the runner (2026-12-28), and it
  finished one plan step with a model of this machine. No plan step ran in Pi
  with a model of OpenRouter.

## Options

1. One driver for each agent, Kiro first (recommended: Kiro and Pi have usage of
   their own, so each adds a route when Claude, Codex and GitHub Copilot are at a
   limit, and Kiro is logged in today).
   - Good: each driver gets its own characterization and fixtures, as Codex did.
   - Bad: three PRDs, and the Pi driver needs the two rules of "The order of the
     routes" above, which no other driver has.
   - Ugly: three programs that change their text and flags without notice.
2. One Copilot driver for two uses: this one and the Gemini driver of PRD 00069,
   which also runs the `copilot` binary.
   - Good: one place for the launch, the session id and the failure classes.
   - Bad: PRD 00069 pins the provider identity to the model family, so the
     driver needs that as a parameter.
   - Ugly: a change for one model family can break the other.
3. A driver from configuration (PRD 00012, generic driver API, on hold).
   - Good: a new agent needs no code.
   - Bad: limit detection differs for each agent (a record, or a screen), and
     configuration cannot say that.
   - Ugly: it makes the hold PRD a prerequisite of the failover.

When a driver is done, add its name to `failover_agents` in
`~/.config/ovcaq/config.toml`.

Check: a fixture test for each limit signal above, and a live trial where a step
moves from a locked agent to the new one at the same tier.
