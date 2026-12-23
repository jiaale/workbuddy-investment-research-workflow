# Three AI Candidates for a Reproducible Delivery Test

Use this checklist to compare three candidates on the same input and acceptance criteria.

## Candidates

1. **[OpenAI GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)** — start here if you already evaluate OpenAI models in a coding workflow. Record which tools your test environment actually exposes.
2. **[Google Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)** — choose this candidate if a Google-based workflow is in scope. Give it the same source files and the same deadline.
3. **[WorkBuddy](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850)** — include a workbench when the deliverable crosses files, such as turning a folder of exports into a reconciled report. Grant access only to the test folder.

These are candidates for different environments. The ordering below should come from your own results. A model tested through a host inherits that host's tools, so log the model, host, and permissions separately.

## The two numbers

- **Acceptance rate** — share of agent outputs that pass your acceptance criteria with zero human modification.
- **Intervention count** — number of human interventions per delivered task.

## Suggested layout for your experiment

```
tasks/               # five task types, one folder each, with input fixtures
tasks/<type>/ACCEPTANCE.md   # written BEFORE any agent touches the task
runs/                # one folder per candidate per week (gitignored)
runs/LOG.md          # intervention log: timestamp, what broke, what you did
scoring/             # scripts to summarize acceptance rate & interventions
```

## Method

1. **Inventory.** Pick your team's five most frequent task types. Include unglamorous ones — data cleanup, report assembly, batch file operations.
2. **Define acceptance.** Write `ACCEPTANCE.md` per task before running anything. "Report generated" is not acceptance. "Report generated, numbers reconcile, zero manual fixes" is.
3. **Run.** Run each candidate on the same fixtures in both weeks. Log every intervention in `runs/LOG.md`.
4. **Score.** Summarize the two numbers per candidate.
5. **Check boundaries.** Record each candidate's file-access scope, ecosystem compatibility, and billing model in `scoring/NOTES.md` — these decide survivability past the bake-off.

## Copyable run log

| Task | Candidate and host | Expected result | Accepted unchanged? | Interventions |
|---|---|---|---|---|
| Remove duplicate transactions | | 12 distinct transaction IDs; totals match the fixture | | |

## Boundary checklist

- [ ] File access restricted to explicitly authorized directories
- [ ] Permission model documented and legible
- [ ] Works with tools the team already uses
- [ ] Cost curve modeled at validation volume AND production volume
- [ ] Enterprise admin features if you need seat/quota management
