---
description: Set up a Manajio project from your story - org structure, company profile, then a goal
argument-hint: "<project name> [short story about the company/team]"
---

I want to set up a project in Manajio: $ARGUMENTS

1. **Project:** look for it with `list_workspaces`. If it does not exist, propose it with `propose_create_workspace` (use its `workspace_action_id` in the next steps).
2. **Ask me only what is missing:** who leads, which units/teams (and their sub-units), headcount, industry, product/service, market, main target. Do not make up anything I did not say.
3. **Org structure:** build the tree from my story, then `propose_set_org_structure`. Show the structure (indented) before asking for approval. If I have an org chart FILE, use `create_upload_link` with kind `org_structure` and run its `command`.
4. **Company profile:** `propose_set_company_profile` (industry, owner name, WhatsApp, profile as markdown). If I have a profile FILE, use `create_upload_link` with kind `company_profile`.
5. **Goal:** if I mention a target, `propose_create_goal` for this project (title, main goal, problem, plan).
6. **Show every proposal** and ask for **one** approval. Once I agree: run the project first, then the org structure, profile, and goal (`confirm_action` / `confirm_actions`).
7. **Report:** what was saved, with links, and whether the AI has started drafting the goal. I approve the goal myself in the Goals app.

If a tool you need is not available on the server, say which part cannot be done yet and continue with the rest. Answer in my language.
