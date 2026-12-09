---
name: sdlc-qa
description: Plan and execute proportionate QA for an approved ClickUp/Jira task or authorized GitHub issue. Use after implementation and before final review or pull request completion.
argument-hint: "[task identifier or issue number]"
---

# QA

Follow [../../sdlc/SDLC.md](../../sdlc/SDLC.md) and check [../../sdlc/error.md](../../sdlc/error.md).

Only in lane mode (see [../../sdlc/lane-mode.md](../../sdlc/lane-mode.md) for when it is active), also apply that file; in every other session ignore it.

Run as the `qa` agent from [../../sdlc/agents.yml](../../sdlc/agents.yml) when dispatched (including via `agent-run`).

Derive QA cases from the acceptance criteria in the approved `design.md`. Use synthetic data and state which environment is used.

**Dev before the PR.** When a dev environment exists, run the change there before the pull request is opened, not during its review, and include the cases from the design's "Rollout and failures" section (missing config, cached config, required values from external systems). Record the result in `evidence.md`; if dev was not reachable, record that limitation. Deploying to dev follows the owner's approval rules.

## Validation surface

- **API:** run `curl` or an equivalent HTTP client in a user-visible terminal. Record request intent, status, sanitized response, and relevant authorization or tenant cases.
- **UI/E2E:** use a visible Chrome or Brave session. Exercise approved cases at desktop and mobile widths when responsive UI changed. Capture relevant screenshots and console/network outcomes.
- **Other work:** use an approved proportionate check, such as a job invocation, contract test, migration verification, or command-line result. Do not fabricate browser evidence.

For UI/E2E, run three iterations: the first full execution, a blind second execution in a fresh `qa` session (the same agent is fine; do not switch to Claude just to be "opposite"), and a third confirmation run that reproduces reported failures. Do not substitute headless execution for the visible browser path by default. If a fresh session or browser is unavailable, record the limitation instead of claiming an equivalent run.

Classify a failure as confirmed only when it recurs in at least two iterations. Record one-off failures as flaky and disagreeing runs as divergent. Summarize the evidence for the task/issue without exposing sensitive data.

AWS, secrets, and data follow the [safety rules](../../sdlc/SDLC.md#safety-rules). Record QA cases and results in `evidence.md`; do not create a separate QA file. Keep it out of commits.
