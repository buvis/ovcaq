# Plan for master

- [ ] Run PRD 00071 worktree-itinerary (waiting for PRDs 00058 and 00061)
   Why: discovery 00070 (worktree plan as an OVCAQ work source).
   Do: run `/autopilot:run-autopilot` on PRD 00071.
   Check: PRD 00071 is in `prds/done/`.
   Order: its eligibility check needs PRDs 00058 and 00061 in `prds/done/`.
- [ ] Let OVCAQ tick plan steps (waiting for PRD 00071)
   Why: rule 7 of the plan format lets only the working session change a plan.
   Do: in `~/.config/herdr-app/docs/worktree-plan.md`, allow the orchestrator
   that launched the session too, and say which of the two ticks a step.
   Check: rule 7 names the orchestrator.
   Order: the rule describes behavior that PRD 00071 delivers.
