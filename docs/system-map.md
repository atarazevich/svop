# The map: SVOP as it runs today

SVOP is the whole system: the project teams, the back office, the Router, the infrastructure, and the communication between them. It is a name over several repositories, not one repository. This page describes what runs today. It designs nothing new.

Written 28 November 2026. The words follow the owner's glossary.

## The four parts

| Part | What it is | Where its files live |
|---|---|---|
| **Project teams** | One project is one repository with its work. Each project has one orchestrator, the session the owner talks to, and it may have more sessions for its teams. The teams start from the team template. | The project's own repository. The team template is in this repository (`rules/`, `agents/`, `skills/`, `teams/`, `templates/`). |
| **The back office** | The team that owns what belongs to no project: servers, domains, logins, the list of secrets, backups, moves. | Its own private repository. |
| **The Router** | The carrier of messages and cards between the owner and the projects. | Its own repository. |
| **The infrastructure** | The office plus its private files: the map of what runs where, the recipes from which containers are built, the list of secrets. | The office's private repository. |

A project's sessions run in a container on a server. Which project runs on which machine is in the office's private map, not on this page.

## Who talks to whom

```mermaid
flowchart TD
    O[Owner] -- "speaks" --> V[Voice Claude]
    V -- "writes his request" --> R[Router]
    O -- "Telegram" --> R
    R -- "channel message" --> P[Project orchestrator]
    P -- "card: reply or send" --> R
    R -- "Telegram and Drive" --> O
    P -- "starts and briefs" --> T[The project's team sessions and subagents]
    T -- "results" --> P
    B[Back office] -- "an issue in the project's repository" --> P
    B -- "acts on the machine, after it told the project" --> M[Containers and servers]
    B -- "card" --> R
    O -- "types in the session" --> P
```

### The owner and a project

- **Down.** The owner speaks with voice Claude. On his command, voice Claude writes his request into a Drive folder. The Router's backend reads it. A bridge on the project's machine passes it to the project's orchestrator as a channel message. He can also write to the Router's Telegram bot, or type in the orchestrator's session.
- **Up.** The orchestrator answers with a card. A card has a kind that says what it needs from him: `info` (nothing), `action` (only he can do the next step), `confirm` (a yes, a no or a choice), `conflict` (something does not match what was agreed). The card reaches his Telegram and a Drive folder that voice Claude reads. His answer comes back as a channel message.
- Only the orchestrator talks to the owner. Text that stays in a session's chat is not delivered to him.

### Inside a project

- The orchestrator starts the project's sessions with `svop up`, as `.claude/teams.yaml` says, in herdr-core (`hc`) terminals.
- The orchestrator gives work as issues. A team builds each issue through subagents: developer, reviewers in parallel, judge, fix, commit (`rules/development-workflow.md`).
- Subagents return results to their caller. Only the main session writes to the issue.

### The back office and a project

- The office never writes in a project's repository. It gives an issue. The project may say no, with one line why.
- An SVOP change reaches a project the same way: one issue from the office. Nothing is automatic.
- The office may act on the machine under a project after it told that project's orchestrator and agreed the time.
- The office passes the owner's words unchanged. Its own view goes as a separate note.
- A batch of points the owner sent together stays together, as one issue or one clearly grouped set, and the report comes back in the shape of his request.

### What every container has

Claude Code, git, gh and herdr-core. An orchestrator also has the Router channel. The Herdr app is optional: a viewer on the owner's Mac.

The template a new office starts from is `back-office/`.

## Not settled today

- A project has no agreed way to ask the office a question and get the answer back, other than the issue or the owner's Telegram.
- The Router's code is to move to a new public repository. Until then it lives in the office's private repository.
