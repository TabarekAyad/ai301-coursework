# Adding a connector's docs page to Nimbus agent using Claude Code skills


## Overview

[Nimbus](https://github.com/nimbus-agent/Nimbus) is a private, local-first agent for on-call and platform engineers. It answers from your own index and keeps a verifiable record of what it dispatched off your machine.

The problem (issue) was that Nimbus, the project has a connector to Metabase, which is an open-source business intelligence tool, but didn't have a docs page that the user can use for authentication setup, Vault keys, and its three read-only tools ([issue #1272](https://github.com/nimbus-agent/Nimbus/issues/1272)).
So I wrote the necessary page `metabase.mdx`, and every claim traced to source files across two repositories.
The tools I used were the ship-gate, which is a check I installed from CodePath's starter repository #7. Its purpose is to be run before any pull request goes out. It basically runs the build and test commands, has the pr-precheck rubric I wrote in unit #4 grade the branch, and also blocks the PR unless everything passes.
I also wrote `ship-manifest.md` to assist ship-gate. It tells it which of the project's own tests must pass before a PR can go out. For me, it was `docs:build` and `typecheck`. It also lists the excluded checks and the reason behind it. One example was `typecheck:tests`, which was already failing on `main`.
I decided to open the PR despite the instructions to proceed only after getting assigned by the maintainer, I made this decisiopn to submit the work of my course deadline. CLA was signed, and by the time I first was writing this, I was still waiting for the maintainer to assign me and review the PR. Later on, the PR went through the maintainer review in December and was merged on Dec 17, 2026.


Link to the PR: [nimbus-agent/Nimbus#2232](https://github.com/nimbus-agent/Nimbus/pull/2232)


## What happened

### Choosing the issue

I first ran the scout-scan to test it on GitHub directly.
The first scout-scan got 5 rejects, one for high velocity, and quick issue-claim turnover. Another was an 8-years design debate, and so on.
I had to change the search strategy a bit. I excluded the high velocity issues, and dropped whichever with < 100 characters in issue body.
The second scout ranked the HHS/simpler-grants-gov as my #1 option due to matching the conditions of good-first-issue label, zero assignees, zero linked PRs, zero comments, single-command task with explicit acceptance criteria.

Then by the time I'm reviewing the issue tracker webpage CodePath supplied and while I'm supposed to be choosing 2-3 issues to grade and choose from, I realized that majority of the issues are either closed, PRs attached, contributors assigned, or claim comments were made, and all of this wouldn't help me in proceeding. I checked with applying restrictive constraints and relaxed ones as well. The scout's #1 pick was [issue #5289](https://github.com/HHS/simpler-grants-gov/issues/5289), which is a good-first issue from U.S. Department of Health & Human Services. I was running out of time and trying to work an issue and submit the assignment, but I also noticed that the issue has been open for over 18 months now. I didn't want to surrender, so I used Muse to scan more issues and suggest based on my fit profile. Then I graded and chose the one I worked on, and temporarily left the HHS's issue.

I posted a claim for the HHS/simpler-grants-gov issue, but decided to return to work on it later. I chose the Nimbus agent Metabase connector missing docs page issue mainly because it's bounded docs-only scope.

### Claiming and reproducing

I started off with finding out about the mistake the AI did in applying the reproduction steps using the `main` branch. That is why AI-native engineering using AI-assisted coding isn't enough. Validation is of extreme importance. Similar aspect to the purpose Nimbus agent serves, HITL (Human In The Loop).
One important note is that repro-check detected that the repro steps were working on the `main` branch. And by consulting with AI, I applied its suggestion to pin to pre-fix commit `16446203e` instead of `main`.

After writing the claim-draft, the skill repro-check rejected the rewrite for promising an outcome ("I'll follow up once it builds cleanly"). Removing that clause made the check pass.

`Test-Path` checked whether `metabase.mdx` existed before I started fixing anything. It showed the result before my fix to be False with 33 pages, and True with 34 pages. This proved that the page was missing and my fix added it.

```powershell
# Before (pre-fix commit 16446203e)
Test-Path .\packages\docs\src\content\docs\connectors\metabase.mdx
False    # 33 connector pages, no metabase.mdx

# After (branch docs/metabase-connector-page, commit 97cf492b1)
Test-Path .\packages\docs\src\content\docs\connectors\metabase.mdx
True     # 34 connector pages

bun run docs:build   # 75 pages built, 0 errors, 0 warnings, all internal links valid

# 33 -> 34 = connector pages only (from Test-Path and the folder listing)
# 75 = every page on the whole docs site (from the build)
# Pre-fix total of 74 is inferred: the build was not run on 16446203e,
# but the change adds exactly one page
```

### Building the page

The fix was to build the page, and for building the page and making this contribution, I had to read the [CONTRIBUTING.md](https://github.com/nimbus-agent/Nimbus/blob/main/docs/CONTRIBUTING.md) on the repo, and read the Nimbus [issue #1272](https://github.com/nimbus-agent/Nimbus/issues/1272) body as well.
I read through `README.md` as well, in addition to the [nimbus-mcp-servers](https://github.com/nimbus-agent/nimbus-mcp-servers). And since the maintainer mentioned that auth fails with Metabase connector, I used `nimbus vault set` as recommended.

Source files and what each gave me:

- `tools.ts`: the three read-only tools and the `x-api-key` header
- `nimbus.extension.json`: `hitlRequired: []`, meaning no write tools
- `connector-secrets-manifest.ts`: the Vault keys `metabase.url` and `metabase.api_key`
- `README.md`: the indexed item type, `metabase:dashboard`

The `x-api-key` header detail is not in the issue at all. I found it in `tools.ts` and recorded it as a deviation in my plan.
The gate blocked the two AI-added sentences because they weren't in those source files. Quoting the issue maintainer:

> "Documenting a capability the connector doesn't have is worse than leaving the page out, so when in doubt, describe less."

I later changed the planned branch name from `docs/1272-metabase-connector-page` to `docs/metabase-connector-page` to match `CONTRIBUTING.md`.

### The ship-gate catches what I missed (the change I made)

Run 1 stopped. `bun` wasn't on PATH in the gate's shell, so I rewrote manifest commands to `%USERPROFILE%\.bun\bin\bun.exe`.
Run 2 was BLOCKED. As mentioned above, the AI-assisted draft had added two sentences not in any source file.

```text
## 2026-11-29 20:27 [manual] nimbus-agent/Nimbus @ docs/metabase-connector-page (base main)
- verdict: BLOCK (block)
  - plan-fidelity [fail]: Page adds "Metabase has no universal SaaS host" and "Create an API
    key in Metabase under Settings → Admin → Authentication → API keys", but Deviations
    records only "one sentence" (x-api-key) and the description says its listed sources
    cover "all claims on this page".
```

I removed both sentences (commit `97cf492b1`).

```diff
-Stored in the Vault as `metabase.url` and `metabase.api_key`. The MCP server sends the API key as the `x-api-key` request header (not `Authorization`). Metabase has no universal SaaS host, so the server URL must be supplied explicitly.
-
-Create an API key in Metabase under **Settings → Admin → Authentication → API keys**.
+Stored in the Vault as `metabase.url` and `metabase.api_key`. The MCP server sends the API key as the `x-api-key` request header (not `Authorization`).
```

### Result

Run 3 PASSED all four pr-precheck checks, 7 minutes later:

```text
## 2026-11-29 20:34 [manual] nimbus-agent/Nimbus @ docs/metabase-connector-page (base main)
- verdict: PASS
  - plan-fidelity [pass]: Diff touches only metabase.mdx (+39), the plan's named file ...
  - test-decisive [pass]: Test-Path False (33 pages) -> True (34 pages); docs:build 75 pages ...
  - diff-reviewable [pass]: Single new MDX file with no debris ...
  - standards-met [pass]: All template sections filled with real content ...
```

Following that, I opened [PR #2232](https://github.com/nimbus-agent/Nimbus/pull/2232) on 2026-11-30 (UTC), signed the CLA, then the bot confirmed "All contributors have signed the CLA".
At the time I opened the PR, the pr-monitor read the thread, it drafted a wait note (send nothing), and I posted nothing by the time I was writing this. Then during the maintainer review in early December, he asked to add card as an indexed item type, the sync endpoints, and later, a transparent note about SQL saving up to 16,384 indexed characters from (metabase-card-mapping.ts). I applied these in commit 12cf6e5, I got approval from the maintainer, and the PR was merged successfully.

## Limitations and what's next

- The first limitation is that I wasn't assigned before I started working on the fix.
  The PR has been open for several hours, with no maintainer review before my deadline of the course assignment. However, I was assigned later, and I responded to the maintainer and carried on the work.

- The ship-gate hook checks the Claude Code folder it starts in, and not the clone. I had to run `gh pr create` by hand. Next time, I'll start Claude inside the clone, then fix the hook to find the repo.

- The pr-monitor labeled the thread `FEEDBACK-IN` from bot comments + my own CLA signature. I should change the playbook to ignore the bots and my own comments.

- I relied on the gate to catch unsourced AI-added claims. I should be carefully validating each sentence before running the gate.

- The [HHS/simpler-grants-gov #5289](https://github.com/HHS/simpler-grants-gov/issues/5289) claim is left standing. I should soon work on it or post a release note.
