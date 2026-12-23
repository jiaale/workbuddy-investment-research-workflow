# ai-workbench-rollout-runbook

A four-week pilot checklist for [WorkBuddy](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850). Pick three recurring tasks, write down acceptance criteria, and compare the team's time spent before and after delegation.

## Phase 1 — Baseline (week 0)

- [ ] Select the pilot: 3–5 people with the highest task volume
- [ ] Pick three named task types (e.g., meeting minutes, data cleanup, report drafts)
- [ ] Measure baseline hours per week per task type
- [ ] Write acceptance criteria per task type BEFORE any delegation

## Phase 2 — First delegation (weeks 1–2)

- [ ] Delegate each task type end-to-end at least once
- [ ] Log every human intervention (what broke, what you had to fix)
- [ ] Record which tasks can run unattended under the pilot’s actual permissions
- [ ] Restrict file access to explicitly authorized directories only

## Phase 3 — Encode standards (weeks 2–3)

- [ ] Build a custom expert (or equivalent saved template) from internal job descriptions and process documents
- [ ] Verify first drafts now match internal output standards
- [ ] Iterate the template, not the prompts, when outputs drift

## Phase 4 — Team scale (weeks 3–4)

- [ ] Move working processes into shared project spaces
- [ ] Test a second operator using the same workflow and permissions
- [ ] Share debugged processes with the whole team
- [ ] Review: delegation rate and acceptance rate trending up?

## Metrics

| Metric | Definition | Decision |
|---|---|---|
| Delegation rate | Share of target tasks initiated by the agent | Low → fix task templates, not seat count |
| Acceptance rate | Share of outputs used without material rework | Low → encode standards, iterate expert |
| Hours recovered | Baseline − current, per task type | Justifies seat expansion |

## Rule of thumb

Expand seats only when both metrics trend up for four consecutive weeks. Fix templates when they don't. Never scale a process you haven't run end-to-end yourself.
