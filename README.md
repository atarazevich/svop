# SVOP

> **Work in progress.** SVOP is early and changes every week. It comes from the author's own projects, and the install flow is still being tested on new machines. Expect rough edges.

A battle tested framework.
**For anyone who wants to build.**

No course, no bootcamp, no "AI engineering" program. Install it and start building.

SVOP is Claude Code plus a small team of AI agents that plan, build, check and ship. You decide.

<sub>**S**ingle owner · **V**ery simple · **O**pinionated · **P**roduct development harness</sub>

## What you need

- A Mac
- A Claude Pro or Max plan
- An idea

## Start

**1. Install Claude Code.** Open the Terminal app and paste:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

**2. Hand it SVOP.** Make a folder for your project, open it in Terminal (`cd ` then drag the folder in), type `claude`, and paste:

```
Install SVOP from https://github.com/atarazevich/svop and set up the harness for this project.
```

Claude installs everything else. You log in to Claude and to GitHub, and answer two or three questions: what you are making, which template, and whether to keep your own files.

## What it takes off your shoulders

| **You** | **SVOP** |
|---|---|
| **Say what you want**, in five words or a voice note | Writes it as a task: what is in, what is out, when it is done |
| **Look at a design** and say yes | Draws it, has a critic score it, fixes it before you see it |
| **Test once**, by hand, what no test can | Builds it, each task in its own copy of the project |
| **Decide** the few things only you can | **Three reviewers**: the rules have them check every change before it lands |
| | Version numbers, release notes, cleanup of old copies and disk |
| | Remembers every task in flight, across days away |
| | Reports in one line |

## Proof

| | |
|---|---|
| **7 projects** | One orchestrator chat each, 4 Oct to 22 Nov 2026 (49 days). One of them is a web service in production |
| **661** | Messages the owner typed into the seven orchestrator chats. About 16 on a day he worked. About a quarter were one-liners like "go" or "yes to both". Another 159 requests went by voice through a message router |
| **878 / 311** | Commits landed on main / issues closed in that time, in the six projects that are on GitHub |
| **~24** | Times the owner typed into a team's terminal in 49 days. An estimate, read by hand; 10 of them were one evening |
| **13 of 13** | Tickets the monitor team opened on the production service on its own. All 13 are now closed |
| **1,918** | Reviewer runs, all projects, since August 2026. Of the 660 code reviews with a readable list of findings, 98% listed at least one problem before code landed; the median was 5 |
| **8 of 627** | Closed issues that were reopened. Seven repositories, all time |
| **1.47 → 0.31** | "It's broken" messages per project per working day, before SVOP vs with it. Counted by keyword, on different products, so read it as a direction |

From the author's own projects, run with SVOP.
<sub>Source: the author's git history, issue trackers and session logs; seven projects, counted 22 November 2026.</sub>

## How you work with it

1. **Say it.** "check what I found" → it proposes the work → "go, do everything".
2. **Look at it.** A design board opens in your browser. You say "looks good".
3. **Use it.** One short report, often spoken aloud. You test once.

## How it is organised

```
You
└── ★ orchestrator      the one chat you talk to; writes tasks, follows up, writes no code
    ├── ◇ team (web)    owns one area; runs its own build-and-review
    ├── ◇ team (app)
    └── ◇ team (...)
          explore → design → critic → build → 3 reviewers → fix → land
```

| Part | What it does |
|---|---|
| **★ orchestrator** | Turns what you say into tasks, sends each to its team, tells you only what needs you |
| **◇ team** | One Claude session per area. Builds through helper agents: explore, design, critic, developer, three reviewers |
| **The checks** | By the rules, a design critic scores every screen and three reviewers check every change: correctness, duplication, simplicity |

Teams answer to the orchestrator, never to you. You can look into a `◇` tab. **You never have to.**

## Templates

Setup asks which layout fits and recommends one.

| Template | Teams | For |
|---|---|---|
| [**Web service**](templates/web-service.yaml) | `backend` API, database, deploys · `agent` the AI your users talk to · `dashboard` your view of it · `monitor` watches production and opens tickets | A service on a server |
| [**App**](templates/app.yaml) | `app` the app and its releases · `site` website and launch material | Something people install |
| [**Start small**](templates/start-small.yaml) | `build` owns everything | A new idea. Add a team when a second area appears |

