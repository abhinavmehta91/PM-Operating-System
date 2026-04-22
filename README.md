# PM Operating System

A personal AI-powered operating system for product managers — built to do the actual work of senior PM: synthesizing user research into insights, drafting PRDs and stakeholder updates, preparing for high-stakes meetings, tracking decisions across initiatives, and keeping your strategic context always at hand. Not just organized — *thinking*.

## What This Is

Great PMs don't just manage information — they turn it into crisp decisions, compelling narratives, and shipped product. This OS is built to help you do exactly that, with Claude acting as a true thinking partner who knows your goals, your stakeholders, your projects, and your working style.

With this system, you can:

- Walk into any meeting with full context surfaced in seconds
- Generate PRD sections, research syntheses, and stakeholder updates grounded in your actual work
- Spot patterns across user interviews and connect them to active initiatives
- Keep a living record of decisions, trade-offs, and open questions across every project
- Run a structured weekly review that tells leadership what shipped, what's at risk, and what's next

This repo uses **Jason Park**, Senior PM at **GradeFlow** (an edtech startup building tools for teaching assistants), as a fully worked example — with real projects, meetings, research, and goals you can learn from and adapt.

## Claude Skills (Slash Commands)

The OS ships with five custom Claude skills you can invoke mid-conversation. Each one is context-aware — it knows your goals, your current projects, and your stakeholders before it says a word:

| Command | What it does |
|---|---|
| `/standup` | Morning briefing — surfaces today's tasks, blockers, and meeting context |
| `/weekly-update` | Drafts a leadership status update grounded in what actually shipped |
| `/meeting-prep` | Pulls relevant context for any upcoming meeting from notes and projects |
| `/synthesize-research` | Turns raw interview notes or observations into structured insights with patterns |
| `/draft-prd-section` | Writes a specific PRD section grounded in existing research and goals |

## How to Adapt This for Yourself

1. **Fork this repo** and clone it locally.
2. **Edit `CLAUDE.md`** — replace Jason's identity, role, and context with your own.
3. **Edit `GOALS.md`** — add your actual quarterly goals and stakeholders.
4. **Open the folder in [Claude Code](https://claude.ai/code)** (CLI or desktop app).
5. Start working. Claude will use the folder as its context automatically.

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

## Connecting Your Tools via MCP

The OS can connect directly to the tools you already live in — calendar, Jira, Linear, Notion, Confluence, Slack, and more — via [Model Context Protocol (MCP)](https://modelcontextprotocol.io). When connected, Claude can pull live data from your actual systems: real tickets, real meetings, real docs. No copy-pasting.

In the absence of MCP connections, the system gracefully falls back to the Markdown files in this repo — so it's fully functional out of the box and gets more powerful as you wire in integrations over time.

## Philosophy

> "Meetings that should be docs. Docs that should be systems. Systems that should think."

This OS is built on a few principles:

- **Context over memory** — everything important is captured, so nothing depends on recall
- **Templates reduce friction** — consistent structure makes capturing information fast
- **Claude as thought partner** — not just an assistant, but a collaborator who knows your full context

## Stack

- **Knowledge base:** Structured Markdown files in a git repo
- **AI layer:** [Claude Code](https://claude.ai/code) (Anthropic)
- **Skills:** Custom Claude skills defined in `.claude/skills/`
- **Integrations:** MCP-compatible tools (calendar, tickets, docs, and more)
- **Tools:** Python scripts for meeting prep and metrics

---

Built with [Claude Code](https://claude.ai/code).
