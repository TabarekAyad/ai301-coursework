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
**Pull Request:** https://github.com/nimbus-agent/Nimbus/pull/2232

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

**Unit 7: Installed the ship-gate hook and ran it on the fix branch before opening PR #2232.**

The gate caught two issues missed by manual testing: `bun` not on PATH required rewriting both manifest commands to use the full binary path (`%USERPROFILE%\.bun\bin\bun.exe`), and pr-precheck flagged two unsourced claims CoPilot had added to `metabase.mdx` — a "no universal SaaS host" note and an API key navigation path not present in the named source files. After removing those two sentences, the gate returned PASS on all four pr-precheck checks (plan-fidelity, test-decisive, diff-reviewable, standards-met). The ship-gate hook fires from the Claude Code session's starting directory, not the clone, so the PR was opened via `gh pr create` directly from a terminal inside the Nimbus clone.

**Unit 8: Installed the PR monitor, wrote the playbook, and ran it on PR #2232.**

The monitor read the PR thread (3 comments: CodeRabbit skip notice, CLA bot confirmation, and my CLA signature) and drafted a wait note — send nothing, because no maintainer feedback had arrived. I did not post anything, which matched the draft. The monitor's state label was `FEEDBACK-IN`, a false positive caused by counting bot comments and my own CLA signature as feedback; the monitor flagged this itself in the draft's notes. The draft also noted possible checklist wording improvements in the PR description (the typecheck row says "passes as part of `preflight:fast`" but `preflight:fast` did not pass as a whole), which I left for the next revision if a reviewer raises it.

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

The Metabase connector exists in Nimbus, but the docs site has no Metabase connector page. Users cannot find its authentication requirements, Vault keys, or available tools in the connector documentation.

**Expected Behavior**

The docs site should include a Metabase page following the existing connector-page format, with setup, authentication, Vault keys, indexed items, and read-tool details.

**Current Behavior**

At the pre-fix commit, `packages/docs/src/content/docs/connectors/` contains 33 `.mdx` pages, and `metabase.mdx` is absent.

**Affected Components**

The missing page is in `packages/docs/src/content/docs/connectors/`; its source facts come from `nimbus-mcp-servers/connectors/metabase/src/tools.ts`, `nimbus-mcp-servers/connectors/metabase/nimbus.extension.json`, and Nimbus's `packages/gateway/src/connectors/connector-secrets-manifest.ts`.

**Toolkit**

- Tool: repro-check plus direct source and directory inspection
- What it produced: A clean pre-fix reproduction showing 33 connector pages with no `metabase.mdx`, and a trace of the three Metabase tools and two Vault keys.
- Difficulties: The connector implementation spans an external source repository and the main Nimbus repository, so I had to verify facts across both.
- What changed: Chose a docs-only connector-page fix and documented the source files as the evidence for implementation details.

---

## Reproduction Process

**Environment Setup**

- OS: Windows 11 Home 10.0.26300
- Bun: 1.4.5 (`bun --version`)
- Node: 24.19.0 (`node --version`) — meets the issue's Node >= 22.12 requirement
- Repo: nimbus-agent/Nimbus, pre-fix commit `16446203e` (detached HEAD in a fresh temporary clone)

No setup challenges; a single clone and one checkout sufficed. The clone uses a unique GUID suffix so it cannot conflict with any existing Nimbus checkout on the machine.

**Steps to Reproduce**

1. Create a fresh temporary clone pinned to the pre-fix commit:
   ```powershell
   $repro = Join-Path $env:TEMP ("Nimbus-1272-repro-" + [guid]::NewGuid().ToString("N"))
   git clone https://github.com/nimbus-agent/Nimbus.git $repro
   git -C $repro checkout 16446203e
   Set-Location $repro
   ```
2. Confirm the checkout is at the pre-fix commit:
   ```powershell
   git rev-parse --short HEAD
   # Output: 16446203e
   ```
3. Check whether `metabase.mdx` exists:
   ```powershell
   Test-Path .\packages\docs\src\content\docs\connectors\metabase.mdx
   # Output: False
   ```
4. List all connector pages to confirm the page is absent:
   ```powershell
   Get-ChildItem .\packages\docs\src\content\docs\connectors\*.mdx |
     Select-Object -ExpandProperty Name
   ```
   Observed result: 33 `.mdx` files, no `metabase.mdx`.

