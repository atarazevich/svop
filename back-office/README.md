# The back-office template

The back office ("office") is the team that owns what belongs to no project: servers, containers, domains, logins, the list of secrets, backups, and moving a project between machines. This folder is the template a new office starts from. It is written from what one working office does today. It is not a design.

It stands next to the team template (`rules/`, `agents/`, `skills/`, `teams/`, `templates/` in this repository), which is what a project team starts from. The map of all the parts is `docs/system-map.md`.

## What is here

| File | What it holds |
|---|---|
| `office.md` | What the office is, what it owns, its rights and limits, the tools it needs |
| `rules/owner.md` | How it handles the owner's words and how it talks to him |
| `rules/reports.md` | Its two daily reports |
| `rules/teams.md` | How it gives work to its teams and reads their reports |
| `rules/machines.md` | How it works on a machine |
| `memory/` | The shape of its memory files: state, handoffs, server notes |

## How to start an office from it

1. Create a private repository for the office. Server names, addresses and the list of secrets go there and nowhere else.
2. Copy `office.md` into that repository as its `CLAUDE.md`, so that every session loads it. Copy `rules/` into `.claude/rules/`, and `memory/` into the folder `memory/`.
3. Fill in the memory files with the facts of this owner: the machines, the standing rules, the open work.
4. Give the office its tools (`office.md`), and start its orchestrator session there.

The office's teams build through the team template, like any project team.

## What the template leaves out

It holds no server names, addresses or secrets. The image recipe and the scripts that raise a container are the office's private files; the template only says that they exist and where they belong.
