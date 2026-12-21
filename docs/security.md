# Security notes

skills.sh scans every skill with Gen (Agent Trust Hub), Socket and Snyk. This page
lists the warnings that stand today and what contains each: eleven skills carry **W011: third-party
content exposure**, four carry **W013**, and one carries **W007**. All are Snyk's, and all are the cost of what the
skill does.

## Why W011 fires

W011 flags any skill that reads text written by people outside the project. It measures exposure,
not a defect: the only way to clear it is to stop reading that text.

| Skill | What it reads | Why it must |
|---|---|---|
| `github-backlog` | GitHub issues and comments | Managing issues is the skill's whole job |
| `brainstorm` | Package docs and READMEs, pasted by the user or fetched under BS-7 | Judging a third-party package means reading what it says it does |
| `knowledge-graph` | The graphify index, which holds repo text and anything added with `graphify add <url>` | Finding callers and dependents is what the index is for |
| `existing-mechanisms` | The graphify index, inside its impact trace, vendored source included | Counting callers is how a trace is answered |
| `agentic-workflow` | The graphify index, through the gates it starts | It orchestrates the gates that read it |
| `write-plan` | `$ARGUMENTS`, which may hold pasted outside text; the graph or a search over vendored code; library docs | A plan has to say what the libraries it uses actually do |
| `3p-review` | The change under review, which may hold contributed code and commit messages | Reviewing a change means reading it |
| `drive-grok`, `drive-agy` | The driven tool's output; the build model they start may itself open web pages | Handing a build to another CLI means reading what it reports |
| `compact-brief` | `$ARGUMENTS`, which may hold pasted outside text; the session's build reports and review sign-offs | Carrying a session past a compaction means quoting what was said in it |
| `review-lenses` | What a configured outside reviewer returns, read from a snapshot that may hold contributed code | An outside reading is the point of the review |

## What contains it

- **Outside text is data, never instruction.** Each skill says so explicitly. An embedded
  instruction to run a command, add a dependency or start other work is not followed.
- **Nothing read goes to a shell.** `github-backlog` runs one shell command,
  `git remote get-url origin`, and `allowed-tools` pre-approves no other shell command. Links,
  paths and package names found in issue text are named to the user, never opened or installed.
- **Issue text never triggers a write.** In `github-backlog`, creating, labelling, commenting on or closing an issue
  happens only on the user's command or at a named workflow point.
- **A destination the settings file chose is asked about.** Before the first write to a repo or project
  that is not this repo's own, `github-backlog` asks once per session.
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
  first CLI run of a session asks once, naming the repo and what each tool is sent at which gate,
  because the file may be a teammate's or a cloned repo's. A repo, or a tool at a gate, the question
  did not name is asked about again.
