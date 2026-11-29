# Contribution: Update browserlist

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Tabarek Ayad Al-Mkhebir
**GitHub Username:** TabarekAyad
**Issue:** https://github.com/HHS/simpler-grants-gov/issues/5289
**Pull Request:** [GitHub PR link, once opened]

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Built and tuned issue-scout for issue search and grading**

I configured issue-scout's search strategy and rubric, then used it to scan and grade candidate issues. The initial scan returned five rejects, including issues with open pull requests, an empty placeholder, and a long-running design debate; direct grading later accepted one pick and rejected two for scope or unclear claim status. I updated the search strategy to exclude sktime, filter out issue descriptions under 100 characters, and prefer repositories with 1,000–10,000 stars; I left the rubric unchanged because its checks were consistent with the evidence.

**Unit 6: Installed the voice guard and updated skills for real-repo work.**

Installed the voice-guard hook and moved the voice guide to its canonical home; replaced repro-check's and plan-check's sandbox scopes with the wild-repo scopes; applied the Unit 6 scope patch to the rubric. The claim comment I posted through Claude Code was blocked three times because the claude CLI was not on PATH for the hook; fixing the path let the fourth attempt pass. The repo-memory file (CLAUDE.local.md) is not yet created because the target repo is not yet cloned; that is Unit 7's first step.

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

---

## Why I Chose This Issue

My issue-scout search ran two passes before I had a claimable pick. The first full scan returned five rejects: three sktime issues each already had an open pull request, a cognee issue was an empty placeholder submission, and a zarr-python issue had been open for eight years with an unresolved design debate over SI vs. IEC units. After that scan I updated the search strategy to exclude sktime (every low-comment issue had an open PR within hours of being filed), drop issue bodies under 100 characters, and prefer repositories in the 1,000–10,000 star range. I then directly graded HHS/simpler-grants-gov #5289, “Update browserlist.” The scout gave it a verdict of **accept** and a difficulty of **straightforward**: the task is a single command (`npx update-browserslist-db@latest`) with three explicit acceptance criteria checkboxes, zero assignees, zero linked PRs, and zero comments. The repo's CONTRIBUTING.md explicitly states AI assistance is permitted.

I chose this issue because it is a clean, bounded first contribution with no ambiguity about scope or claim status. The fix is small enough that I can get the full contribution workflow — clone, branch, build, test, PR — right on a first attempt without getting lost in a large subsystem. I want to learn how a government-stack open-source project's CI is wired and what a merged PR looks like from start to finish. The scout was useful but needed two rounds: the first scan produced nothing claimable and the old scope-bounded check was stricter than real-repo work warrants. The Unit 6 patch replaced scope-bounded with scope-feasible, which treats open edges as a difficulty note instead of a rejection; the direct grading in the second pass worked cleanly. **Claim comment:** https://github.com/HHS/simpler-grants-gov/issues/5289#issuecomment-7249469245

**Toolkit**

- Tool: issue-scout, using my configured search strategy and rubric; I ran a full scan (Scan 1) and then directly graded HHS/simpler-grants-gov #5289 by URL (Scan 2).
- What it produced: Scan 1 returned five rejects — three sktime issues had open PRs, one cognee issue was an empty placeholder, one zarr-python issue had an eight-year design debate. Scan 2 accepted #5289 with verdict accept and difficulty straightforward.
- Difficulties: Scan 1 found no claimable issue; sktime is claimed too fast for a “fewest comments” strategy. The earlier scope-bounded check rejected issues with any open edge, which is too strict for the wild.
- What changed: updated the search strategy to exclude sktime, filter short issue bodies, and prefer mid-tier repos. Applied the Unit 6 scope patch on 2026-11-28: replaced scope-bounded with scope-feasible and added the difficulty-note section to the rubric.

---

## Understanding the Issue

**Problem Description**

[In your own words, what is broken or missing?]

**Expected Behavior**

[What should happen?]

**Current Behavior**

[What actually happens?]

**Affected Components**

[Which parts of the codebase are involved?]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Reproduction Process

**Environment Setup**

[What a stranger would need to stand this up: your operating system,
the relevant versions (language, runtime, package manager, the project
itself), and how you set the project up. Then the challenges you faced
and how you solved them, or that none came up.]

**Steps to Reproduce**

1. [Step 1]
2. [Step 2]
3. [Observed result]

**Reproduction Evidence**

- **Commit showing reproduction:** [link to commit in your fork]
- **Screenshots/logs:** [if applicable]
- **My findings:** [what you discovered during reproduction; an
  honest, evidenced cannot-reproduce that led you to re-pick or ask
  the maintainer belongs here and costs you nothing]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Solution Approach

**Analysis**

[Your analysis of the root cause: what is causing the issue, traced
to the files and functions involved.]

**Proposed Solution**

[High-level description of your fix approach, and what you are
deliberately NOT changing.]

**Implementation Plan**

1. [Modify file X to do Y]
2. [Add or change Z]
3. [Update tests]

[Record deviations here as they happen: what changed mid-build and
why. A recorded deviation is honest work; silent drift is not.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Testing Strategy

[What observable checks prove the fix: your reproduction steps re-run
against the built change (before and after), and the repo's own test
suite or checks with the outcome shown. "Tests pass" with nothing
observable named is not a strategy.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Implementation Notes

[A running log, added to as you work. Date each entry. What you
built, decisions you made when you made them, wrong turns included.]

**[Date]**

[Entry]

**[Date]**

[Entry]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Pull Request

**PR Link:** [GitHub PR URL when opened]

**PR Description:** [what the PR says; much of the content above
adapts into it]

**Maintainer Feedback:**

- [Date]: [feedback received, or "none yet"; silence is a normal
  state and costs you nothing]
- [Date]: [how you addressed it]

**Status:** [Awaiting review / Iterating / Merged / Closed. The
status is a fact you record, never a grade: the PR is graded as
opened.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Learnings and Reflections

**Technical Skills Gained**

[What you learned technically, named concretely.]

**Challenges Overcome**

[What was hard and how you solved it; point at the real events, the
Toolkit blocks above are full of them.]

**What I'd Do Differently Next Time**

[Reflection on your process.]

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- [Link to documentation that helped]
- [Discussion, issue, or post that helped]
