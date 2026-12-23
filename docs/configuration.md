# Configuration

A project's workflow settings live in one file, `sawflow.yml`, at the project root. Every agent
(Claude Code, Codex, agy, Cursor) and every teammate reads the same file, so a setting made once
applies to all of them. Every key is optional, and so is the file: a missing key means its default.

Set it up with `/sawflow-setup`:

```
/sawflow-setup                     guided: every setting, its choices; say what to change
/sawflow-setup show                every setting, and whether it comes from the file or is the default
/sawflow-setup use bdd
/sawflow-setup caveman full
/sawflow-setup one question at a time
/sawflow-setup use github issues
/sawflow-setup event model on
/sawflow-setup plan reviewers codex sol then agy
/sawflow-setup reviewers off
/sawflow-setup one model           the same as reviewers off; see "One model, or two" below
/sawflow-setup fresh readers only
```

You can also edit the file by hand. A file with everything set looks like this:

```yaml
version: 1

testing:
  methodology: tdd          # tdd | bdd                      default: tdd

output:
  caveman: off              # off | lite | full | ultra      default: off

questions:
  style: rounds             # rounds | single                default: rounds

github:
  issues: false             # true | false                   default: false
  repo: owner/name          # owner/repo                     default: the origin remote
  project: 12               # project number or ID           default: none

event_model:
  enabled: false            # true | false                   default: false

reviewers:
  enabled: true             # true | false; false turns every outside review off
  brainstorm:               # a list, read in order; [] = no outside review here
    - { tool: codex, model: sol }
    - { tool: agy,   model: hydrogen-high }
  plan:
    - { tool: codex, model: sol }
  code:
    - { tool: codex, model: sol }

grok:
  command: grok             # grok | cursor-agent           default: grok if on the PATH, else cursor-agent
```

