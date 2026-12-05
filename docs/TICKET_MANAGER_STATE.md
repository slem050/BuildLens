# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run (then `docs/TICKET_MANAGER_LOG.md` for full
> history, and `REPO_OVERVIEW.md` + `AGENTS.md` once #12 lands them on `main` — today they live
> only on `origin/cursor/setup-dev-environment-894a`). This file is a concise snapshot,
> **overwritten every run** and pushed to `main`.

**Last run:** 107 — 2026-12-05 (daily cron; 1-day gap after run 106) · **Filed:** 2 (#15, #16) ·
**Backlog:** 13 / 15 open (2 slots free)

**Headline (run 107):** The ~96-run "gh is READ-ONLY / can't file" belief was **WRONG**. Live probes this
run prove the GitHub-App token is **create-only** — it **can create issues** (`POST /issues` → 422, not
403) but **cannot comment / apply labels / edit** (those also need `pull_requests:write`, which the token
lacks). Filed the two top queued specs that had been stranded by the mis-inference (#15, #16).

## Hard constraints
- **≤ 15 OPEN issues total** (user cap). Interpreted as an **upper bound**, not "never create while any are
  open" (matches the base template's "≤2 new/run, skip if healthy"). 13 open → **2 free**.
- **≤ 2 new work issues/run**; skip if the backlog is healthy (no busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs progress
  log, committed and **pushed to `main` every run** (explicit maintainer instruction).

## ✅ Capability profile (re-verified live run 107 — REPLACES the old "⛔ cannot create" blocker)
Non-destructive REST status probes this run (empty-body POST/PATCH; nothing was created):

| Action | Endpoint | Result |
|---|---|---|
| **Create issue** | `POST /issues` | **422 → WORKS** (`X-Accepted-Github-Permissions: issues=write`) |
| Comment | `POST /issues/{n}/comments` | 403 (needs `issues+pull_requests=write`) |
| Apply label | `POST /issues/{n}/labels` | 403 (same) |
| Edit issue | `PATCH /issues/{n}` | 403 (same) |
| Create label | `POST /labels` | 403 (same) |

- `gh api user` → 403 is **normal** for a `ghs_…` App token (no user context) and does **not** mean
  read-only — the old runs mis-read it. Git push to `main` works via the agent's git credential (every run).
- ⇒ For new issues: **file with full body + `@cursor` handoff embedded in the body + "intended labels"
  noted** (can't comment or apply labels). The tracking digest lives in this file (can't edit issue #6).

## Current OPEN backlog (13; all show 0 labels / 0 comments — bot can't apply)
| # | Priority / type | Title |
|---|-----------------|-------|
| 4 | P0 / bug | Fix path & function-identity mismatch so `select` matches stored functions (not full fallback) |
| 14 | P1 / bug | Fix `learn` cross-product over-linking (each test → only functions it executed) |
| 5 | P1 / test | Add E2E test proving `select` runs a SUBSET of tests (not a full fallback) |
| 15 | P1 / bug | **(NEW run 107)** Make `select` detect working-tree (uncommitted/staged) changes, not just committed diffs |
| 16 | P1 / feature | **(NEW run 107)** Add `prune` + `stats` CLI commands to clean stale functions / inspect the mapping DB |
| 7 | P1 / bug (sec) | Patch crit/high dep vulns (`simple-git` RCE, `@actions/github`/undici) + npm audit CI gate |
| 8 | P1 / chore | Harden CI/release: commit & verify `dist/`, Node×PG matrix, coverage gate, runtime pin |
| 9 | P1 / chore (+gfi) | Real ESLint+Prettier+EditorConfig lint gate; route output via `Logger`; stop swallowing errors |
| 10 | P1 / chore (db) | DB schema hygiene: `TEXT` path/name cols, SSL for managed PG, versioned migrations |
| 11 | P2 / feature | Add a SQLite `DatabaseAdapter` for no-Postgres local mode (roadmap) |
| 12 | P2 / docs (+gfi) | Add `REPO_OVERVIEW.md` + `AGENTS.md` to `main`; fix stale README "Project Structure" |
| 13 | P2 / bug | Fix Action outputs: real `tests-selected`/`tests-run` + propagate `base-ref`/sha |
| 6 | tracking | [Tracking] BuildLens backlog — top priorities & daily digest (live digest lives in this file) |

Closed: #1, #2, #3 (superseded by #4, #5, #6).

## Handoff order (a maintainer must paste `@cursor please implement this issue.` as a comment — bot can't)
`#4 → #14 → #5 / #15` (core promise) · `#7 → #8` · `#9 / #10` · `#16` (pairs with #10) · `#11` (after #10) `/ #12` · `#13` (after #4/#8).
Each new issue (#15, #16) already carries the `@cursor` handoff + maintainer note embedded in its body.

## Queued ready-to-file specs (1 left; full spec in the LOG)
1. **[P2]** leaked test-DB pool in global Jest setup — `src/__tests__/setup.ts:5` opens a `TestDatabase`
   (eager pool) in `beforeAll` vs a different instance torn down `:15` (the "worker failed to exit" quirk),
   wired via `jest.config.js:13` `setupFilesAfterEnv`. Hygiene, lower leverage → file a future run if room.

## Product & audit state (re-verified run 107)
- Product code **frozen at `2e0d7bc`** ("adding new publish to marketplace") — empty diff for
  `src`/`package.json`/`package-lock.json`/`action.yml`/`jest.config.js`/`tsconfig.json`/`.github`/`scripts`/`docker-compose*.yml`. No PRs ever.
- `npm audit --omit=dev --package-lock-only` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (same as runs 93–106):
  `simple-git` CRIT (direct, RCE) · `undici`, `@fastify/busboy`, `brace-expansion`, `minimatch`, `picomatch`
  HIGH · `@actions/github` (direct), `@actions/http-client` MOD. **All covered by #7** → not a new ticket.
- `engines` undefined + no `.nvmrc`; CI tests only Node 20 / `postgres:15`; cron VM runs Node v22.23.5 =
  three unenforced runtime truths (= #8). `lint` is still the stub `echo 'No linter configured yet'` (#8/#9).

## Known doc staleness (re-verified run 107)
- `REPO_OVERVIEW.md` (`edae72b`) + `AGENTS.md` (`b4c8b5e`) exist only on
  `origin/cursor/setup-dev-environment-894a`, **not on `main`** (= unmerged #12) — the always-load-context
  step has no file to read on `main`.
- `REPO_OVERVIEW.md` §7 calls `coverage/parser.ts#parseTestNames` dead, but it **is used**
  (`commands/learn.ts:69`). Only `extractFunctionMappings` (`coverage/parser.ts:57`, 0 callers) is truly dead.

## Core-promise grounding (code frozen `2e0d7bc`)
- `select.ts` — `execute(): Promise<void>:29`; exact per-fn `getFunction:126`; file-level broadening
  `getFunctionsByFilePaths:141`; fallback-to-all `runAllTests()` `:45/:165/:202` (def `:208`) + `catch:198-203`.
  Root cause `coverage/parser.ts normalizePath:160` never relativizes absolute Istanbul paths (stored `:89`)
  vs git-relative query paths → identity mismatch → full fallback (= #4). `#14` cross-product
  `learn.ts:112/115/131/145` + `createLink:151`. Working-tree gap (= #15) `diff-analyzer.ts getCurrentRef:101`
  + `diffSummary([baseRef,currentRef]):39`. Prune/stats gap (= #16) `cli.ts` learn:36/select:67/init:100.

## Environment caveats (cron VM)
- `node_modules` absent each run; no PostgreSQL/Docker here, so a live DB-backed `learn → select` E2E repro
  of #4/#14/#15/#16 is **not runnable** on this VM. The npm registry **is** reachable → `npm audit
  --package-lock-only` is cheap and was run live.
