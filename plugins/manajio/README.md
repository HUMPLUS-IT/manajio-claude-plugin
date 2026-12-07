# Manajio plugin for Claude Code

![Manajio](assets/icon.png)

Work with your Manajio **Meet, Task, and Goals** data from Claude Code, through Manajio AI (the `one-manajio-ai` MCP server at `https://ai.manajio.com/mcp`). Ask about your meetings, tasks, goals and KPIs, company documents and recent activity, and let Claude propose changes that only run after you approve them.

## Install

```bash
claude plugin marketplace add HUMPLUS-IT/manajio-claude-plugin
claude plugin install manajio@manajio
```

Then run `/mcp`, pick **plugin:manajio:ai**, and choose **Authenticate**. Your browser opens Manajio AI: sign in with **Login dengan Manajio** (your Manajio Meet account) and approve the access on the consent page. You can also paste a Manajio personal token there instead.

## What's inside

| Component | What it does |
|---|---|
| MCP server `ai` (shown as `plugin:manajio:ai`) | Remote tools for meetings, projects and tasks, project members, goals and KPIs, project memory, company documents, recent activity and memory, plus proposals to create or change data |
| Skill `assistant` (`manajio:assistant`) | Guides Claude to the right tool, and makes sure every change is a proposal you approve first |
| `/manajio:brief [days]` | Briefing: tasks due, meeting decisions, goal progress |
| `/manajio:task <title> [due] [assignee]` | Proposes a new task, including the project when it does not exist yet |
| `/manajio:record <file or link> [title]` | Adds a meeting recording to Meet: upload a file (single-use link, or an upload page in the browser), import from a link, or get the recording page |
| `/manajio:project-setup` | Describe your company or team: Claude proposes the org structure and company profile for the project, then a goal |

## Writing data

Claude never changes Manajio data on its own. Each change is proposed first (`propose_*`), shown to you, and only runs after you approve it:

- **Task:** create a project, create one or many tasks (assigned to a project member: Claude can list a project's members to pick the assignee), update a task, add a comment. Members and roles (inviting, removing, changing roles) are managed in the Manajio apps, never by Claude.
- **Goals:** set the org structure and company profile, create a goal, generate it with AI, edit its brief, record a KPI realization. Approving a goal stays in the Goals app.
- **Meet:** import or upload recordings.
- **Knowledge:** save a document written in the chat, or upload one, so it can be searched later.

## Data & privacy

**What runs on your machine:** nothing. The plugin is configuration only: an HTTP MCP server address, a skill and slash commands (Markdown). It installs no packages and starts no local process.

**What is sent, and where:** everything goes to Manajio AI at `https://ai.manajio.com` over HTTPS, and only when Claude calls one of its tools:

- the tool arguments Claude sends: your question or search text, IDs of the meeting, project, task or goal involved, and the content of a proposal (for example a task title, description, assignee and due date);
- your sign-in: an OAuth token from Manajio AI (from your Manajio login or a personal token), kept by Claude Code and sent with each request;
- files, only when you choose to upload one: a meeting recording (to Manajio Meet) or a document (to your knowledge in Manajio AI, or to Manajio Goals for a project's org structure or company profile), through a single-use link that expires after 20 minutes.

The plugin sends nothing else from your computer: no files are read or uploaded unless you upload them, and the plugin has no telemetry of its own.

**What Manajio AI does with it:** it acts as you, with your own permissions in Manajio Meet, Task and Goals: you only see and change what your account can. It keeps your chat sessions, the proposals you approve or reject (with an audit log), memories you choose to save, and documents you upload, so you can continue later. Answers from the `chat` tool and meeting transcription and summaries are produced with Manajio's AI model providers.

Details: [Privacy policy](https://manajio.com/privacy-policy) · [Terms](https://manajio.com/terms-and-conditions) · [Support](https://ai.manajio.com/support)

## License

MIT, see the repository's [LICENSE](https://github.com/HUMPLUS-IT/manajio-claude-plugin/blob/main/LICENSE) (also declared as `"license": "MIT"` in `plugin.json`).
