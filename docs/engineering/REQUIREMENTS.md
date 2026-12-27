# Requirements completion register — Souravsuvro

| Field | Value |
|---|---|
| Repository | [Souravsuvro/Souravsuvro](https://github.com/Souravsuvro/Souravsuvro) |
| Default branch | `main` |
| Visibility | public |
| Primary language | - |
| Last push seen | 2026-10-06 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

GitHub profile README plus the portfolio index of engineering registers.

- **Live:** https://github.com/Souravsuvro
- **Host:** GitHub profile. Special repo name equals the username.
- **Stack evidence:** Markdown.
- **GitHub description:** Config files for my GitHub profile.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `feature/joke-generator`
- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- None.

## Register

### REQ-PROF-001 — Profile README is not a product

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** The profile README shall stay the GitHub profile document. Agents shall not replace it with an app.
- **Rationale:** GitHub uses this repo's README as the profile.
- **Acceptance:**
  - [x] README.md exists and the repo description says it is profile config
- **Evidence:** Repository description.
- **Stop rule:** Do not add package.json or a framework here.

### REQ-PROF-002 — Portfolio index

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** `docs/engineering/PORTFOLIO-INDEX.md` shall list every repository, its class, and where its requirements register lives.
- **Rationale:** Agents need one map so they open the right repo.
- **Acceptance:**
  - [x] This commit adds the index
- **Evidence:** This commit.
- **Stop rule:** Do not delete the index when editing the profile joke or bio.

### REQ-PROF-003 — Joke-generator branch

- **Status:** `OPEN`
- **Priority:** P2
- **Statement:** `feature/joke-generator` shall not become the profile README.
- **Rationale:** The branch exists and must not overwrite the profile.
- **Acceptance:**
  - [x] Branch exists
- **Evidence:** Branch list.
- **Stop rule:** Do not merge it into `main` as part of documentation work.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
