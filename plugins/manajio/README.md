# Manajio plugin for Claude Code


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

## Tools

The MCP server gives Claude these tools after you sign in (the same ones as the Manajio connector). Reading is instant; every change is a proposal you approve first.

**Meetings (Manajio Meet)**
- List your meetings, and read one in full: summary, decisions, follow-ups, mind map outline, and the complete transcript.
- Ask questions across your meetings, with the meeting cited.
- Add a recording: import it from a link, upload a file through a single-use link or upload page, or open the Meet recording page.

**Projects and tasks (Manajio Task)**
- List your projects, read a project's tasks (status, assignee, due date) and its members.
- Propose a new project, one or many new tasks (assigned to project members), and task changes (status, assignee, due date, title).

**Goals and KPIs (Manajio Goals)**
- List approved goals and read a goal with its KPIs per department.
- Propose a KPI realization.

**Knowledge, memory and activity**
- Search company documents shared with you, and save a document you write in the chat.
- Read a project's memory (decisions, open items across Meet, Task and Goals) and your recent activity.
- Save a memory about your preferences.

**Approvals**
- List your pending proposals, run the ones you approve, or reject them.

**Ask Manajio AI**
- Hand a question across Meet, Task and Goals to the Manajio agent, which picks the data itself.

**When enabled for your organization**
- Task: comment on a task.
- Goals: set a project's org structure and company profile, create a goal, generate it with AI, edit its brief.
- Meet: link a meeting to a project, update a meeting's action items, send the Manajio bot into an online meeting.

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

MIT, see the repository's [LICENSE](https://github.com/HUMPLUS-IT/manajio-claude-plugin/blob/main/LICENSE).