Do not switch to `main` after this — `main` includes the fix commit and would show the file present.

**Reproduction Evidence**

- **Commit showing reproduction:** none — the repro uses a temporary clone; no fork commit was made
- **Screenshots/logs:** Directory listing at `16446203e` (33 connector pages, `metabase.mdx` absent; `Test-Path` returns `False`). As separate historical evidence: `git log --all --oneline --diff-filter=A -- packages/docs/src/content/docs/connectors/metabase.mdx` returns `d145db389 docs(connectors): add Metabase connector page`, confirming the file was added after the pre-fix HEAD.
- **My findings:** At `16446203e`, `metabase.mdx` is absent from `packages/docs/src/content/docs/connectors/`. The connector exists in `nimbus-mcp-servers` with three read-only tools and two Vault keys; the docs page had simply never been written. The pre-fix build page count (74) is inferred — the post-fix build produced 75 pages and the change adds exactly one docs page.

**Toolkit**

- Tool: repro-check, used to grade `claim-draft.md` and `repro-draft.md` against the five-check rubric for issue #1272
- What it produced: first run returned **reject** on the steps check — the original steps ran `git log` mid-sequence (revealing the fix commit already in history) then `git checkout main` (landing on the branch that includes the fix), so a stranger would see `metabase.mdx` present, contradicting the directory listing. Second run returned **accept** on all five checks after restructuring.
- Difficulties: the original steps self-contradicted: showing the fix commit in `git log` and then checking out `main` meant the file would be present, not absent, when the listing ran. The fix required rethinking the step order, not just patching one line.
- What changed: replaced `git checkout main` with a fresh clone + `git checkout 16446203e` before any path check; moved the `git log` fix-commit lookup into a separate "historical evidence" section so it cannot contaminate the reproduction sequence.

---

## Solution Approach

**Analysis**

The root cause is a documentation omission confirmed by the pre-fix reproduction: at commit `16446203e`, `packages/docs/src/content/docs/connectors/` contains 33 `.mdx` pages but no `metabase.mdx`. Metabase is implemented in the external `nimbus-mcp-servers` repository and bundled into the main gateway, and `connector-secrets-manifest.ts` declares `metabase.url` and `metabase.api_key`. The external connector source exports `metabase_get`, `metabase_list`, and `metabase_search`; its manifest declares `hitlRequired: []`. The maintainer directs that this connector use `nimbus vault set`, not `nimbus connector auth metabase`.

**Proposed Solution**

Add one Metabase `.mdx` connector page using the established page structure: frontmatter, description, indexed item type, `nimbus vault set` authentication commands and Vault keys, read-tools table, write-tools note, and see-also links. I will verify every claim against the issue's named source files before adding it. I will not change connector code, sync behavior, secrets handling, the docs navigation, or any unrelated documentation.

**Implementation Plan**

1. Create `packages/docs/src/content/docs/connectors/metabase.mdx` in the Nimbus clone on `docs/1272-metabase-connector-page`.
2. Derive the indexed item type and setup text from `nimbus-mcp-servers/connectors/metabase/README.md`; for this issue, document `metabase:dashboard` only.
3. Derive the three registered tools and `hitlRequired: []` from `nimbus-mcp-servers/connectors/metabase/src/tools.ts` and `nimbus.extension.json`.
4. Document `nimbus vault set metabase.url <url>` and `nimbus vault set metabase.api_key <key>`, plus the two Vault keys, rather than `nimbus connector auth metabase`.
5. On Node >= 22.12 with Bun available, run `bun run docs:build` and confirm the page exists at `/connectors/metabase/`, the build succeeds, and no tool or item type is documented without source evidence.

**Deviation:** Proceeding before assignment at the user's direction. This overrides the plan's original assignment wait.

**Deviation (2026-11-29):** The page as built uses branch `docs/metabase-connector-page` (not `docs/1272-metabase-connector-page` as planned); CONTRIBUTING.md's branch-naming convention is `docs/short-description` without an issue number. The x-api-key header detail from `tools.ts` was added and recorded in `plan.md`'s Deviations section. Two unsourced sentences CoPilot added ("no universal SaaS host" and an API key navigation path) were removed before the PR was opened.

**Toolkit**

