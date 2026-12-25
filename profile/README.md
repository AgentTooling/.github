# AgentTooling

Portable skills, rules, and guardrails for AI coding agents. Write them once, run them in **Claude Code, Codex, Gemini CLI, Antigravity CLI, Cline, and OpenCode**.

🌐 **Site:** [agenttooling.lazyway.io](https://agenttooling.lazyway.io/)

Each toolkit installs on its own: point your agent at the repository's install instructions and it sets things up for your harness.

## Toolkits

### Authoring and workflow

| Project | What it does |
| --- | --- |
| [portable-agent-authoring](https://github.com/AgentTooling/portable-agent-authoring) | Vendor-neutral guides, skills, and a global rule for writing agent skills, rules, and workflows that work in every harness. |
| [goal-ledger](https://github.com/AgentTooling/goal-ledger) | A git-tracked execution record for multi-phase work: crash recovery, planner/executor handoff, branch isolation, and safe squash. |
| [dox](https://github.com/AgentTooling/dox) | A documentation-tree framework (`DOX.md` files walked root to leaf) that gives agents precise project context before every edit. |
| [herdr-subagent](https://github.com/AgentTooling/herdr-subagent) | Run opencode, agy, codex, or claude as a visible, steerable pseudo-subagent in a herdr pane. |
| [session-wrap-up](https://github.com/AgentTooling/session-wrap-up) | Close a working session cleanly: find uncommitted work, leftovers, and open topics, tidy up what is safe, and write a handover for the next session. |

### Testing and the web

| Project | What it does |
| --- | --- |
| [agentic-tests](https://github.com/AgentTooling/agentic-tests) | Behavior-locking unit tests, mutation checks, and frozen-suite refactoring — lock down your code, then refactor without fear. |
| [playwright-fieldkit](https://github.com/AgentTooling/playwright-fieldkit) | Hands and eyes on the web: crawl, debug, record, and test live sites through deterministic Playwright scripts. |

### Safety and environment

| Project | What it does |
| --- | --- |
| [agent-guardrails](https://github.com/AgentTooling/agent-guardrails) | Scoped permission allowlists and a protected-branch push guard, for developers whose enterprise blocks bypass mode. |
| [compose-helper](https://github.com/AgentTooling/compose-helper) | A safe `docker compose` wrapper plus the rule and skill that stop agents from wiping volumes or hanging on logs. |

### Documents

| Project | What it does |
| --- | --- |
| [anthropic-document-skills](https://github.com/AgentTooling/anthropic-document-skills) | Unofficial packaging of Anthropic's docx, pptx, xlsx, and pdf skills for every harness, on macOS, Linux, and Windows. Not affiliated with Anthropic. |

---

AgentTooling is a personal project by [jpbaking](https://github.com/jpbaking). More of my work: **[lazyway.io](https://lazyway.io)**
