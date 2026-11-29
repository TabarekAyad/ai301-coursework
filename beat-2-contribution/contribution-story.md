# Contribution: Transcription API (/v1/audio/transcriptions) for whisper

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Tabarek Ayad
**GitHub Username:** TabarekAyad
**Issue:** https://github.com/vllm-project/production-stack/issues/410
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

**Unit 6: [one line on the tool work]**

[2-4 sentences: the voice-guard, the repo-memory file. What broke or
fell short, and what changed because of it. "Nothing broke" counts when
it is true - say how you know.]

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

---

## Why I Chose This Issue

My issue-scout search surfaced five rejects, including issues with open pull requests, an empty placeholder, and a long-running design debate, so that scan did not give me a claimable pick. I then directly graded three candidates: production-stack #410, production-stack #667, and aibrix #3100. The scout accepted #410 and rejected #667 because active work made its claim status unclear, and #3100 because it was an umbrella call for testing. Issue #410 asks for one POST transcription route in `main_router.py` that proxies to vLLM with httpx. My scout's read-out called it **moderate** difficulty, an inference based on the FastAPI route and async proxy; the grading JSON itself did not contain a difficulty label. The scout also treated two 2025 claim comments as stale because there was no maintainer acknowledgment or linked PR, so I will verify the current claim status before starting work.

I chose this issue because it is a concrete Python/FastAPI task in an actively maintained AI serving project, and the maintainer marked it good first issue. It fits my interest in backend work and builds on the API and documentation work I have already done; I want to learn how an upload endpoint and asynchronous HTTP proxy fit into a serving stack, and how to validate that behavior end to end. The scout was useful for making its evidence visible, but the first wild scan found no viable issue and its old scope check treated open design edges as rejection reasons. The Unit 6 patch changes scope into a floor for whether an issue is one identifiable piece of work, then reports open edges as difficulty instead. The direct grading also inferred moderate difficulty without actually printing that note, and its “stale claim” judgment is a point I need to recheck on GitHub. **Claim comment link:** claim pending — 2026-11-28.

**Toolkit**

- Tool: issue-scout, using my configured search strategy and rubric; I ran a wild search, then directly graded three candidate URLs.
- What it produced: the search returned five rejects. Direct grading accepted production-stack #410, rejected #667 for unclear active claim signals, and rejected aibrix #3100 as an umbrella. The summary called #410 moderate difficulty, inferred from the route and async proxy; the JSON verdict did not include a difficulty note.
- Difficulties: the search produced no claimable result, the earlier `scope-bounded` check was too strict about open edges, and the tool inferred a difficulty label without emitting it in the structured result. The stale-claim assessment for #410 also needs a fresh check before work begins.
- What changed: on 2026-11-28 I applied the Unit 6 scope patch in `tools/issue-select/rubric.md`: replaced `scope-bounded` with `scope-feasible`, so only work without one identifiable piece fails; open edges, “etc.”, and multi-file work now affect the difficulty note, not the verdict. I added the required difficulty-note guidance and recorded the distinction here. I would also make the read-out clearly label inferred difficulty and recheck claim evidence at claim time.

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