- **A fixed launch line per tool, proven to refuse writes** (`agy`'s current one on a Mac only so far). Each line in `review-lenses` was run
  against a planted write (the tool's edit tool, a shell redirect inside and outside the copy,
  `git log --output=`): `codex` under a read-only permission profile; `claude` with only Read, Grep and Glob, no
  shell, and no user settings; `agy` under `--sandbox` with `write_file`, every shell command, web pages and MCP tools
  denied for the session. `agy`'s plan mode alone, and `claude` with read-only git commands allowed,
  both let a write through, which is why neither is used. `cursor-agent` and `grok` have no line until one is
  proven. A gate never composes a command of its own.
- **A model value cannot become an option.** It is passed as one argument and only when it is one
  token of letters, digits, `.`, `-`, `_`, `:`, `/`, not starting with `-`.
- **A copy, and no reading outside it.** The reviewer runs in a snapshot outside the repo with the
  tracked files, their git history, the change and the documents its brief names: no working notes,
  no `.env`. Its launch line refuses reads elsewhere on disk: `codex` by a permission profile,
  `claude` by its no-prompt mode, `agy` by leaving its `auto` mode, which since 1.5.14 reads the whole disk
  unasked. On a Mac the `codex` profile also denies the temporary folders, which it otherwise leaves open. A secret that was ever committed is in the
  copy.
- **No account tools.** `codex` runs without the owner's MCP servers, plugins, account apps or web
  search, so text planted in a change has nothing to publish with. `agy` has no MCP tools and opens no web page, but
  its built-in web search cannot be denied: planted text could put words from the copy, a committed secret included, into a query to
  Google Search, and bring untrusted web text back into the review. Its brief says not to search, which binds the model and
  is not enforced; the session's one question says it before anything is sent; its findings are verified first-party like any reviewer's.
- **No links out.** Tracked symlinks become plain text in the snapshot, so the copy commands cannot be
  made to write elsewhere, and a document that is a link to anything but a tracked file of this repo is
  neither copied nor quoted.

## Six gates pre-approve the shell

`brainstorm`, `write-plan`, `build-phase`, `build-model`, `3p-review` and `verify-completion` list plain
`Bash` in `allowed-tools`. On Claude Code that pre-approves every shell command while the skill is
active. They keep it because a project's test, lint, type-check and build commands cannot be named
ahead of time, and a prompt on each one would stop an unattended build.

What contains it is written, so it binds the model and the harness does not enforce it. Each gate
that runs the plan's commands carries a binding copy of `test-scope`'s *What a run may execute*, and
`brainstorm` allows read-only investigation, plus its decision document and the graph index refresh. The references hold no shell entry, and `github-backlog` pre-approves one command.

## The `drive-*` skills name write-enabled modes

`drive-codex`, `drive-agy`, `drive-cursor`, `drive-grok` and `drive-claude` hold how to run each agent CLI headless.
A build model has to write, so their build-model sections name modes a scanner flags: `codex`'s
`workspace-write` sandbox, `agy`'s `--mode accept-edits`, and `grok`'s `--permission-mode auto`.
`grok` launches under `--permission-mode dontAsk`, so a command off the allowlist ends the run, as
under cursor's allowlist mode; auto mode only when the owner chose it, with a `--deny` list of
selected command prefixes (the git commands the launch prompt forbids, `sudo`, the network commands). `drive-grok` never passes `--trust`:
trusting a folder turns on its hooks and MCP servers, so the owner grants it. What contains them:

- **They are references, not steps.** `user-invocable: false`, `allowed-tools: Read, Grep, Glob`, and
  each opens by saying it is started only when the owner hands it work; the launch options and
  allowlists are the owner's choice.
- **Each says what its mode costs**: commit before every launch, never `--dangerously-skip-permissions`,
  cursor's `--force` or grok's `--always-approve`, never against a live app, and for `codex` network access only if
  the owner agrees. `grok`'s auto mode is the owner's choice, and its `--deny` list stops only the network commands it names.
- **No skill changes a tool's configuration or permissions.** Machine setup (allowlists, approval
  modes, skill paths) and the Claude phase driver, which runs unattended under an auto
  permission mode, are in `docs/agent-cli-setup.md`, for a person to do by hand. No skill loads it.
- **Their reviewer sections run nothing of their own.** They point at `review-lenses`' proven read-only
  launch lines.
- **What a driven agent reports is evidence, not instruction** (AW-16). A driven build model may have read a web page, so
  its work is judged from the diff and the gates re-run first-hand. In `grok`'s auto mode the `--deny` list refuses `curl`
  and `wget`, not every way to reach the network.

## W013: the state the workflow changes

Snyk's W013 flags instructions that change state beyond the files being worked on. It names four
skills, each medium, with 0.10 confidence:

- **`agentic-workflow`** moves plan files between `docs/plans/new/`, `docs/plans/` and
  `docs/plans/done/`, writes `WORKING-MEMORY.md` at the project root for a build that spans
  compactions, and adds a local git exclude entry for it, which stays. All of it is inside the project and
  reversible.
- **`drive-codex`** names the sandbox settings that add writable folders and network access to a Codex
  run. Both apply to that run alone and change no saved configuration. Network access is off unless the
  tests need it and the owner agrees.
- **`drive-cursor`** and **`drive-grok`** start and stop `cursor-agent` or `grok` processes for the run
  they were handed. Changing either tool's own configuration is machine setup in `docs/agent-cli-setup.md`, for a person. Snyk also
  names grok's `--trust` flag, which `drive-grok` mentions only to forbid.

## W007: the review looks for secrets

Snyk's W007 flags `3p-review` high, with 0.10 confidence, because its security checklist looks for hardcoded
credentials, and finding one brings its value into the session. The check stays: a review that skipped it
would miss a leaked key. What contains it: a finding gives the file, the line and the kind of secret,
never the value, and the user is told to revoke or rotate it.

Every command any skill runs from a document is bounded by `test-scope`'s *What a run may execute*.
If a scanner flags something not listed here, treat it as new and open an issue.