Two optional teams go into any template by choice: `product` keeps the plan (`docs/plan.md`) and the goal, decisions and story in `CLAUDE.md`, and `communication` runs once a day on a schedule: it picks what is worth telling and drafts posts for you to approve and publish.

## Compared

| | **Learn first** (a course) | **One AI chat** | **SVOP** |
|---|---|---|---|
| First working result | After the course | The same day | The same day you install it |
| What you must know | The tools, before you start | How to steer it, step by step | What you want |
| Who checks the work | You | You | The rules have a critic and three reviewers check it before it lands |
| When it breaks | You debug | You notice, you ask again | Tracked as a task; a monitor can catch it first |
| What you do all day | Study, then build | Watch it and correct it | Say, look, decide |

## When it goes wrong

The owner noticed their app had stopped taking dictation.

The orchestrator found the cause was its own: it had deleted a copy of the project the running app was started from. It said so, fixed it, and wrote a rule: check that nothing running uses a copy before you delete it ([`git.md`](rules/git.md)).

## It keeps itself in order

Every correction you give is saved as a memory. You decide which memories become rules. One home per fact, no history in the rules, old rules deleted: [`knowledge.md`](rules/knowledge.md).

<details>
<summary><b>What you accept</b></summary>

- **One owner.** For one person who decides everything, not a team of people.
- **GitHub.** Tasks live on GitHub. Setup creates a private repository if your folder has none.
- **Teams act without asking.** They run commands and change files without prompting you, each in its own copy of the project. Your own chat keeps your usual permission prompts.
- **Usage.** Several teams at once use more of your plan's limit. Max suits daily work.
- **No settings.** SVOP is a few plain text files. If a rule does not fit, edit the file.

</details>

<details>
<summary><b>What it changes on your computer, and how to remove it</b></summary>

**Adds**

- Six agent files, eleven rule files, a `teams.yaml`, one folder per team and the `grill` and `plan` skills in your project's `.claude/` folder. Nothing goes into `~/.claude/`, so other projects stay as they are. An existing file with the same name is kept as `<name>.md.bak`.
- A short `CLAUDE.md` if there is none.
- Two GitHub labels: `idea` and `ready`.
- The tools `gh`, `uv`, herdr-core (`hc`) and the Herdr app, if missing. herdr-core keeps each Claude session running in its own terminal; the Herdr app shows each one as a tab.
- A copy of this repository in `~/.svop`, and the `svop` command (`~/.local/bin/svop`, a link to `~/.svop/svop.py`) that starts the sessions.

**Remove**

1. Delete the files listed under Files from your project's `.claude/`.
2. Rename any `.bak` file back.
3. Delete `CLAUDE.md` if setup created it, `~/.svop` and `~/.local/bin/svop`.
4. `gh label delete idea` and `gh label delete ready`.
5. Optional: `brew uninstall gh`, and remove the Herdr app and herdr-core.

</details>

<details>
<summary><b>Files</b></summary>

```
INSTALL.md          the steps Claude follows to install SVOP
svop.py             `svop up|start|stop <project>`: starts the sessions
                    teams.yaml describes, in hc and the Herdr app
agents/             six agents → .claude/agents/
                    developer, code-reviewer, bloat-reviewer,
                    ponytail-reviewer, designer, design-critic
rules/              eleven rules → .claude/rules/
                    team, orchestration, knowledge, git,
                    plan, issues-, development-, design-, product-,
                    communication-, monitor-workflow
teams/              one role.md per team → .claude/teams/<name>/
                    build, backend, agent, dashboard, monitor,
                    app, site, product, communication
templates/          teams.yaml layouts setup offers
                    web-service, app, start-small
skills/grill/       /grill (Matt Pocock, MIT): questions your plan
                    until nothing is assumed → .claude/skills/
skills/plan/        keeps docs/plan.md and CLAUDE.md current:
                    fold, next, review; index.py builds the index → .claude/skills/
```

</details>

MIT license. See [LICENSE](LICENSE).
