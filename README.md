# dsh-review-template

A fixed output format for read-only reviews, so a review stays a review.

## The problem

Ask an agent to "review this architecture" and you often get back a rewrite. Ask for "anything wrong?" and you get "there may be some performance considerations" — a sentence that commits to nothing and tells you nothing.

Two failure modes, one root cause: no enforced format.

## The fix

Three rules, encoded in `SKILL.md`:

1. **Look is not change.** A review produces a document, never an edit.
2. **Every finding is graded.** Certain / Risk / Unknown. Nothing else.
3. **The report ends with what wasn't read.** So "reviewed" never quietly means "read half of it".

## The three grades

| Grade | Means | Must include |
|---|---|---|
| **Certain** | Has evidence; will break | Location (file:line) and the reasoning chain |
| **Risk** | Breaks under a stated condition | The condition |
| **Unknown** | Not enough information | What's missing to decide |

Anything that fits none of these is not a finding. Delete it.

Bad: "This might have concurrency issues."
Good: "Risk — `executor` reads `approved` proposals with no `FOR UPDATE SKIP LOCKED` (4.2.4). With two executor instances, both can claim the same proposal and write back twice. Trigger: horizontal scaling past 1 instance."

## What the report looks like

```markdown
# REVIEW — <object>

> Scope: read-only. No files modified.
> Date: 2026-12-04

## Certain
### 1. Status `executing` has no legal entry
- Location: 4.4.1 CHECK constraint vs 5.4 event table
- Evidence: CHECK allows it; the state machine draws it; no clause assigns it
- Consequence: concurrent execution, or a dead state
- Fix: executor claims via CAS `approved -> executing`

## Risk
### 6. Duplicate task dispatch
- Trigger: event redelivery while `tasks` lacks a unique constraint

## Unknown
- Whether the vendor will ship write APIs before Phase 2

## What's good
- Single write channel (⑱) is clean
- Splitting by function rather than domain avoids self-grading

## Priority
| P0 | 1, 3, 4 | duplicate writes, lost events |
```

Two sections are not optional:

**What's good.** A review with only problems gives you no calibration — you can't tell whether the author did well and the reviewer is harsh, or the thing is genuinely bad.

**What wasn't read.** State it plainly. In a real review this section once said "didn't read the archived design notes" — and reading them later revealed the main doc had silently overruled a prior decision. The omission was the most important line in the report.

## Before you publish, three questions

1. Did I modify any file? If yes, revert it or label it explicitly.
2. Did I write any suggestion as if it were already done?
3. Did the scope drift from "review the plan" to "change the logic"?

## Research variant

When the task is investigation rather than review, the skeleton changes:

```markdown
## 1. Conclusion (answer first)
## 2. Evidence (source per claim)
## 3. Uncertainty (what wasn't checked, and why)
## 4. Next steps
```

The difference: evidence needs a source — URL, filename, line number. Not an undated assertion.

## Install

```bash
# as a skill
cp -r dsh-review-template ~/.dsh/skills/

# or just paste SKILL.md into your system prompt
```

## Files

```
SKILL.md     the rules and the report skeleton
```

## License

MIT
