# Claude Planning Starter

> **Early version (Dec 2026).** Feedback and suggestions welcome: open an issue.

A template for running your priorities, tasks and delegation with Claude as a chief of staff. You keep the source of truth in this Git repo (people, tasks, goals, data policy); Claude reads it, plans with you in a Claude project, remembers your decisions, and runs recurring scans on a schedule.

Setup takes about an hour. After that, the habit is a few minutes a day.

> **Before you add anything real,** read and adapt `SECURITY_AND_DATA_POLICY.md` to your institution. A private repo is not permission to store protected data.

## What's in the repo

| Path | Purpose |
| --- | --- |
| `PROJECT_INSTRUCTIONS.md` | Standing instructions you paste into your Claude project |
| `SECURITY_AND_DATA_POLICY.md` | What may and may not go into the project, memory and repo |
| `ROUTINE.md` | Your weekly rhythm, sources of truth and commit rules |
| `PROMPTS.md` | Ready-to-use chat prompts and scheduled-task prompts |
| `people/` | One profile per person you delegate to |
| `tasks/tasks.csv` | The single task list (owner, status, dependencies, target date) |
| `tasks/briefs/` | Full briefs for larger tasks |
| `strategy/priorities.md` | Your goals, capacity and what you will not do this year |
| `decisions/` | Approved decisions with reasons |
| `reviews/weekly/` | Weekly plans and reviews |
| `templates/` | Person profile, task brief, decision record, weekly review |

Everything named Alex, Project A, or T01 to T06 is a fictional example. Replace it.

## Setup

### 1. Get your own copy

**Option A: with GitHub (recommended)**

