# Triage handoff verification, 2026-11-28

Commit 6520467 added a supervisor requirement to PRD 00060. Its parent and the commit itself both failed on the Ubuntu CI runner. The process probe requires macOS. The run on 6520467 reported 730 failed, 7,458 passed, 54 skipped and 197 errors. The platform mismatch explains many failures. The remaining failures have not been classified. [Parent run](https://github.com/buvis/ovcaq/actions/runs/42115383397) and [PRD run](https://github.com/buvis/ovcaq/actions/runs/46194632003).

The local macOS agent sandbox denied process inspection during terminal tests. Neither run establishes a passing runtime baseline. The CI maintenance follow-up is to verify the current suite on a macOS runner with process inspection available. Linux support has its own [held PRD](../prds/hold/00013-linux-support-v1.md).

The six grounding findings reported against the supervisor PRD concerned two proposed status values and references to contracts owned by Autopilot and agoge. The revised PRD declares the statuses and links the external evidence. The managed triage behavior itself will be tested when implemented.
