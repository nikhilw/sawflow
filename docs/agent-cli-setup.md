# Setting up agent CLIs, and the Claude phase driver

For people, not agents. The `drive-*` skills say how to launch each CLI for the workflow; setting up
the machine they run on is yours to do, once, by hand, because it changes another tool's permissions.
CLIs change; check `--help` before relying on a flag. Paths below use `$HOME`; never write `~` into a
config file, because agy rejects it.

## Workflow skills

Install the skills where your agents read them: per project with `./install.sh --local <project>`
(into the project's `.agents/skills/`), or user-wide with `npx skills`. Point every CLI at that one
directory rather than copying the skills around. cursor-agent reads `AGENTS.md` in the repo, and the
skills through the prompt; grok reads both from the project, once the folder is trusted.

**Cursor or grok.** Cursor is moving its users to the Grok Build CLI, so a machine may have either.
`cursor-agent --version` tells you: a date-style version (`2026.12.02-8b70b6c`) is Cursor's own agent
(*cursor-agent*, below); `grok ...` means Cursor has switched this machine, and `cursor-agent` is now
a link to `grok` (*grok*, below). The skills drive both as grok, through `drive-grok`: set the command
once with `grok.command` in `sawflow.yml` (`docs/configuration.md`), and `drive-grok` picks that
command's flags from its version.

## grok

The Grok Build CLI, signed in with the same Cursor account. It reads nothing in
`$HOME/.cursor/cli-config.json`, so after the switch the allowlist has to be written again, below. `grok inspect`, run in a project, shows what grok loads
there: the instructions, the skills and every permission rule, with where each came from. On a
switched machine with only `cursor-agent`, run each `grok` command in this section as `cursor-agent`.

**Trust each project yourself, once**, by opening `grok` in it and accepting (or `/hooks-trust`).
Until then grok skips the project's `AGENTS.md`, its skills and its permission rules, and a headless
run starts anyway without them. Trust also turns on the project's hooks, MCP servers and permission
rules, which can run commands, so trust only a repo whose `.grok/`, `.claude/` and `.cursor/`
files, committed or local (such as `.claude/settings.local.json`), you have read. Read them
directly: before trust, `grok inspect` leaves the project's own sources out of its list. The grant is saved in `$HOME/.grok/trusted_folders.toml`, and a git
worktree needs its own. On the Grok Build CLI `drive-grok` never passes `--trust`; it asks you.
(On Cursor's own agent it passes `--trust` only for a worktree made from your repo for the build.)

**Permissions**, in `$HOME/.grok/config.toml`. `drive-grok` launches with `--permission-mode dontAsk`,
so a command no rule allows is refused and ends the run, as under cursor's allowlist mode. File edits need a rule too (`Edit(./**)`),
where cursor's allowlist mode allowed them without one:

```toml
[permission]
allow = [
  "Edit(./**)",
  "Bash(git diff *)",
  "Bash(git status *)",
  "Bash(pnpm test *)",
]
```

Cursor's setup had no `deny` rules, and neither does this: under `dontAsk` anything off the list is
already refused, and a `deny` here would also bind your interactive sessions.

The match is by prefix with no word boundary, so write a trailing ` *` (`Bash(git *)`, never
`Bash(git)`, which also matches `gitleaks`). A chained command runs only when every part is allowed.
Cursor's `Shell(x)` entries become `Bash(x *)`, and its `Mcp(server:tool)` entries become
`MCPTool(server__tool)`. A `deny` anywhere wins over every `allow`.

**Claude Code's rules apply too.** grok also reads `$HOME/.claude/settings.json` and a project's
`.claude/settings.json` and `settings.local.json`, and merges their `allow` and `deny` lists with its
own. So anything you allow Claude Code in a project, a grok build may run there as well. `drive-grok`
names such a source to you in one line before the first build in a project. To narrow them,
edit those files; a `deny` in `$HOME/.grok/config.toml` would also refuse the command in your
interactive grok sessions.

**A starting list**, to trim to your stack: reading commands (`ls`, `cat`, `head`, `tail`, `wc`,
`grep`, `rg`, `sort`, `stat`, `pwd`, `which`, `date`, `ps`), reading git
(`git diff`, `git log`, `git status`, `git show`, `git ls-files`, `git merge-base`, `git rev-parse`),
`git add`, your project's test, lint, type-check and build runners, and file moves (`cp`, `mv`,
`mkdir`). **Never** `rm`, `chmod`, `sudo`, `curl`, `wget`, `ssh`, `git push`, `git reset`,
`git checkout`, `git clean`. No prefix is truly read-only: `sed -i`, `find -delete` and `awk`'s
`system()` write or execute, which is why they are left off. A language runtime or build tool on the
list is a shell, so commit before every launch.

**No sandbox.** grok has an optional sandbox (`--sandbox`); this workflow does not use it, as it did
not use cursor's. The allowlist is the fence, so commit before every launch.

**Subagents.** `drive-grok` launches with `--no-subagents`. To turn them off for every grok session
as well, set `[subagents] enabled = false` in `$HOME/.grok/config.toml`.

**Interactive sessions.** grok's own interactive default is auto mode, where a classifier approves
commands off your allowlist. To keep cursor's behaviour, where anything off the list asks you, set:

```toml
[ui]
permission_mode = "ask"
```

### Auto mode

`--permission-mode auto` sends each command no rule covers to a classifier. In a test on grok 2.0.15
it approved `rm`, `git checkout -- <file>`, which discarded an edit, and a `curl` to the internet. Only
a `deny` rule stopped a command, and the run then went on with the model told. So in auto mode
`drive-grok` adds a `--deny` list to the launch line, for that build only: `git checkout`,
`git restore`, `git reset`, `git stash`, `git clean`, `git commit`, `git push`, `sudo`, `curl`, `wget`,
`ssh` and `scp`. Anything it does not name runs if the classifier approves it, `rm` included: a
`Bash(rm)` deny would also refuse grok's own file-delete tool. `drive-grok` uses auto mode only when
you say so.

`--always-approve` (`--yolo`) runs every command no `deny` rule stops. No skill launches a build model
that way.

## cursor-agent

**Permissions**, in `$HOME/.cursor/cli-config.json`: `"approvalMode": "allowlist"`,
`"sandbox": {"mode": "disabled"}`, and `permissions.allow` entries written `Shell(<command>)`. Paths in
config files use `$HOME` written out, never `~`.

**A starting list**, to trim to your stack: reading commands (`ls`, `cat`, `head`, `tail`, `wc`,
`grep`, `rg`, `sort`, `stat`, `pwd`, `which`, `date`, `ps`), reading git
(`git diff`, `git log`, `git status`, `git show`, `git ls-files`, `git merge-base`, `git rev-parse`),
`git add`, your project's test, lint, type-check and build runners, and file moves (`cp`, `mv`,
`mkdir`). **Never** `rm`, `chmod`, `sudo`, `curl`, `wget`, `ssh`, `git push`, `git reset`,
`git checkout`, `git clean`. The match is by prefix, so no entry is truly read-only: `sed -i`,
`find -delete` and `awk`'s `system()` write or execute, which is why they are left off. A language
runtime or build tool on the list is a shell, and there is no sandbox, so commit before every launch.

