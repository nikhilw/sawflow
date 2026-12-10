# Setting up agent CLIs, and the Claude phase driver

For people, not agents. The `drive-*` skills say how to launch each CLI for the workflow; setting up
the machine they run on is yours to do, once, by hand, because it changes another tool's permissions.
CLIs change; check `--help` before relying on a flag. Paths below use `$HOME`; never write `~` into a
config file, because agy rejects it.

## Workflow skills

Install the skills where your agents read them: per project with `./install.sh --local <project>`
(into the project's `.agents/skills/`), or user-wide with `npx skills`. Point every CLI at that one
directory rather than copying the skills around. cursor-agent reads `AGENTS.md` in the repo, and the
skills through the prompt.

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
If you keep cursor's allowlist as the source (*cursor-agent*, above), copy it into agy's format; this
**replaces** agy's allow list and keeps its other keys. Launch agy once first so the file exists:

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

cursor's `Mcp(...)` entries are not copied; agy's syntax for MCP permission entries has not been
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

Experimental: whether a mid-tier model can drive as well as the planner is an open question.

The phase driver does the planner's build-time job for one phase: it writes the build model's briefs,
launches and watches it, checks every run itself (the diff, every new test, the mutations), runs the
reviews, amends the plan, and stops before the phase is closed. The planner then closes the phase: it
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
  checklist, the build model's skill (`/drive-cursor`, `/drive-codex` or `/drive-agy`), then the plan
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
