# Issues Workflow

All work is tracked as issues. A project with a GitHub remote keeps them on GitHub, with `gh` (GitHub mode). A project without one keeps them as files in `docs/issues/` (file mode).

## Two states

- **`idea`**: needs exploration or discussion before anyone can act on it. The body describes the problem or the opportunity, not the solution. Add thinking as comments over time.
- **`ready`**: explored and scoped. A team can build it without a conversation. The body has five parts:
  - **Why**: one sentence, the goal one level up. In a child issue: `Part of #N`, with nothing copied from the parent.
  - **What**: the change in product terms.
  - **How it fits**: affected files, dependencies, integration points, from an `Explore` pass.
  - **What would stop this plan**: the fact that, if it proves false, means come back before going on. `none known` when there is none.
  - **Done when**: acceptance criteria that someone can observe.

## GitHub mode

- The state is a label: `idea` or `ready`.
- Create issues with `gh issue create`.
- Check the target repository before any `gh` command that changes something (`gh repo view`).
- A stage is a milestone named by the stage's slug (`plan` skill). Each issue is in the milestone of its stage. Whether a stage is done is decided by its `Done when` (`plan` skill).

## File mode

- One file per issue: `docs/issues/<N>-<short-name>.md`. `N` is the next free number.
- The file starts with frontmatter:
  ```
  ---
  status: idea | ready | done
  stage: <stage>
  ---
  ```
- The body has the same parts as on GitHub. Comments go at the end of the file, each under a dated line.
- To close an issue, set `status: done`.
- A stage is the `stage:` field, holding the stage's slug (`plan` skill).

## Lifecycle

An issue starts as `idea`. To become `ready`, it needs at least one `Explore` pass. Put the findings and the acceptance criteria in the body, then change the state. A `ready` issue goes to a team (`team.md`). When the work is committed, close the issue with a comment in this form: `Commit:` the hash. `Verified live:` what was checked in the running product, and how. `Not verified:` what was not. A deploy is not a check, and the owner's silence is not a check.

## Rules

- When a conversation finds future work, offer an issue.
- Every change to an issue (scope, state, close) gets a comment that says what changed and why. After a surprise or a change of scope, also rewrite the body, so that the body is the current truth.
- Only what changes the understanding of the task goes into the issue. For example: rejected findings and why, findings that changed the plan, what remains unverified.
- The session that decides (the orchestrator, or the team's main session that runs the pipeline; never the developer) comments at the moment it decides, not at close. After a judge step: each review point that changed substance, accepted or rejected, one line why; no routine passes or minor bugs. A decision of its own that is not in the body: the decision, one line why. Each round leaves its own comment.
- When the owner asks "what do we have", list open issues as a table:

| Issue | State | Value | Risk | Size |
|---|---|---|---|---|
| #N Title | idea / ready | what it gives if done | what could go wrong or block | S / M / L |
