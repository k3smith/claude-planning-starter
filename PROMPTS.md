# Prompts

Copy, adjust the bracketed parts, and paste. Prompts 1 to 6 go in the project chat. Prompts 7 to 9 are for scheduled tasks (see README step 6).

## 1. First session

> Read the connected repo: `PROJECT_INSTRUCTIONS.md`, `SECURITY_AND_DATA_POLICY.md`, `people/`, `tasks/tasks.csv` and `strategy/priorities.md`. Tell me exactly which files you could read and what is missing or still a placeholder. Then ask me the five questions you most need answered to run a useful first weekly plan. Save my answers to project memory.

## 2. Weekly plan (Monday)

> Plan my week. Read `tasks/tasks.csv`, `people/` and `strategy/priorities.md` fresh. My fixed blocks this week: [teaching Tue/Thu 10-12, ...]. Give me the top three priorities, conflicts, anything slipped or blocked, what to defer or decline, and decisions you need from me. Save it as a weekly review draft.

## 3. Quick update (any day)

> Update: T03 done. T05 slipped to [date] because [reason]. New: [task], owner [name], due [date].

## 4. Delegate

> I want to hand off [work]. Who on the team fits best given their profiles and current load? Draft a task brief from `templates/task-brief.md` for that person, and list what I need to decide before sending it.

## 5. Run the board

> Run the board on this decision: [question]. Facts: [facts]. Give separate views, show disagreement, then recommend. Draft a decision record but leave it Proposed.

## 6. Friday review

> Compare what we planned this week with what actually happened. Here is what I know: [notes]. List carryovers, stale tasks and anything to revisit, and propose the task file updates.

## 7. Scheduled: daily task view (weekdays, early morning)

> Read `tasks/tasks.csv` from [OWNER/REPO]. Produce a short daily view for [YOUR NAME]: (1) due today or overdue and not Done; (2) tasks that became unblocked because everything they depend on is Done; (3) In-progress tasks with no note in the last 14 days. Do not change any task. Update the daily-view document at [LINK] (or create it the first time and give me the link). Keep it under 200 words.

## 8. Scheduled: weekly funding scan

> Search current funding opportunities that fit the goals in `strategy/priorities.md` from [OWNER/REPO]. Agencies and sources to cover: [e.g. NSF, DoD BAAs, DOE, NIH, foundations, internal seed grants]. Topics: [your keywords]. Career stage and eligibility: [e.g. early-career faculty, US institution]. For each new call since the last scan: title, sponsor, link, deadline, award size, fit (high/medium/low) and one sentence on why. Add new rows to the funding tracker spreadsheet at [LINK] (do not duplicate rows already there), then post a summary of the top three.

## 9. Scheduled: monthly field scan (1st of the month)

> Scan new publications, preprints and announcements from the past month in [your fields and keywords]. Pick the 5 to 10 most relevant to the projects in `strategy/priorities.md` from [OWNER/REPO]. For each: citation with link, one-sentence finding, and which goal or project it affects. Write the result to `research-notes/field-scan-YYYY-MM.md` on a new branch `field-scan-YYYY-MM` and summarize. Do not merge.