1. On this page, click **Use this template > Create a new repository**. **Don't click Fork:** a fork of a public repo stays public, so anything you fill in would be visible to everyone.
2. Make it **private**. Turn on two-factor authentication on your GitHub account.
3. Install the [Claude GitHub App](https://github.com/apps/claude/installations/select_target) and give it access to the new repo, so Claude can read it (and, if you allow it, commit to it).

**Option B: without GitHub (download the zip)**

1. [Download the zip](https://github.com/k3smith/claude-planning-starter/archive/refs/heads/main.zip) (or click the green **Code** button on this page, then **Download ZIP**).
2. Unzip it into a work folder (see the note on backups below before you choose where). Every file is plain text: open the `.md` files in any text editor (Notepad, TextEdit, VS Code) and `tasks/tasks.csv` in Excel or a text editor.
3. Give Claude access to the folder. Install the **Claude desktop app**, and when your project asks for your computer (or when you ask Claude to work in that folder), approve access to the unzipped folder. Claude can then read and edit the files directly, the same way it would commit to a repo.
4. What to know without GitHub:
   - Your computer needs to be on, with the desktop app running, whenever Claude reads or changes the files. That includes scheduled tasks that use them.
   - Pick **one** way to protect your files, not both:
     - **A cloud-synced folder** (OneDrive, Dropbox, Google Drive): unzip into it. You get backup, and OneDrive and Dropbox also keep earlier versions of each file. Don't add Git to a synced folder, because syncing can corrupt Git's internal files.
     - **A plain local folder with version history:** unzip outside any synced folder and ask Claude: *"Set up local version history in this folder and save a version after each change."* Claude runs Git on your computer for you; no GitHub account needed. Back up the folder the way you back up other work.
   - If you can't use the desktop app, upload the files to the project's **Context** instead. Claude then works from that copy: when something changes, ask for the updated file, save it over yours and upload it again.

### 2. Fill in the basics (about 30 minutes)

1. `SECURITY_AND_DATA_POLICY.md`: edit the "never store" list for your institution, sponsors and students.
2. `PROJECT_INSTRUCTIONS.md`: replace every `[BRACKETED]` placeholder.
3. `strategy/priorities.md`: three ranked goals, your capacity, and what you are not doing.
4. `people/`: one file per person you delegate to, from `templates/person-profile.md`. Delete `example-alex.md`.
5. `tasks/tasks.csv`: replace the example rows with your real open tasks. Rough is fine; Claude will help tidy it.

With GitHub, commit and push. Without it, just save the files.

### 3. Create the Claude project with standing instructions

1. In Claude (claude.ai/code or the desktop app), open **Projects** and click **New project**.
2. Name it (for example "Planning and Priorities"). Under **Context**, click **+** and add your new repo (or, without GitHub, connect or upload your folder). Leave the **Project coordinator** toggle on.
3. Open Project settings (gear icon) > **Memory > Project instructions** and paste everything below the line in `PROJECT_INSTRUCTIONS.md`.
4. In your claude.ai settings, make sure memory is turned on.

*Menu names change; if one has moved, search the Claude help center for "Claude projects". If your plan does not have projects with a coordinator, a regular Claude Project works too: paste the instructions into its custom instructions and add the repo files as project knowledge (you'll lose threads and scheduled tasks, but the planning habit still works).*

### 4. Connect the repo as the source of truth

The instructions tell Claude to read the repo fresh before planning. Test it in the project chat with **Prompt 1** in `PROMPTS.md`. Claude should list the files it read and what is still a placeholder. If it can't read the repo, check that the Claude GitHub App has access to it. (Without GitHub, Claude reads your connected folder or uploaded files. Tell it the same rule about which changes it may save without asking.)

Then decide how commits work (see "Commits" in `ROUTINE.md`) and tell Claude, for example: *"You may commit task-status updates I give you in chat. Everything else needs my OK."*

### 5. Use the project chat as your chief of staff, with threads for bigger work

- **Project chat** is the front desk: quick updates ("T03 done, T05 slipped to Friday"), "what should I do next?", triage, and status. Claude answers there directly.
- **Threads** are for anything bigger: a proposal draft, a literature scan, a task brief, a budget, code. Ask in the chat ("start a thread to draft the brief for T07") and the coordinator starts one. Each thread works on its own and reports back, so the chat stays readable.
- When a thread produces a document or sheet, review it there and correct it there.

### 6. Let project memory hold your decisions and preferences

Memory is shared by the chat and every thread, so you only explain something once.

- Say "remember that..." for anything lasting: "I don't take new review service this year", "Sam is on leave until March", "always give dates as MM/DD".
- Claude also saves decisions and corrections on its own when the instructions ask it to.
- Review it under Project settings > **Memory** now and then, and ask Claude to forget anything stale or anything that breaks your data policy.

Rule of thumb: **structured facts** (tasks, people, goals) live in the repo; **preferences and quick decisions** live in memory.

### 7. Set up scheduled recurring tasks

Scheduled tasks run a prompt on a timer, even when you are away, and drop the result into a doc, sheet or branch.

1. Ask in the project chat, for example: *"Set up a scheduled task every Sunday at 7:30 PM that runs the funding scan prompt in PROMPTS.md."* Or create one yourself from the project's **Scheduled tasks** tab, or at claude.ai/code/routines (**New task**, set **Trigger** to **Schedule**, pick the repo).
2. Click **Run now** once to test, then fix the prompt until the output is what you want.

Good starting set (prompts 7 to 9 in `PROMPTS.md`):

| Task | Schedule | Output |
| --- | --- | --- |
| Daily task view | Weekdays, early morning | Short doc: due, overdue, newly unblocked, stale |
| Funding scan | Weekly (for example Sunday evening) | New rows in a funding tracker sheet, plus top 3 |
| Field scan | 1st of each month | A notes file on a review branch |

Tips: pick an odd minute (7:38, not 7:30) since runs can start a few minutes late. Scheduled runs count toward your plan's usage. Remove connectors a task doesn't need.

### 8. Keep outputs as living docs and sheets

Ask for outputs as documents and spreadsheets, not long chat replies: weekly plans, task briefs and reports as docs; trackers, budgets and funding lists as sheets. You can edit them, share them and come back to them. Put links to them in `tasks/tasks.csv` notes so the repo stays the index.

### 9. Correct in the same chat

When something is wrong, say so right where it happened: *"No, Alex is at 10 hours now, not 20. Fix the plan."* Claude fixes the output and, for anything lasting, updates memory or proposes a repo change. Don't start over in a new chat; correcting in place is how the system learns your preferences.

## Your first week

1. **Day 1:** Prompt 1 (first session). Answer Claude's questions.
2. **Day 2:** Prompt 2 (weekly plan). Correct it until it is right.
3. **Daily:** one-line updates with Prompt 3.
4. **Day 3 to 5:** set up the daily task view and one scan.
5. **Friday:** Prompt 6 (planned vs done).

Start small. Add more scheduled tasks and more delegation only once the daily habit sticks.

## Ground rules worth keeping

- Claude drafts; you decide, assign and send.
- "Unknown" is not "on track". Ask Claude to say what it actually read.
- Review the repo and memory quarterly and remove what's stale.
