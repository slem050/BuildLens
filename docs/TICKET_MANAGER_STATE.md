# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run (then `docs/TICKET_MANAGER_LOG.md` for full
> history, and `REPO_OVERVIEW.md` + `AGENTS.md` on `origin/cursor/setup-dev-environment-894a`).
> This file is a concise snapshot, **overwritten every run** and pushed to `main`.

**Last run:** 105 — 2026-12-03 (daily cron; 1-day gap after run 104 on 2026-12-02) · **Filed:** 0 ·
**Backlog:** 11 / 15 open (healthy, 4 free)
**Net change vs run 104:** none material. Product code, issues, PRs, context docs all identical;
dependency audit **held at 8** prod vulns `{crit:1, high:5, mod:2}` (same 8 packages / severity
breakdown as runs 93–104). Re-verified live this run — core anchors re-grounded by **full file reads**
(not just grep): `select.ts`, `coverage/parser.ts`, `learn.ts`, `diff-analyzer.ts`, `function-parser.ts`,
`repository.ts`, `queries.ts`, `schema.sql`, `interface.ts`, `package.json`.

## Hard constraints
- **≤ 15 OPEN issues total**; do **not** create more if we already have open ones (11 open → 4 free).
- **≤ 2 new work issues/run**; skip the run if the backlog is healthy (don't invent busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs
  progress log, committed and **pushed to `main` every run** (explicit maintainer instruction).

## ⛔ Blocker (unchanged since run 10; re-verified live run 105)
There is **no sanctioned GitHub issue-write capability** in this environment:
- `gh` is **READ-ONLY** — `gh api user` → `403 Resource not accessible by integration`; repo perms
  `{admin, maintain, pull, push, triage} = all false` (repo is public).
- **No MCP issue-write tool** — only `open_git_pr` (PR-scoped) + `automation_memory` (memory-scoped)
  are writable; `cursor-github`/`cursor-origin`/`cursor-cloud` are read-only; subscription tools are
  read-only `subscribe_*`. No `create_issue` / `add_issue_comment` / label tool on any server.

→ Cannot **create** issues, **comment** (so step-6 `@cursor` handoff is impossible), or **apply labels**.
Across 105 runs, 0 issues have been filed. Only a **maintainer** (or a comment-scoped token) can act.

## Current OPEN backlog (11; all show 0 labels / 0 comments — can't be applied)
| # | Priority / type | Title |
|---|-----------------|-------|
| 4 | P0 / bug | Fix path & function-identity mismatch so `select` matches stored functions (not full fallback) |
| 14 | P1 / bug (correctness) | Fix `learn` cross-product over-linking (each test → only functions it executed) |
| 5 | P1 / test | Add E2E test proving `select` runs a SUBSET of tests (not a full fallback) |
| 7 | P1 / bug (security) | Patch critical/high dep vulns (`simple-git` RCE, `@actions/github`/undici) + npm audit CI gate |
| 8 | P1 / chore | Harden CI/release: commit & verify `dist/`, Node×PG matrix, coverage gate, runtime pin |
| 9 | P1 / chore (+good-first) | Real ESLint+Prettier+EditorConfig lint gate; route output via `Logger`; stop swallowing errors |
| 10 | P1 / chore (db) | DB schema hygiene: `TEXT` path/name cols, SSL for managed PG, versioned migrations |
| 11 | P2 / feature | Add a SQLite `DatabaseAdapter` for no-Postgres local mode (roadmap) |
| 12 | P2 / docs (+good-first) | Add `REPO_OVERVIEW.md` + `AGENTS.md` to `main`; fix stale README "Project Structure" |
| 13 | P2 / bug | Fix Action outputs: real `tests-selected`/`tests-run` + propagate `base-ref`/sha |
| 6 | tracking | [Tracking] BuildLens backlog — top priorities & daily digest (digest lives in the LOG) |

Closed: #1, #2, #3 (superseded by #4, #5, #6).

## Handoff order (a maintainer must comment `@cursor please implement this issue.` manually)
`#4 → #14 → #5` (core promise) · `#7 → #8` · `#9 / #10` · `#11` (after #10) `/ #12` · `#13` (after #4/#8).

## Queued ready-to-file specs (can't file — no write path; full specs in the LOG)
1. **[P1]** `select` ignores the working tree (committed diff only) — `git/diff-analyzer.ts:101`
   `getCurrentRef()` resolves only `GITHUB_SHA` / `--abbrev-ref HEAD` / `HEAD`, and `getChangedFiles`
   diffs `[baseRef, currentRef]` (`:39`) — committed changes only; breaks README local-dev flow.
2. **[P1]** no `prune`/`stats`/cleanup CLI command — `cli.ts` registers only `learn`/`select`/`init`;
   `functions` rows accumulate by `commit_hash` with no cleanup.
3. **[P2]** leaked test-DB pool in global Jest setup — `src/__tests__/setup.ts:5` opens a `TestDatabase`
   (eager pool) in `beforeAll` vs a different instance torn down `:15` (the AGENTS.md "worker failed to
   exit" teardown quirk). Wired via `jest.config.js:13` `setupFilesAfterEnv`.

## Product & audit state (re-verified run 105)
- Product code **frozen at `2e0d7bc`** — empty diff for `src`/`package.json`/`package-lock.json`/
  `action.yml`/`jest.config.js`/`tsconfig.json`/`.github`/`scripts`/`docker-compose*.yml`/`schema.sql`. No PRs ever.
- `npm audit --omit=dev` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (held from run 93's 13→8 `ts-morph`-chain
  drop). Flagged: `simple-git` CRIT (direct, RCE) · `undici`, `@fastify/busboy`, `brace-expansion`,
  `minimatch`, `picomatch` HIGH · `@actions/github` (direct), `@actions/http-client` MOD. **All 8 covered
  by #7** → not a new ticket. The `ts-morph` bump remains a *cosmetic* dep-currency item (no longer security).
- `engines` still **undefined** + no `.nvmrc` (= #8); CI tests only Node 20 / `postgres:15`; `ci.yml`
  and `test.yml` duplicated; `lint` script is the stub `echo 'No linter configured yet'` (= #8/#9).
- **Runtime drift datapoint for #8:** this cron VM runs **Node v22.23.5 / npm 10.9.9**, while CI pins Node 20
  and `package.json` has no `engines` floor/ceiling — three different runtime truths, none enforced.

## Known doc staleness (note each run; re-verified run 105)
- `REPO_OVERVIEW.md` (`edae72b`) + `AGENTS.md` (`b4c8b5e`) exist only on
  `origin/cursor/setup-dev-environment-894a` (tip `2f4cd23`), **not on `main`** (= unmerged #12).
  The always-load-context step therefore has no file to read on `main` — a real discrepancy, already ticketed.
- `REPO_OVERVIEW.md` §7 lists `coverage/parser.ts#parseTestNames` as dead, but it **is used**
  (`commands/learn.ts:69` → `coverage/parser.ts:124`). Only `extractFunctionMappings`
  (`coverage/parser.ts:57`, 0 callers) is truly dead.

## Environment caveats (cron VM)
- `node_modules` is absent each run; did not provision a DB for a live `learn → select` E2E this run
  (consistent with prior runs; this VM has no PostgreSQL/Docker). The npm registry **is** reachable, so
  `npm audit --package-lock-only` is cheap and was run live.
