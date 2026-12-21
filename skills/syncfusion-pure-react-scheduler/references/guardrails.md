# Guardrails: Verification Gates for Scheduler Work

These gates come from the Guardrails skill (adewale/guardrails-skill) and are applied to Scheduler work. They sit **alongside** the Scheduler-specific gates in `SKILL.md` (scope containment, API grounding, field mapping). `SKILL.md` gates decide *what is allowed to be written*; the gates here decide *when work may be called done* and *what to do when stuck*.

## Contents

- [Discover, don't impose](#discover-dont-impose)
- [Session start](#session-start)
- [Stop gate: evidence before "done"](#stop-gate-evidence-before-done)
- [Thrashing circuit breaker](#thrashing-circuit-breaker)
- [Diagnostics for Scheduler problems](#diagnostics-for-scheduler-problems)
- [Commit gate](#commit-gate)
- [Config protection](#config-protection)
- [High-risk action gating](#high-risk-action-gating)
- [Lessons learned](#lessons-learned)
- [Handoff report](#handoff-report)

## Discover, don't impose

Use the project's existing runner, linter, formatter, type checker and test setup (inspect `package.json` scripts, Makefile, CI workflow, README). Do not add a second toolchain next to it, and do not switch tools or frameworks without the user's approval. Only if no runner exists, create one with the project's native tooling; it must exit non-zero on failure.

## Session start

Before touching code:

- Record the git state (HEAD SHA, working-tree status) as a baseline.
- Find the existing checks (config files, CI, test directories) and decide which apply.
- Read existing tests to learn their naming, structure and assertion style, then match them.
- Read `LESSONS_LEARNED.md` if it exists and apply it.
- If `script/agent-tools/` exists, read its descriptions to see which diagnostic tools earlier sessions left.

## Stop gate: evidence before "done"

Do not declare success without verification. Give a decision with evidence, not just a label.

- **ALLOW** only when the fast check passed (format, lint, typecheck, unit tests as the project defines them) and the changed code is covered.
- **BLOCK** when the fast check is missing or failed, production code changed without matching tests, or the circuit breaker was skipped.
- Cite: the fast-check command and its status, the production files changed, the tests changed (or why none), and the next action required.

After the fast check passes, check the task list. If planned items remain and you are not blocked, continue; hand off only when everything is done, the circuit breaker fired, or context is running out (commit finished slices and report what remains). Work in slices of 1–3 production files plus tests and verify each slice.

## Thrashing circuit breaker

If the fast check fails and the same fix was already tried twice, do not try a third direct fix.

1. **Attempt 1 fails:** try a direct fix.
2. **Attempt 2 fails:** stop. Re-read the reference file that owns the API, then build a diagnostic tool or write a notation (see below). Two failures mean the model of the problem is wrong, and re-reading the same code reproduces the same wrong model.
3. **Attempt 3 fails (with the diagnostic):** stop entirely and report to the user: what fails, what was tried, what the diagnostic showed, why it is not converging.

The breaker resets when the user gives new direction. If the API you need is absent from this skill's files, treat it as an API-grounding gap and report it. Do not invent an API to break the loop.

## Diagnostics for Scheduler problems

Build scaffolding before coding when the problem has one of these shapes:

| Problem shape | Build |
| --- | --- |
| Changing a shared handler such as `onDataChangeStart`, a template function or a shared editor form | Call-site inventory: every place the handler or template is wired and what it does with the arguments |
| Event data renders nothing or in the wrong place | Data-flow trace with one sample record through field mapping, `eventSettings.fields`, timezone and view range |
| Many conditions in one handler (read-only, blocked time, overlap, recurrence, resource rules) | Decision matrix of the input combinations and the expected result of each |
| A reproducible failure that takes manual clicks | Reproduction script or a minimal component that fails in seconds; it often becomes a test |
| Same manual check run more than three times | Checker script saved in `script/agent-tools/` |

Write notations to a file so they survive the context window and can be shared with the user.

## Commit gate

Before any `git commit`:

- Run the full suite the project defines (fast check plus integration and any other layers it has). Block on failure.
- Scan staged files for secrets. License keys, API keys, tokens and connection strings never go into code, tests or docs (see [registering-license-keys.md](registering-license-keys.md)).
- Follow the project's commit message convention.
- **Reachability check:** the change must be wired in, not just correct. Is the new component imported and rendered? Is the route registered? Are the view components rendered as `<Scheduler>` children? Are the new props on the right component (Scheduler-level vs view-level)? Code nothing calls is a failure even when tests pass.
- **Bug-fix retrospective** (commits that fix a bug): answer three questions before committing. (1) Why did existing tests or checks miss it? (2) What artifact now prevents it, such as a test, type constraint, assertion or lint rule, not just a note? (3) Does the same pattern appear elsewhere? Fix or track the siblings. Block the commit if a question is unanswered.

## Config protection

Do not edit your own guardrail configuration to make a check pass: test scripts, lint, format or type config, CI definitions, pre-commit config and coverage thresholds. Fix the code instead. If the configuration really needs changing, propose it to the user.

## High-risk action gating

Stop and ask, even when the request seems to imply it, before:

- Destructive data operations, such as deleting events or records on a remote service, or adding a "delete all" action wired to the Scheduler's remote adaptor.
- Permission and access changes, such as auth rules, IAM policies or CORS on the endpoint that serves events.
- Deployment actions, such as pushing to production or triggering deploys.
- Bulk or irreversible operations, such as mass updates, migrations or force-pushes.
- Financial or billing changes.

Describe the operation and its blast radius, then wait for confirmation.

## Lessons learned

Keep a `LESSONS_LEARNED.md` in the project root and commit it. Append an entry after a guardrail failure that took several attempts, a non-obvious project convention (for example custom event field names or a non-default timezone policy), a surprising tool behavior, a deployment gap the tests missed, a bug-fix retrospective that found a detection gap, a thrashing episode, or a diagnostic tool that proved useful.

```markdown
### YYYY-MM-DD — [short title]
**Context:** What task was being performed.
**What happened:** The surprising behavior or failure.
**Resolution:** How it was resolved.
**Rule:** [One-line directive for future sessions.]
```

If a lesson reveals a missing guardrail, propose adding it; do not just document the workaround.

## Handoff report

When finishing, report what was verified, which layers were skipped and why, any security findings, and the coverage change. Do not present work as complete if any gate failed.
