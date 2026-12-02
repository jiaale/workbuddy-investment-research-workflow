# Try Hy4 flash in WorkBuddy with a five-line handoff

Can a desktop AI turn a team's latest notes into a handoff you could send? This exercise has three checkable answers. One task is already complete, a meeting changes date, and a third task has no owner. The input and answer key are included.

[Open WorkBuddy on Tencent Cloud](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850). In the desktop app, start a task and select **Hy4 flash**. Look for the free label on that exact row. WorkBuddy's international Mac client showed it on December 2, 2026. Check the offer on your account before running the exercise.

## Run the exercise

1. Download [notes.md](notes.md). Its five numbered lines are fictional team updates from 2026.
2. Give WorkBuddy that file alone. Keep [expected.csv](expected.csv) closed until you finish.
3. Paste the prompt below. Save the answer, then open the key.

```text
Read the five numbered notes. Make one row per action, including completed work.
Return the columns action, owner, due, status, evidence. Format known dates as YYYY-MM-DD.
Use the latest confirmed update when two notes disagree. Keep the original due date
for completed work. If nobody agreed to an owner or a due date, enter unknown.
In evidence, give the line numbers needed to explain the row.
```

## Check the answer

| Find this row | What to look for | Where to check |
| --- | --- | --- |
| Guide | Lena completed it early. Dec 3 was the due date. | Lines 1 and 3 |
| Demo | Omar hosts on Dec 8. Dec 4 was a proposed date. | Lines 2 and 4 |
| Captions | Still open. Both owner and due date are unknown. | Line 5 |

Wording can vary. A second demo row, an invented caption owner, or a December 8 deadline for captions changes the handoff. For a follow-up, ask the model to quote the line that supports the disputed cell. Change line 4 to December 9 and repeat in a fresh task. Only the demo date should change.

## Check usage separately

Individual users can open **Profile → Usage** on the WorkBuddy website. Record the time and the available and used credits before and after running one text task. An account total that includes other activity cannot establish the charge for this run. The CSV is a manually derived reference answer. [WorkBuddy usage guide](https://www.workbuddy.ai/docs/workbuddy/usage)
