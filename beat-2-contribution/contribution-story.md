# Contribution: Docs site: add a connector page for Metabase

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Tabarek Ayad Al-Mkhebir
**GitHub Username:** TabarekAyad
**Issue:** https://github.com/nimbus-agent/Nimbus/issues/1272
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

**Unit 6: Installed the voice guard, posted the claim comment, and wrote the repo memory file.**

Installed the voice-guard hook and voice guide, replaced repro-check's and plan-check's sandbox scopes with wild-repo scopes, and applied the scope-feasible rubric patch. Two things broke during the claim comment: the first posting sent the old HHS draft to the Metabase issue because the file hadn't been updated yet, requiring a delete and rewrite; repro-check then rejected the corrected draft for promising the outcome ("I'll follow up once it builds cleanly") rather than the next step, so I removed the outcome clause before it passed. I created CLAUDE.local.md in the Nimbus fork with the 9-section .mdx page pattern derived from existing connector pages, Vault key locations, build commands, and CLA requirements, then excluded it from git via `.git/info/exclude`.

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

---

## Why I Chose This Issue

My issue-scout search ran three passes before I landed on this issue. The first full scan returned five rejects: three sktime issues each already had an open pull request within hours of being filed, a cognee issue was an empty placeholder submission, and a zarr-python issue had been open for eight years with an unresolved design debate over SI vs. IEC units. After that scan I updated the search strategy to exclude sktime, drop issue bodies under 100 characters, and prefer repositories in the 1,000–10,000 star range. A second direct-URL grade accepted HHS/simpler-grants-gov #5289 and Altinn/dialogporten #2427, but I ran a third pass with eight URLs to compare more options before committing.

In Scan 3 I graded HHS/simpler-grants-gov #5289, nimbus-agent/Nimbus #1261 #1263 #1264 #1271 #1272, agntcy/coffeeAgntcy #585, and Altinn/dialogporten #2427. The scout accepted six and rejected two: coffeeAgntcy #585 failed scope-feasible (the author had no complete proposal) and Altinn #2427 also failed scope-feasible under the patched rubric (implementation TBD, blank acceptance criteria). Altinn had accepted in Scan 2 — it flipped to reject in Scan 3 because scope-bounded had been replaced with scope-feasible between the two runs, and that check caught the blank acceptance criteria the old one missed.

For nimbus-agent/Nimbus #1272 (“Docs site: add a connector page for Metabase”), the scout returned **accept** with a difficulty of **moderate**: the source files live in an external repository (nimbus-agent/nimbus-mcp-servers), which means I need to read across two repos to derive every claim, but the connector itself is the simplest of the five Nimbus issues I graded — three read-only tools, no HITL-gated write tools, and two vault keys.

I chose this over HHS #5289 because it aligns more directly with my background. I work with data and analytics tools, and Metabase is a BI platform I have context for. The contribution is a documentation page, so there is no TypeScript or gateway code to navigate on a first contribution — just reading the connector source carefully and writing an accurate .mdx file. That bounded scope is what I want on a first real PR: a task I can complete fully without needing to understand the whole codebase.

What I hope to learn: how a maintainer-assigned open-source contribution moves from a claim comment to a merged PR, how the Astro Starlight docs stack is structured, and what accurate source-of-truth documentation looks like for an MCP connector.

Honest assessment of the scout: it needed three scans and a rubric patch to find this issue. The first scan returned nothing claimable because the strategy hit sktime, which is too high-velocity for a “fewest comments” ranking signal. The rubric patch — scope-feasible replacing scope-bounded — was necessary because the original check rejected most real issues by treating any open edge as a failure. After both fixes the scout worked well: it surfaced a clean set of Nimbus connector-docs issues and graded them consistently.

**Claim comment:** https://github.com/nimbus-agent/Nimbus/issues/1272#issuecomment-7262327791

**Toolkit**

- Tool: issue-scout, using my configured search strategy and rubric; I ran a full scan (Scan 1), then two direct-URL grading passes (Scan 2: 2 URLs; Scan 3: 8 URLs).
- What it produced: Scan 1 returned five rejects — three sktime issues had open PRs, one cognee issue was an empty placeholder, one zarr-python issue had an eight-year design debate. Scan 3 accepted six issues including nimbus-agent/Nimbus #1272 with verdict accept and difficulty moderate.
- Difficulties: Scan 1 found nothing claimable; sktime is too high-velocity for a “fewest comments” strategy. The original scope-bounded check rejected issues with any open edge, which is too strict for the wild. Altinn flipped from accept to reject after the rubric patch, showing the old check was letting through issues with blank acceptance criteria.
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
