# Manajio plugin for Claude Code

Work with your Manajio **Meet, Task, and Goals** data from Claude Code, through Manajio AI (the `one-manajio-ai` MCP server).

## Install

```bash
claude plugin marketplace add HUMPLUS-IT/manajio-claude-plugin
claude plugin install manajio@manajio
```

Then in Claude Code run `/mcp`, pick **plugin:manajio:ai**, and choose **Authenticate**. Your browser opens Manajio AI: sign in with **Sign in with Manajio** (your Meet account) and approve the access on the consent page. You can also paste a Manajio personal token there instead.

## What's inside

| Component | What it does |
|---|---|
| MCP server `ai` (shown as `plugin:manajio:ai`) | Tools for meetings, workspaces and tasks, goals and KPIs, project memory, company documents, recent activity, and memory, plus proposals to create or change data |
| Skill `assistant` (`manajio:assistant`) | Guides Claude to the right tool, and makes sure every change is a proposal you approve first |
| `/manajio:brief [days]` | Briefing: tasks due, meeting decisions, goal progress |
| `/manajio:task <title> [due] [assignee]` | Proposes a new task, including the project when it does not exist yet |
| `/manajio:record <file or link> [title]` | Adds a meeting recording to Meet: upload a file from your computer (single-use link), import from a link, or get the recording page |
| `/manajio:project-setup` | Describe your company or team: Claude proposes the org structure and company profile for the project, then a goal |

## Writing data

Claude never changes Manajio data on its own. Each change is proposed first (`propose_*`), shown to you, and only runs after you approve it in the chat:

- **Task:** create a project, create one or many tasks, update a task, add a comment. Members and roles (inviting, removing, changing roles) are managed in the Manajio apps, never by Claude.
- **Goals:** set the org structure and company profile (told in chat, or uploaded as a file), create a goal, generate it with AI, edit its brief, record a KPI realization. Approving a goal stays in the Goals app.
- **Meet:** import or upload recordings.
- **Knowledge:** save a document written in the chat, or upload one, so it can be searched later.

Data is limited to what the signed-in user can see in Manajio.

## Server

The plugin connects to the Manajio AI MCP server at `https://ai.manajio.com/mcp`.

## Data & privacy

Nothing runs on your machine: the plugin is configuration only (an HTTP MCP server, a skill and slash commands). Tool arguments, your Manajio sign-in token and any file you choose to upload go to `https://ai.manajio.com` over HTTPS. Full details are in [plugins/manajio/README.md](plugins/manajio/README.md#data--privacy).

[Privacy policy](https://manajio.com/privacy-policy) · [Terms](https://manajio.com/terms-and-conditions) · [Support](https://ai.manajio.com/support)

## License

MIT, see [LICENSE](LICENSE).
