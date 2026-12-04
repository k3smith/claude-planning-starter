# Tasks

`tasks.csv` is the single list of open and recent tasks. Claude reads it fresh before any planning, and proposes edits for you to approve (or makes them directly if you have allowed that in project memory).

| Column | Meaning |
| --- | --- |
| `id` | Stable ID: T01, T02, ... Never reuse an ID |
| `task` | Short outcome, written so "done" is obvious |
| `owner` | First name, or "Me" for yourself, or "Claude" |
| `status` | Not started / In progress / Blocked / Done / Dropped |
| `depends_on` | IDs that must be Done first, separated by `;` |
| `target` | Target date, YYYY-MM-DD |
| `area` | e.g. Research, Teaching, Service, Funding, Lab |
| `notes` | Dated notes, newest first: "2027-01-15: draft sent for review" |

For anything bigger than a few hours, write a brief in `briefs/` from `templates/task-brief.md` and put its file name in `notes`.

The rows in `tasks.csv` are fictional examples. Replace them.
