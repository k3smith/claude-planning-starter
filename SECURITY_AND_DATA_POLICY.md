# Security and data policy (template)

**Status:** TEMPLATE. Adapt to your institution, sponsors, contracts and applicable law **before adding any content**. This file does not certify any service as compliant. Check with your institution's IT security, privacy, export-control and research-compliance offices.

**Owner:** [YOUR NAME]. **Last reviewed:** [YYYY-MM-DD].

**Approved zone:** the Claude project, its project memory, and this GitHub repository. The same rules apply to all three. A private repo is not, by itself, permission to store anything.

## Core rules

1. **Names.** Project, sponsor, partner and program names may be used once the owner mentions them. The AI does not look up or infer names the owner has not given.
2. **People you delegate to.** Refer to team members by first name for tasking, staffing and mentoring. [Adjust: e.g. full names allowed for staff; first names only for students.]
3. **Never store [EDIT FOR YOUR CONTEXT]:**
   - Student grades, education records, IDs, accommodations, health or personal circumstances (FERPA in the US).
   - Formal performance evaluations, reference-letter content, disciplinary or HR matters.
   - Information about individual minors or human-subjects research participants.
   - Controlled technical data (CUI, ITAR/EAR export-controlled data, classified information), sponsor-proprietary documents, restricted datasets, or raw sponsored results.
   - Passwords, tokens, API keys, private links to restricted systems.
4. **No reconstruction.** Do not ask the AI to infer protected details from task names, timelines or other clues, and do not let it fill gaps with plausible confidential specifics.
5. **No direct access to sensitive systems.** Do not connect the AI to student-information systems, controlled research storage or restricted mailboxes.
6. **Human approval** for anything that leaves the approved zone: messages, assignments, edits to authoritative records.
7. **When unsure, leave it out** and ask the right office through approved channels, without pasting the disputed content into the AI.

## Intake checklist (before pasting, uploading or committing)

- [ ] No education records, evaluations or HR matters
- [ ] People referenced as this policy allows
- [ ] No information about individual minors or study participants
- [ ] No controlled, proprietary or restricted technical material
- [ ] No credentials or private links
- [ ] Still useful for planning without the protected detail

## Safe substitutions

| Instead of | Write |
| --- | --- |
| A student's grade or a performance review | Nothing; keep it out entirely |
| Full name plus ID on a task | "Sam: draft literature table, due 2027-02-01" |
| Sponsor technical documents | "Deliverable 3 drafted; awaiting sponsor review" |
| Export-controlled method details | "Method validation milestone pending" |
| Link to a restricted folder | "Owner to check in approved system" |

## Two zones

- **Approved zone (this project, memory, repo):** names you have mentioned, milestones, deadlines, funding status at the level you choose, first-name tasking, decision rationales without controlled detail.
- **Restricted zone (institution-approved systems only):** everything excluded above. Track a pointer such as `owner_follow_up_in_approved_system`, never the content or a sensitive path.

## If something slips through

Stop sharing, remove it from the repo, ask Claude to forget it (and check Project settings > Memory), and follow your institution's incident procedure. Deleting a Git commit does not remove it from clones, caches or backups.

## Housekeeping

Review the repo and project memory at least quarterly. Remove a person's tasking entries when they leave, keeping only what must stay (for example co-author lists).
