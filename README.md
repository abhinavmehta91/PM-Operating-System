# PM Operating System

A personal knowledge and workflow system for product managers, built around Claude as a thinking partner. This repo is a working example of how a PM can structure their operating system — from task tracking and meeting notes to research synthesis and stakeholder management.

## What This Is

This is the PM OS used by **Jason Park**, Senior PM at **GradeFlow** (an edtech startup helping universities manage teaching assistants and streamline grading workflows). It's designed to:

- Keep projects, tasks, and decisions organized in one place
- Provide instant context before meetings and stakeholder conversations
- Turn scattered research notes into structured insights
- Give Claude everything it needs to act as a true thinking partner

## Folder Structure

```
PM-Operating-System/
├── CLAUDE.md              ← System prompt: who I am, how I work, what's in context
├── GOALS.md               ← Quarterly goals, ownership areas, key stakeholders
├── Tasks/
│   ├── active.md          ← Current sprint tasks
│   ├── backlog.md         ← Future work
│   └── archive/           ← Completed tasks by month
├── Projects/              ← Active initiatives (specs, decisions, research)
│   ├── ai-feedback-assistant/
│   ├── ta-workload-tracker/
│   ├── grading-consistency-research/
│   └── q1-board-deck/
├── Meetings/              ← Notes from 1:1s, standups, stakeholder syncs
├── Knowledge/             ← Research, competitor intel, people profiles
│   ├── Research/
│   ├── People/
│   └── Reference/
├── Templates/             ← Reusable note templates
├── Tools/                 ← Scripts for meeting prep and metrics
├── _Registry/             ← System documentation
└── .claude/
    └── skills/            ← Custom slash commands (Claude skills)
```

## Claude Skills (Slash Commands)

This system includes custom Claude skills you can invoke mid-conversation:

| Command | What it does |
|---|---|
| `/standup` | Morning briefing — surfaces today's tasks, blockers, and meeting context |
| `/weekly-update` | Drafts a leadership status update grounded in what actually shipped |
| `/meeting-prep` | Pulls relevant context for an upcoming meeting from notes and projects |
| `/synthesize-research` | Turns raw interview notes or observations into structured insights |
| `/draft-prd-section` | Writes a specific PRD section grounded in existing research and goals |

## How to Adapt This for Yourself

1. **Fork this repo** and clone it locally.
2. **Edit `CLAUDE.md`** — replace Jason's identity, role, and context with your own.
3. **Edit `GOALS.md`** — add your actual quarterly goals and stakeholders.
4. **Open the folder in Claude Code** (CLI or desktop app).
5. Start working. Claude will use the folder as its context automatically.

The system is intentionally low-tech — plain Markdown files, no database, no sync service. The structure does the work.

## Philosophy

> "Meetings that should be docs. Docs that should be systems. Systems that should be invisible."

This OS is built on a few principles:

- **Context over memory** — everything important is written down, not kept in your head
- **Templates reduce friction** — consistent structure makes capturing information fast
- **Claude as thought partner** — not just an assistant, but a collaborator who knows your context

## Stack

- **Storage:** Plain Markdown files in a git repo
- **AI layer:** [Claude Code](https://claude.ai/code) (Anthropic)
- **Skills:** Custom Claude skills defined in `.claude/skills/`
- **Tools:** Lightweight Python scripts for meeting prep and metrics

---

Built with [Claude Code](https://claude.ai/code).