- Tool: plan-check, used to grade `plan.md` and `plan-comment.md` for issue #1272
- What it produced: accept on the first run — all five checks passed (diagnosis-grounded, scope-bounded, executable, test-decisive, thread-convention)
- Difficulties: the grader flagged three non-blocking issues in plan-comment.md: "Thanks for the assignment" was false (issue still unassigned), "no write tools" was missing from the section list, and README.md was absent from the source file list
- What changed: revised plan-comment.md to remove the false assignment claim, add the no-write-tools note, and add README.md to the source list

---

## Testing Strategy

**Before fix** (pre-fix commit `16446203e`, fresh temporary clone): `Test-Path .\packages\docs\src\content\docs\connectors\metabase.mdx` returns `False`; directory listing shows 33 connector pages with no `metabase.mdx`.

**After fix** (branch `docs/metabase-connector-page`, commit `97cf492b1`): `Test-Path` returns `True`; `metabase.mdx` appears in the listing; 34 connector pages.

**`bun run docs:build`:** 75 pages built (74 pre-fix + 1 for Metabase), 0 errors, 0 warnings, all internal links valid, `/connectors/metabase/index.html` present. Exit code 0.

**`bun run preflight:fast`:** `build:console` and `typecheck` pass. `typecheck:tests` fails with `bunx not found in $PATH` — identical failure on `main` before this branch; pre-existing environment issue unrelated to this docs-only change. Excluded in `ship-manifest.md` with a dated reason.

No unit tests exist for `.mdx` files; `bun run docs:build` is the stated gate per CONTRIBUTING.md and `CLAUDE.local.md`. Full evidence in `test_evidence.md`.

**Toolkit**

- Tool: manual reproduction steps (PowerShell) + `bun run docs:build` + `bun run preflight:fast`; evidence saved in `test_evidence.md`
- What it produced: before/after directory listings confirming the missing page and its addition; docs build output showing 75 pages, 0 errors, all links valid, `/connectors/metabase/index.html` built
- Difficulties: `bun` is not on the system PATH — called via full path `$env:USERPROFILE\.bun\bin\bun.exe`; `typecheck:tests` fails on `main` with `bunx not found in $PATH`, unrelated to this change
- What changed: excluded `typecheck:tests` from `ship-manifest.md` with a dated reason; no changes to the fix itself

---

## Implementation Notes

**2026-11-29**

Created the `docs/metabase-connector-page` branch in the Nimbus fork (`docs/short-description` pattern per CONTRIBUTING.md). Added `packages/docs/src/content/docs/connectors/metabase.mdx` using the repository's existing connector-page structure and the issue's source of truth. Documented `metabase:dashboard`, the `nimbus vault set` commands for `metabase.url` and `metabase.api_key`, the three read-only tools, and the absence of write tools. No implementation code or navigation files were changed.

**Toolkit**

- Tool: source inspection, branch workflow (`git switch -c docs/metabase-connector-page`), and the Astro/Starlight docs build
- What it produced: one branch with one new `.mdx` file; docs build confirmed 75 pages with `/connectors/metabase/index.html` and all links valid
- Difficulties: `bun` not on system PATH required calling it by full path; `typecheck:tests` fails on `main` due to `bunx` not in PATH — pre-existing, excluded from the manifest
- What changed: added a `## Deviations` section to `plan.md` for the x-api-key header detail found in `tools.ts`; excluded `typecheck:tests` from `ship-manifest.md` with a dated reason

---

## Pull Request

**PR Link:** https://github.com/nimbus-agent/Nimbus/pull/2232

**PR Description:** Adds `packages/docs/src/content/docs/connectors/metabase.mdx` — the missing connector page for Metabase. The connector exists in `nimbus-mcp-servers` with three read-only tools and two Vault keys but had no corresponding docs page. Documents `nimbus vault set` authentication (not `nimbus connector auth metabase`, which the issue notes does not work for this connector), the three read tools (`metabase_list`, `metabase_get`, `metabase_search`), no write tools, and the `x-api-key` header detail sourced from `tools.ts`. All claims traced to named source files. Closes #1272.

**Maintainer Feedback:**

- 2026-11-30: None yet — PR opened, CLA signed, CI awaiting maintainer approval for first run.
- 2026-12-07: The maintainer asafgolombek reviewed: asked to add `card` item type alongside `dashboard`, and add the sync endpoints/10-min interval; he pushed commit `fcdcf8d05` to the branch with those changes.
- 2026-12-11: the maintainer asafgolombek asked to add a note that saved SQL from native questions is indexed, up to 16,384 characters, tracing it to `BODY_MAX_PROSE` in `metabase-card-mapping.ts`.
- 2026-12-14: I applied the SQL note in commit `12cf6e5` and asked to re-enable auto-merge.
- 2026-12-17: the maintainer asafgolombek approved, reran Dependency audit, re-enabled auto-merge; PR merged.

