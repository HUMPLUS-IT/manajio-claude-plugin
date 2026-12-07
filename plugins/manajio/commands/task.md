---
description: Propose new tasks in Manajio Task (also from a meeting), approved first
argument-hint: "<task title, or 'from meeting <meeting name>'> [due YYYY-MM-DD] [assignee]"
---

I want to create a task in Manajio: $ARGUMENTS

1. **If I ask for tasks from a meeting:** get its action items with `ask_meetings` (assignee and deadline). Find the meeting's project with `list_projects` (field `name`), or use the meeting title.
2. **Find the matching project (workspace)** with `list_workspaces`:
   - A project with that name exists: use it.
   - Only one project makes sense: use it.
   - Several and ambiguous: ask me first.
   - **None matches:** do not tell me to create it. Propose a **new project** with `propose_create_workspace` (name = the Meet project name, or the meeting title).
3. **Check the assignees:** for an existing project, `list_project_members` shows who can be assigned. Use a member's exact name or email; a name from a meeting that is not a member → leave the assignee empty and tell me (or ask). A project that was only just proposed has only me as a member.
4. **Propose the tasks:** one task → `propose_create_task`; several (e.g. all action items of a meeting) → `propose_create_tasks` at once. Fill in the title, due date (YYYY-MM-DD), and assignee if known. For a project that was only just proposed, use its `workspace_action_id`.
5. **Show every proposal** (the new project if any, plus the task list) and ask for **one** approval.
6. **Once I clearly agree:** run `confirm_action` for the project proposal **first**, then for each task (or all at once with `confirm_actions`, project first). If I decline, call `reject_action` for those proposals.
7. **Report the result:**
   - `executed`: give the link.
   - `failed`: give the reason.
   - `confirmed`: the Manajio app will run it.

Answer in my language.
