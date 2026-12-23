# The Workflow, Simplified

A short version of [workflow.md](workflow.md). It shows the shape of the workflow and leaves out
the detail. When the two disagree, [workflow.md](workflow.md) and the skills are right.

Every change goes through five steps, in order:
**Brainstorm → Plan → Build → Review → Verify**.

The workflow is **intent-audited**. Brainstorm writes down what you meant to build and why, in
business terms, before any code exists. Verify, at the end, audits what shipped against that
intent. Everything in between is there to carry the intent through without losing it.

The diagram shows the main path and the one loop
you will meet most: a build that stops because the plan is wrong. The other loops are in the rules
below.

```mermaid
flowchart TD
    Start([A feature, bug or task]) --> B["1 · Brainstorm<br/>capture your business intent,<br/>ask what is yours to decide,<br/>compare approaches, you pick one"]
    B --> P["2 · Plan<br/>asks what is still undecided,<br/>turns the intent into phases,<br/>reviewed before you see it"]
    P --> A{"You approve<br/>the plan?"}
    A -- "revise" --> P
    A -- "yes" --> BU["3 · Build<br/>this model or another one,<br/>one phase at a time"]
    BU -. "plan is wrong:<br/>stop, fix the plan" .-> P
    BU --> R["4 · Review<br/>fresh eyes on the whole change,<br/>fix until clean"]
    R --> V["5 · Verify<br/>audit what shipped against your intent<br/>+ full tests, plan checklist"]
    B -. "intent: the baseline" .-> V
    V --> Done([Done, plan archived])
```

## The five steps

| Step | Skill | What happens | What it leaves behind |
|---|---|---|---|
| 1. Brainstorm | `/brainstorm` | Pins down your business intent: the problem, what the user should end up seeing, and why. Looks at what the code already does, asks you what only you can decide, then proposes a few approaches against that intent, and challenges the obvious one. You choose. No code. | A decision document in `docs/discussions/`: your intent, what you chose, what you rejected, what the user will see, and a table of what changes and what does not; with the event model on, a diagram of the change too. The baseline verify audits against |
| 2. Plan | `/write-plan` | Asks you what nobody has decided yet. Turns the decision into phases with exact files, names and test commands, and maps every decision to the phase that carries it. Reviews its own plan. You approve it. | A plan in `docs/plans/new/`, moved to `docs/plans/` on approval |
| 3. Build | `/build-phase` | One phase at a time: write a failing test, make it pass, self-review, next phase. Full test suite at the end. | Code and tests |
| 4. Review | `/3p-review` | A reviewer that treats the code as someone else's, now its own. Finds problems, fixes them, re-checks, until nothing is left. | Reviewed code |
| 5. Verify | `/verify-completion` | Audits the finished work against your original intent: decision document to plan to code. Did we build what you meant, or something that drifted? Plus a fresh full test run and every plan requirement ticked off. | The plan moved to `docs/plans/done/` |

## Three rules that hold it together

1. **The builder never works around the plan.** If the plan is wrong or silent, the builder stops
   and says so. The planner fixes the plan and logs the change. A problem with the approach
   itself goes back to brainstorm.
2. **Review is done by fresh eyes.** The reviewer reads the decision, then the plan, then the
   code, as if someone else wrote it. When another model built it, the main model reviews it
   again on return.
3. **Verify audits against your intent, not just the plan.** Small, reasonable fixes during a
   build can add up to a different feature than the one you asked for, and the plan drifts with
   them. So verify reads the decision document, the plan and the code side by side. A difference
   nobody decided on stops the work until you rule on it. The original intent is never edited to
   match the code; an accepted difference is added below it, dated.

## Two ways to build

- **Same model:** the model that planned also builds, reviews and verifies.
- **Another model:** hand the plan file to a cheaper or faster model, or another tool, with
  `/build-model`. It builds, reviews its own work, hands back a summary, and stops. You bring the
  summary back to the main model, which reviews again and verifies.

See [multi-model.md](multi-model.md) for how the work is split.

## Where you come in

- Answering the questions that are yours, before the approaches and before the plan is written.
- Choosing the direction at the end of brainstorm.
- Approving the plan.
- Ruling on a halt that changes what was decided.
- Ruling on any difference between your intent and what was built.

Everything else runs on its own and tells you in one line.

## Optional extras

- `/ask-owner`: have any idea or plan questioned, outside the steps above.
- `/decision-summary`: a plain-words recap of what has been decided, any time.
- `/compact-brief`: suggested before the build and before verify, so a long session can be
  compacted without losing its place.
- Outside reviewers: other models that read the decision, the plan or the code, set up in
  `sawflow.yml` (see [configuration.md](configuration.md)).

For the full detail of every step, see [workflow.md](workflow.md).