**Status:** Merged (2026-12-17)

**Toolkit**

- Tool: ship-gate (`python check_gate.py --branch --title "..." --body-file pr_draft.md`), run by hand from inside the Nimbus clone on `docs/metabase-connector-page`
- What it produced: PASS on the third run — `docs:build` (40s) and `typecheck` (84s) both green; pr-precheck accepted on all four checks (plan-fidelity, test-decisive, diff-reviewable, standards-met)
- Difficulties: First run stopped because `bun` is not on the system PATH — the gate runs commands in a fresh cmd.exe shell where `bun` is not found. Second run stopped on pr-precheck plan-fidelity: two unsourced claims CoPilot added to `metabase.mdx` (a "no universal SaaS host" note and an API key navigation path) were not in the named source files and not recorded in `plan.md` Deviations. The gate hook can't fire correctly from a Claude Code session that started outside the Nimbus clone, so `gh pr create` was run directly from a terminal inside the clone.
- What changed: rewrote both must-pass manifest commands to use the full bun binary path (`%USERPROFILE%\.bun\bin\bun.exe`); replaced `Fast preflight` with `Typecheck` as the second must-pass check and moved `Fast preflight` to the excluded table; removed the two unsourced sentences from `metabase.mdx` and committed the cleanup.

---

## Learnings and Reflections

**Technical Skills Gained**

Reading connector source facts across two repos (`nimbus-mcp-servers` and the main gateway) to write a fully sourced documentation page. Using the Astro/Starlight docs build (`bun run docs:build`) to verify that a new `.mdx` page builds, all internal links validate, and the page appears in the site's pagefind index. Setting up a ship-gate manifest for a Windows environment where the tool (`bun`) is not on the system PATH, requiring full binary paths in manifest commands. Using `gh repo set-default` to open a fork PR against the upstream repository. Understanding the Nimbus CLA-by-comment flow and Conventional Commits PR title format enforced by CI.

**Challenges Overcome**

The hardest problem was the ship-gate hook firing from the Claude Code session's starting directory instead of the Nimbus clone. Because this session started in a different folder, every `gh pr create` via the hook failed immediately with "not inside a git clone" before reaching GitHub. The fix was to run `gh pr create` directly from a terminal inside the clone after running the gate manually with `--branch`. A second problem: CoPilot added two sentences to `metabase.mdx` ("Metabase has no universal SaaS host" and an API key navigation path) that weren't in the named source files. The ship-gate's pr-precheck caught them on the second run as a plan-fidelity failure; removing them and committing the cleanup let the third run pass. A third problem: PowerShell 5.1's default cp1252 encoding corrupted the em dashes in `pr_draft.md` when it was read and rewritten without an explicit encoding flag; fixed by using `[System.IO.File]::WriteAllText` with an explicit UTF-8 encoding.

**What I'd Do Differently Next Time**

Start Claude Code from inside the target repo's clone so the ship-gate hook's cwd matches the branch from the first run, avoiding the workaround of running `gh pr create` directly from a terminal. Review AI-generated additions to source files against the named source files before running the ship-gate, rather than relying on the pr-precheck to catch unsourced claims. Add `bun` to the system PATH permanently to avoid the full-binary-path workaround in ship-manifest.md commands.

---

## Resources Used

- [nimbus-agent/Nimbus CONTRIBUTING.md](https://github.com/nimbus-agent/Nimbus/blob/main/docs/CONTRIBUTING.md) — branch naming convention, CLA process, PR title format, and the `bun run docs:build` gate for connector pages
- [nimbus-agent/Nimbus issue #1272](https://github.com/nimbus-agent/Nimbus/issues/1272) — maintainer direction to use `nimbus vault set` rather than `nimbus connector auth metabase`, and the named source files to derive claims from
- `nimbus-mcp-servers/connectors/metabase/src/tools.ts` — tool names, descriptions, and the `x-api-key` header detail not mentioned in any other source
- `packages/gateway/src/connectors/connector-secrets-manifest.ts` — the two Vault key names (`metabase.url`, `metabase.api_key`)
