# Review levels, and which model runs each
For a long build that splits planning, building and reviewing across models. Each level catches what
the one before it cannot. Costs are rough orders of magnitude, to compare the levels, not quotes.

## The levels

| Level | When | Who runs it | What it catches | Cost |
|---|---|---|---|---|
| 1. The plan's own passes | While writing the plan | The planner, `/write-plan`'s ten passes, with a caller trace from the type checker or graph | Design gaps, unnamed callers, plans that cannot build in order | Planner's time |
| 2. Outside plan review | After level 1, before the plan is approved | An outside model, read-only: a fresh subagent on another model, or another CLI | What the planner assumes: missed callers, wrong line ranges, rules that do not hold | About a dollar a round, or none on another provider's quota |
| 3. Pre-build review of a phase group | At the start of each launch: the whole plan for the first, the batch's phases for a later one | The build model itself (`/build-phase`, *Plan Review*), which can halt the build; never an outside model | Drift between the plan and code that moved since; findings from earlier phases not yet applied | Build model's time |
| 4. Re-review of closed phases | After the planning model amends the plan's rules mid-build, in the owner's session | An outside model the planning model runs, against the new rules; never started by the build model | Closed phases that break a rule added later | As level 2 |
| 5. The driver's check of every build run | After each build-model run | Whoever drives the build: the planner, or a phase driver | Hollow tests, claims the build model did not do, files it should not touch | Driver's time |
| 6. Mutation check | Once, after the run that wrote the test; again only if that test or its code changes | The driver, never the build model's word | Tests that pass with the code broken | Minutes per mutation |
| 7. Deep post-build review | Once per `/3p-review`, at its first round, after the last phase is built; per phase only when the owner runs the phase driver ([agent-cli-setup.md](agent-cli-setup.md)) | A capable model with none of the build's context (`/3p-review`'s deep read) | Behaviour changes from the main branch, missed rules, design problems in the built code | One to several dollars, growing with the diff |
| 8. Fix check | On each review round's fixes, once the reviewer's own lens review of them is done | The smallest model tier, fresh, given only the fixes and the findings (`/3p-review`'s fix check) | Findings not really fixed; new breakage in the rework | Cents |
| 9. Close gates | End of phase | The planner itself: the full suite, type check, lint, and any mutation nothing first-party has witnessed | Anything the reviews and the driver did not run | The suite's wall time |

Levels 7 and 8 are built into `/3p-review`: on the models `sawflow.yml` names (`reviewers.deep_read`,
`reviewers.fix_check`), or on models you choose at intake when the harness can start a fresh
subagent. Level 2 runs on its own when `reviewers.plan` lists reviewers, once, before approval. Level 3 is the
build model's own, at the start of every launch; no outside reviewer runs between batches (`drive-grok`,
*Long plans must be launched in phase batches*). The rest are what a long build adds around the workflow's gates.

## Rules that hold at every level

- **Every finding is verified first-party before acting**, against the main branch for "as today",
  and against the plan's state after the earlier phases for a later phase. Reject only on running
  evidence, never on a grep that found nothing.
- **After every review, apply each finding to every later phase it reaches** before the next review
  starts (`/write-plan`, *When a build halt comes back*, step 3).
- **Reviewers read committed code** whenever a build or mutations are running in the tree.
- **Each brief lists what is already known or ruled**, so the reviewer spends on new problems.
- **Reviewers run in sequence** (`review-lenses`, RL-9). Start the next only when the last has reported
  and its findings are settled, fixed and read through the lenses in rounds until the gate's end rule
  is met. Reviewers of the same work never run
  together, whatever their quotas. Two may run together only on different work, drawing on unrelated
  quotas. Leave about five minutes between reviewers on one quota; stop at the first quota
  error and switch reviewer.
- **A CLI reviewer reads a snapshot, never your working tree**: a clone at HEAD with the change and
  `REVIEW-CHANGE.diff` in it (`review-lenses`, *The snapshot a CLI reviewer reads*). Chain the setup
  with `&&` so a failed clone cannot start the reviewer in the wrong place.
- **Other providers' models first** where they find as much, so the planner's own credit goes further.

## Who not to use

- **Not a large model for fix checks.** The smallest tier does them for cents and finds real gaps.
- **Not the model that wrote the code to certify it.** A build model's report is a claim; the code
  is signed off by a model that did not write it.
- **Not the planner's own expensive model for everything.** Keep it for planning, verifying and
  closing, and spend the reviews on cheaper or other-provider models where they find as much.

## Where each one's mechanics live

Each agent CLI has a skill, installed with the rest, with its modes as headings:

- `drive-claude`: the reviewer (deep read and fix check)
- `drive-agy`: build model and reviewer
- `drive-codex`: build model and reviewer, on its higher model
- `drive-grok`: build model, and what goes wrong with any headless build model
- `drive-cursor`: build model, on a machine where `cursor-agent` is still Cursor's own agent

Machine setup for cursor-agent, grok and agy, and the Claude phase driver, are in
[agent-cli-setup.md](agent-cli-setup.md).

The read-only launch line every gate uses for a reviewer is in `review-lenses`, *Launch lines*.