**Subagent model.** Set `exploreSubagentModel` in the same file to `inherit`, so cursor's explore
subagent runs on the model you launched, not one billed to another pool. It accepts only `default`
or `inherit`; a model name fails validation, and cursor then silently rewrites **the whole file** to
defaults at the next launch, allowlist included. After any hand edit, launch once and confirm the
allowlist is still there.

**`--auto-review`**, if you choose it for a cursor-agent run:

- **`--auto-review` is opt-in and widens the boundary.** A server classifier auto-runs what it judges
  safe, and it has let through `rm` and `git checkout`. Use it only with the launch prompt's git line in
  place and everything committed. It can be refused per session; the run then continues on the
  allowlist, with the notice on stderr only. Under it, `rm` and `git checkout` are not blocked, so keep
  nothing in a scratch directory you want to survive a run.

## agy

**Skills.** agy reads skills through `$HOME/.gemini/config/skills.json`. The path must be absolute:
`~/...` fails with "must be an absolute path" in agy's log, and agy then shows only its built-in skills,
silently.

```bash
printf '{\n  "entries": [\n    { "path": "%s" }\n  ]\n}\n' "<absolute path to the skills directory>" > "$HOME/.gemini/config/skills.json"
```

Because it points at a directory, a skill added or updated there is seen on the next launch with no
copying. Delete any skill copies made earlier under `$HOME/.gemini/config/`.

**Permissions**, in `$HOME/.gemini/antigravity-cli/settings.json`: `permissions.allow` entries written
`command(<command>)`. The match is by prefix: `command(git status)` also allows `git status --short`.
If you keep cursor's or grok's allowlist as the source (above), copy it into agy's format; this
**replaces** agy's allow list and keeps its other keys, so read the result before your next agy run.
Launch agy once first so the file exists. From grok's (Python 3.11 or later):

```bash
python3 - <<'PY'
import json, pathlib, tomllib
home = pathlib.Path.home()
allow = tomllib.loads((home / ".grok/config.toml").read_text())["permission"]["allow"]
commands = [entry[len("Bash("):-1].removesuffix(" *") for entry in allow if entry.startswith("Bash(")]
settings_path = home / ".gemini/antigravity-cli/settings.json"
settings = json.load(open(settings_path))
settings.setdefault("permissions", {})["allow"] = [f"command({c})" for c in commands]
settings_path.write_text(json.dumps(settings, indent=2) + "\n")
PY
```

From cursor's:

```bash
python3 - <<'PY'
import json, pathlib
home = pathlib.Path.home()
allow = json.load(open(home / ".cursor/cli-config.json"))["permissions"]["allow"]
commands = [entry[len("Shell("):-1] for entry in allow if entry.startswith("Shell(")]
settings_path = home / ".gemini/antigravity-cli/settings.json"
settings = json.load(open(settings_path))
settings.setdefault("permissions", {})["allow"] = [f"command({c})" for c in commands]
settings_path.write_text(json.dumps(settings, indent=2) + "\n")
PY
```