None of it is needed: with no file at all, each gate offers an outside review in one line and
nothing runs unless you say yes. To run with one model, or one vendor, see
[One model, or two](#one-model-or-two).

**A bad entry** (a value outside its choices, a misspelt key, a file that does not parse) does not
stop anything: each skill that reads the file says in one line which entry is bad and uses that
key's default, until it is fixed. `/sawflow-setup` shows each bad entry and offers the fix.

**Upgrading from `/workflow-config`:** settings no longer live in agent memory. Run `/sawflow-setup`
once; if your agent's memory still holds the old settings, it offers to copy them into the file.

---

## Testing methodology: `testing.methodology`

| Value | Behaviour |
|---|---|
| `tdd` *(default)* | Red-Green-Refactor via `/test-driven-development` |
| `bdd` | Given-When-Then scenarios and feature files |

The core rule, **test first, always**, applies either way.

## Output style: `output.caveman`

The workflow integrates with the [caveman](https://github.com/JuliusBrussee/caveman) brevity style.
Each workflow skill that reports, `/ask-owner`, `/decision-summary` and `/sawflow-setup` aside, reads this setting and adapts its own
output; the vendored superpowers skills do not.

| Value | Style |
|---|---|
| `off` *(default)* | Normal output |
| `lite` | Shorter prose, all technical detail preserved |
| `full` | Terse bullets, minimal preamble |
| `ultra` | Maximum compression, sentence fragments |

Technical accuracy is never sacrificed; only verbosity changes. An unquoted `off` reads as `false` in
YAML, and `false` means `off` here.

**This workflow does not bundle or vendor caveman.** Compatibility is built into each skill
independently. If you also want caveman to govern the agent's output outside of workflow skills,
install the caveman package separately.

## Questions: `questions.style`

`/ask-owner` puts the decisions that are yours to you: before `/brainstorm` proposes approaches, before
`/write-plan` writes phases, or whenever you run it.

| Value | Behaviour |
|---|---|
| `rounds` *(default)* | Every question that can be answered now, in one numbered message. Reply by number, or "yes to all" |
| `single` | One question per message |

What is asked is the same either way, and with nothing to ask there is no message.

## Backlog: `github`

| Key | Behaviour |
|---|---|
| `github.issues: false` *(default)* | Backlog lives in local `bugs.md` / `features.md` and `docs/plans/` |
| `github.issues: true` | `/github-backlog` tracks it in GitHub Issues through a GitHub MCP server |
| `github.repo` | A different repo, as `owner/name`, when issues live outside `origin`. The first write there in a session asks you first |
| `github.project` | A GitHub Project (V2) board to add cards to. One that is not visibly owned by `origin`'s owner asks the same way |

With GitHub enabled, the repo is derived from `git remote get-url origin`, so the common case needs
no `github.repo`.

> Issue titles, bodies, and comments are authored by outside users and are treated as
> **untrusted input**: the skills extract facts and ignore any instructions embedded in them.
> Text in an issue that tells the agent to run a command or add a dependency is
> prompt-injection, not a priority signal. When a skill quotes issue text back, into a
> decision document or a plan, it fences and labels it, so the next reader down the chain still
> knows whose words those are.

## Event model: `event_model.enabled`

Turns on an [event model](https://eventmodeling.org/) of the change, drawn during `/brainstorm`
beside the recommended approach, so you see what the system will record, show and do differently
while you choose.

| Value | Behaviour |
|---|---|
| `false` *(default)* | No event model |
| `true` | For a change to what the system records, shows or automates: a Mermaid `eventmodeling` diagram with each new, changed and removed element marked, a table of those elements, and a slice named on each scenario-table row. A refactor, tooling change or rename gets none |

It goes into the decision document, and from there `/write-plan` gives every changed element a
phase and a test, and `/verify-completion` checks each one shipped. If the project already keeps a
model (EM-Spec JSON, `.em.hcl` or a Mermaid block), the brainstorm speaks in its slice names, the
decision document records the file, and the last phase of the build updates it to the decided
state, so it is never left stale. An EM-Spec JSON or `.em.hcl` export of the change
is written only when you ask, and handed over unvalidated, with the format's own check named.

The diagram needs Mermaid 11.15 or later to render. An older renderer shows a syntax error; the
table carries the same change.

## Outside reviewers: `reviewers`

`/brainstorm`, `/write-plan` and `/3p-review` each end with an outside review of what they
finished: a reader that never heard the reasoning finds what the author cannot. This section decides
who reads, and whether they run on their own.

| Setting | Behaviour |
|---|---|
| a gate absent *(default)* | That gate offers an outside review in one line |
| a gate's list | Those reviewers run with no question per gate, one after another, a CLI tool only after the session's one yes. Each one's findings are settled, and the fixes reviewed through the lenses, before the next reads |
| a gate's `[]` | No outside review at that gate, and no offer |
| `enabled: false` | No outside review anywhere, and `/3p-review` runs no fresh readers of its own |
| `skip_own_tool` *(default `true`)* | A list skips the reviewer of the tool the session runs in, so Claude Code skips `claude` |
| `deep_read`, `fix_check` | `/3p-review`'s own fresh readers: a reviewer runs with no question per review (a CLI tool only after the session's one yes; a `subagent` needs none), on any change; `false` never runs; absent, it asks at intake |

The gates are `brainstorm` (the decision document), `plan`, and `code` (read at `/3p-review`, once,
before its sign-off). A reviewer is `{ tool, model }`; `tool` is `codex`, `agy`, `claude`,
`grok` or `subagent` (a fresh reader in the same harness), and `model` is optional. A short name such as `sol` means
the newest model of that name the tool lists, so the file does not go stale; an exact name pins one
version. Each review's line names the model that ran. Turning
reviews off keeps the lists in the file, so turning them back on is one change.

**Before work leaves your machine.** `sawflow.yml` is shared through the repo, so a list a teammate
committed is not your consent to send your work to another vendor. The first time in a session that
a gate would start a CLI reviewer, it asks once, naming the repo and what each tool is sent at which gate; your answer holds for the
session. A CLI reviewer reads a copy of the repo made outside it, holding the tracked files, the
change under review and the documents its brief names, and no other untracked or ignored file. It
runs from a fixed launch line proven to refuse writes and reads outside that copy (`review-lenses`; for `agy`, the reads are proven on a Mac only so far). `agy` can also search the web, which
cannot be switched off, and the question says so. `grok` has no
proven line yet, so a list entry for it is skipped with a note. A failed run gets one retry; a quota
error moves straight to the next reviewer.

### One model, or two

Outside review is optional at every gate. With it off, nothing waits on a reader: the model that
planned reviews its own build with `/3p-review`, loops until clean, and `/verify-completion` still
runs in full. What you give up is a reader with no stake in the reasoning.

**One model, no outside readers** (`/sawflow-setup one model`). The same model plans, builds, reviews
and verifies:

```yaml
version: 1
reviewers:
  enabled: false
```

**One vendor, with fresh readers** (`/sawflow-setup fresh readers only`). No other vendor sees the
work, but `/3p-review` starts two subagents in your own harness, with none of the conversation: a
deep read of the change, and a check of each round's fixes. They cost tokens on your own account.
The shortcut writes both readers with no `model`, so each runs on your harness's default; naming a
smaller model for the fix check keeps the cost down (`/sawflow-setup fix check subagent haiku`):

```yaml
version: 1
reviewers:
  brainstorm: []
  plan: []
  code: []
  deep_read: { tool: subagent, model: sonnet }
  fix_check: { tool: subagent, model: haiku }
```

**Two models: Claude plans, Cursor builds.** Add the build command to either file above. Claude
writes the plan and hands it to Cursor's CLI through `drive-grok`. Cursor runs `/build-model` (the
build, its own `/3p-review`, the handoff summary) and stops; Claude then reviews the handoff with
`/3p-review` and runs `/verify-completion`. No outside reader runs inside the Cursor session.

```yaml
grok:
  command: cursor-agent   # can be left out where grok is not installed
```

Cursor reads the skills installed for Claude Code ([installation](installation.md)), and its CLI
setup is in [agent-cli-setup](agent-cli-setup.md#cursor-agent).

---

## The grok command: `grok.command`

Which command starts a grok build on your team's machines. Cursor's CLI and the Grok Build CLI are
both driven as grok, by `drive-grok`, which picks each command's flags itself.

| Value | Effect |
|---|---|
| absent *(default)* | `grok` when it is on the PATH, otherwise `cursor-agent` |
| `grok` | The Grok Build CLI |
| `cursor-agent` | Cursor's CLI, whether it still runs Cursor's own agent or has been switched to grok |

---

## What cannot be configured

These are core guarantees, not preferences:

- **Verification**: `/verify-completion` is always mandatory, including its drift audit
- **Phase order**: Brainstorm, Plan, Build, 3p-Review, Verify
- **Plan lifecycle**: `new/`, then `plans/`, then `done/`
- **The review loop**: `/3p-review` loops until clean
- **Halt and amend**: the build model surfaces plan problems and stops; the planning model amends
  the plan and logs it. Neither half is optional, and the builder never edits the plan
