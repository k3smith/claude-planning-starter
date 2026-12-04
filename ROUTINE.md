# Operating routine (template)

Adjust the days and times, then tell Claude in the project chat: "This is my routine. Remember it." Claude saves it to project memory.

| When | What | Who |
| --- | --- | --- |
| Any day | One chat message: done / slipped / new. Claude updates `tasks/tasks.csv` | You, Claude |
| Start of any planning session | Claude confirms every "In progress" task before planning | Claude |
| Weekday mornings (scheduled) | Daily task view: what is due, what slipped, what is now unblocked | Claude |
| Monday | Weekly plan in `reviews/weekly/` | Claude drafts, you correct |
| Friday | Planned vs done review | Claude drafts, you correct |
| Weekly (scheduled) | Funding scan, results added to the funding tracker | Claude |
| 1st of the month (scheduled) | Field scan: new work in your areas, proposed for your review | Claude |
| Quarterly | Portfolio review against `strategy/priorities.md`: keep, merge, delegate or drop | Claude drafts, you decide |

## Sources of truth

| What | Where |
| --- | --- |
| Tasks | `tasks/tasks.csv` (a spreadsheet view can be refreshed from it) |
| People and capacity | `people/` |
| Goals and limits | `strategy/priorities.md` |
| Decisions | `decisions/` |
| Preferences and quick decisions from chat | Project memory |
| Plans, briefs, reports | Documents Claude makes, linked from tasks |

## Commits

Decide once and tell Claude, so it saves it to memory. Common choices:

- **Safest:** Claude proposes changes; you approve each one before it commits.
- **Middle:** Claude commits routine task-status updates you gave it in chat; anything else waits for your OK.
- Scheduled tasks push to a branch (for example `field-scan-2027-01`) for you to review and merge, never straight to `main`.