grok's `Edit(...)` and `MCPTool(...)` entries, and cursor's `Mcp(...)` ones, are not copied; agy's syntax for MCP permission entries has not been
checked. **The allowlist does not stop agy's own file-writing tool**: on agy 1.5.27 it wrote in the
default mode and in `--mode plan` alike. Only a `deny` rule for `write_file(*)` stops it.

**Probes**, in a throwaway clone (`git clone --no-hardlinks --depth 1 file://<repo> <scratch>`), never
in a working tree you care about, because the second one writes files:

```bash
agy --output-format json -p "setup probe
Do not run any tools. List the names of every skill available to you, comma separated."
```
Expect `build-model` and the rest of your skills directory.

```bash
agy --mode accept-edits --output-format json -p "setup probe 2
Run: wc -l AGENTS.md, then cp AGENTS.md probe-copy.md, then mv probe-copy.md probe-moved.md. Reply DONE."
```
Expect `DONE` and no `denied_actions` key in the JSON.

## A Claude CLI process as the phase driver

The phase driver does the planner's build-time job for one phase: it writes the build model's briefs,
launches and watches it, checks every run itself (the diff, every new test, the mutations), runs the
reviews, and stops before the phase is closed. It never amends the plan: a halt the plan does not
answer goes to the planner as a question, and the planner amends. The planner then closes the phase: it
runs, once, any mutation nothing first-party has witnessed, runs the gates, and reads the driver's
reviews and decisions.

### Launch

```bash
claude -p --model <model> --output-format json --max-budget-usd <cap> \
  --permission-mode auto \
  --disallowedTools "ReportFindings" "Bash(git push:*)" "Bash(git reset:*)" "Bash(git checkout:*)" \
    "Bash(git stash:*)" "Bash(git rebase:*)" "Bash(git clean:*)" \
  < <driver prompt file> > <run>.json 2> <run>.err
```

- **Run it with your harness's background option.** It runs for hours, and the result JSON is written
  only when it ends.
- **Permissions are the owner's decision.** A driver launches build models, waits on them and runs
  suites, so a hand-written allowlist that refuses `cd`, `sleep`, `mkdir` or redirection stops it from
  doing the job. Accept-edits with a broad allowlist can be refused by the launching session's own
  safety check. Auto permission mode, with the destructive git commands disallowed as above, is what
  has worked. The driver acts with the owner's account while nobody watches, so it runs only when they
  choose it, with everything committed first and the budget cap set.
- **`--max-budget-usd`** caps its own spend. The counter restarts when the session is resumed.
- **To change its instructions mid-run**, stop it by exact process id, write a short resume prompt,
  and relaunch with `--resume <session id>` and the same flags.

### Its prompt

- **A reading list, in order:** the project's instructions, the build's state notes and the driver's
  checklist, the build model's skill (`/drive-grok`, `/drive-codex` or `/drive-agy`), then the plan
  sections and the phase.
- **Scope:** exactly which amendments and which phase, and what it must not touch.
- **How to run things headless:** the build model with the harness's background option rather than
  `nohup` or `&`, which detach it and lose its result; bounded wait loops
  (`timeout 590 bash -c 'while pgrep -f "<pattern unique to this run>" >/dev/null; do sleep 20; done'`,
  first letter of the pattern in brackets so it does not match itself; exit 124 means still running,
  so loop again); the test suite the same way, output to a file, the exit code read from the file.
- **The build model's brief** keeps its self-review and review loop, and names the project's clean-code
  skill for each language the phase touches, where it has one.
- **Which reviewers it may use**, by name: one outside model for the deep read, a small model for fix
  checks. The prompt chooses models, not the driver.
- **The hard rules:** commit by path; no push, reset, checkout, stash or rebase; kill by exact process
  id; a failing test is read and fixed, never re-run unchanged in the hope it passes.
- **When to stop and ask:** write the question to a file the planner watches, then end the run. And
  when to stop at the close without writing the close entry.
- **A report file it rewrites as it goes, and a decisions file** for every call it made without asking.

### Watching it

Watch its commits, its questions file and its process (`pgrep -f` on a pattern unique to this run,
bracketed the same way). Do not touch the tree while it runs mutations, and point any reviewer you
launch yourself at committed code only.

### What to expect

- **Good at:** checking the build model's work itself and finding what its report left out, ruling on
  the build model's halts from the plan and recording each ruling, stopping when its permissions make
  the prompt impossible.
- **Watch for:** tests committed before their mutations were run. A first-party run of each mutation,
  once, is not optional; repeating one whose test and code have not changed is waste.
- **A killed run can leave mutations in the tree.** Compare the tree with the last commit, restore only
  the files it broke, and clear bytecode caches.
- **Cost:** rework is heavy unless the briefs spell out expected test shapes, and wall time is mostly
  the build model's round trips.
