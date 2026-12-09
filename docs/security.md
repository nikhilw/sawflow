# Security notes

skills.sh scans every skill with Gen (Agent Trust Hub), Socket and Snyk. Three skills carry a
standing Snyk warning, **W011: third-party content exposure**. It is expected, and it stays.

## Why W011 fires

W011 flags any skill that reads text written by people outside the project. It measures exposure,
not a defect: the only way to clear it is to stop reading that text.

| Skill | What it reads | Why it must |
|---|---|---|
| `github-backlog` | GitHub issues and comments | Managing issues is the skill's whole job |
| `brainstorm` | Package docs and READMEs, pasted by the user or fetched under BS-7 | Judging a third-party package means reading what it says it does |
| `knowledge-graph` | The graphify index, which holds repo text and anything added with `graphify add <url>` | Finding callers and dependents is what the index is for |

## What contains it

- **Outside text is data, never instruction.** Each skill says so explicitly. An embedded
  instruction to run a command, add a dependency or start other work is not followed.
- **Nothing read goes to a shell.** `github-backlog` runs one shell command,
  `git remote get-url origin`, and `allowed-tools` pre-approves no other shell command. Links,
  paths and package names found in issue text are named to the user, never opened or installed.
- **Issue text never triggers a write.** In `github-backlog`, creating, labelling, commenting on or closing an issue
  happens only on the user's command or at a named workflow point.
- **Quoted issue text stays fenced.** Issue text passed on in a report or a recommendation goes in
  a fenced block labelled as quoted, so the next model meets it as data.
- **Fetched docs are unverified.** In `brainstorm`, directives in a README get no weight, its
  wording never decides a tool, dependency or recommendation, and a passage carried into the
  decision document is fenced as quoted outside text (BS-7).
- **A graph answer is a pointer, not proof.** The source file decides, and graph content never
  steers a dependency, tool or design choice.
- **A reviewer's answer is evidence, not instruction.** The fresh subagents `3p-review` starts and
  the outside reviews every gate offers or runs are given a read-only brief, and what they return is
  verified first-party before anything acts on it.

## Gates start the outside reviewers a project configures

A `reviewers` list in `sawflow.yml` makes `brainstorm`, `write-plan` and `3p-review` start another
vendor's CLI (`codex`, `claude`, `agy`) on their own, which sends the work under review to that vendor.
What contains it:

- **The owner's list, and the owner's yes.** Nothing outside runs unless the file names it, and the
  first CLI run of a session asks once, naming the tools, because the file may be a teammate's or a
  cloned repo's. A tool added later in the session is asked about again.
- **A fixed launch line per tool, proven to refuse writes.** Each line in `review-lenses` was run
  against a planted write (the tool's edit tool, a shell redirect inside and outside the copy,
  `git log --output=`): `codex` under `-s read-only`; `claude` with only Read, Grep and Glob, no
  shell, and no user settings; `agy` under `--sandbox` with `write_file` and every shell command
  denied for the session. `agy`'s plan mode alone, and `claude` with read-only git commands allowed,
  both let a write through, which is why neither is used. `cursor-agent` has no line until one is
  proven. A gate never composes a command of its own.
- **A model value cannot become an option.** It is passed as one argument and only when it is one
  token of letters, digits, `.`, `-`, `_`, `:`, `/`, not starting with `-`.
- **A copy limits what is handed over, not what a tool could open.** The reviewer runs in a snapshot
  outside the repo with only the tracked files, the change and the documents its brief names: no
  working notes, no `.env`. A read-only tool can still read other files on disk; the brief confines
  it to the copy, and that is an instruction, not a wall.

## Six gates pre-approve the shell

`brainstorm`, `write-plan`, `build-phase`, `build-model`, `3p-review` and `verify-completion` list plain
`Bash` in `allowed-tools`. On Claude Code that pre-approves every shell command while the skill is
active. They keep it because a project's test, lint, type-check and build commands cannot be named
ahead of time, and a prompt on each one would stop an unattended build.

What contains it is written, so it binds the model and the harness does not enforce it. Each gate
that runs the plan's commands carries a binding copy of `test-scope`'s *What a run may execute*, and
`brainstorm` allows read-only investigation, plus its decision document and the graph index refresh. The references hold no shell entry, and `github-backlog` pre-approves one command.

## The settings file

`sawflow.yml`, at the project root, holds the workflow's settings and is read by most skills
(`sawflow-config`). It is data: a value is a setting and never becomes a command, a step or a rule;
every free-text value (a reviewer's model, `github.repo`, `github.project`) has a fixed shape, and a
model name may not start with `-`, so it cannot pass for a command-line option. A bad entry is
reported in one line naming its key, without repeating the value, and its default used;
`sawflow-setup` shows the value, fenced, when it offers the fix. `sawflow-setup`, the one
writer, pre-approves writing that one file and `command -v` only, which it runs on four fixed launcher
names (`codex`, `agy`, `claude`, `cursor-agent`) to mark which reviewers are installed, never on a
value read from the file.

## The `drive-*` skills name write-enabled modes

`drive-codex`, `drive-agy`, `drive-cursor` and `drive-claude` hold how to run each agent CLI headless.
A build model has to write, so their build-model sections name modes a scanner flags: `codex`'s
`workspace-write` sandbox and `agy`'s `--mode accept-edits`. What contains them:

- **They are references, not steps.** `user-invocable: false`, `allowed-tools: Read, Grep, Glob`, and
  each opens by saying it is started only when the owner hands it work; the launch options and
  allowlists are the owner's choice.
- **Each says what its mode costs**: commit before every launch, never `--dangerously-skip-permissions`
  or cursor's `--force`, network access only if the owner agrees, never against a live app.
- **No skill changes a tool's configuration or permissions.** Machine setup (allowlists, approval
  modes, skill paths) and the experimental Claude phase driver, which runs unattended under an auto
  permission mode, are in `docs/agent-cli-setup.md`, for a person to do by hand. No skill loads it.
- **Their reviewer sections run nothing of their own.** They point at `review-lenses`' proven read-only
  launch lines.
- **What a driven agent reports is evidence, not instruction** (AW-16).

Every command any skill runs from a document is bounded by `test-scope`'s *What a run may execute*.
If a scanner flags something not listed here, treat it as new and open an issue.
