# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run (then `docs/TICKET_MANAGER_LOG.md` for full
> history, and `REPO_OVERVIEW.md` + `AGENTS.md` once #12 lands them on `main` — today they live
> only on `origin/cursor/setup-dev-environment-894a`). This file is a concise snapshot,
> **overwritten every run** and pushed to `main`.

**Last run:** 108 — 2026-12-06 (daily cron; 1-day gap after run 107) · **Filed:** 1 (#17) ·
**Backlog:** 14 / 15 open (1 slot free)

**Headline (run 108):** Filed **#17** (leaked test-DB pool in global Jest setup) — the **last** queued
grounded spec. Capability profile re-verified live and unchanged (create **422→works**;
comment/label/edit/create-label **403**). Queue is now **empty**; the backlog comprehensively covers every
audit dimension. Absent product-code changes or a genuinely new grounded gap, **future runs should file 0**
and say so (no busywork).

## Hard constraints
- **≤ 15 OPEN issues total** (user cap). Interpreted as an **upper bound**, not "never create while any are
  open" (matches the base template's "≤2 new/run, skip if healthy"). 14 open → **1 free**.
- **≤ 2 new work issues/run**; skip if the backlog is healthy (no busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs progress
  log, committed and **pushed to `main` every run** (explicit maintainer instruction).

## ✅ Capability profile (re-verified live run 108 — create-only)
Non-destructive REST status probes this run (empty-body POST/PATCH; nothing was created/edited):

| Action | Endpoint | Result |
|---|---|---|
| **Create issue** | `POST /issues` | **422 → WORKS** (passes auth, only missing title) |
| Comment | `POST /issues/{n}/comments` | 403 (needs `issues+pull_requests=write`) |
| Apply label | `POST /issues/{n}/labels` | 403 (same) |
| Edit issue | `PATCH /issues/{n}` | 403 (same) |
| Create label | `POST /labels` | 403 (same) |

- `gh api user` → 403 is **normal** for a `ghs_…` App token (no user context) and does **not** mean
  read-only. Git push to `main` works via the agent's git credential (every run). #17 created live this run,
  confirming create works (author `cursor[bot]`).
- ⇒ For new issues: **file with full body + `@cursor` handoff embedded in the body + "intended labels"
  noted** (can't comment or apply labels). The tracking digest lives in this file (can't edit issue #6).

## Current OPEN backlog (14; all show 0 labels / 0 comments — bot can't apply)
| # | Priority / type | Title |
|---|-----------------|-------|
| 4 | P0 / bug | Fix path & function-identity mismatch so `select` matches stored functions (not full fallback) |
| 14 | P1 / bug | Fix `learn` cross-product over-linking (each test → only functions it executed) |
| 5 | P1 / test | Add E2E test proving `select` runs a SUBSET of tests (not a full fallback) |
| 15 | P1 / bug | Make `select` detect working-tree (uncommitted/staged) changes, not just committed diffs |
| 16 | P1 / feature | Add `prune` + `stats` CLI commands to clean stale functions / inspect the mapping DB |
| 7 | P1 / bug (sec) | Patch crit/high dep vulns (`simple-git` RCE, `@actions/github`/undici) + npm audit CI gate |
| 8 | P1 / chore | Harden CI/release: commit & verify `dist/`, Node×PG matrix, coverage gate, runtime pin, **de-dup `ci.yml`≈`test.yml`** |
| 9 | P1 / chore (+gfi) | Real ESLint+Prettier+EditorConfig lint gate; route output via `Logger`; stop swallowing errors |
| 10 | P1 / chore (db) | DB schema hygiene: `TEXT` path/name cols, SSL for managed PG, versioned migrations |
| 17 | P2 / test | **(NEW run 108)** Fix leaked test-DB pool in global Jest setup (`setup.ts` opens in `beforeAll`, closes a *different* instance in `afterAll`) |
| 11 | P2 / feature | Add a SQLite `DatabaseAdapter` for no-Postgres local mode (roadmap) |
| 12 | P2 / docs (+gfi) | Add `REPO_OVERVIEW.md` + `AGENTS.md` to `main`; fix stale README "Project Structure" |
| 13 | P2 / bug | Fix Action outputs: real `tests-selected`/`tests-run` + propagate `base-ref`/sha |
| 6 | tracking | [Tracking] BuildLens backlog — top priorities & daily digest (live digest lives in this file) |

Closed: #1, #2, #3 (superseded by #4, #5, #6).

## Handoff order (a maintainer must paste `@cursor please implement this issue.` as a comment + apply labels — bot can't)
`#4 → #14 → #5 / #15` (core promise) · `#7 → #8` · `#9 / #10` · `#16` (pairs with #10) · `#17` (test hygiene) · `#11` (after #10) `/ #12` · `#13` (after #4/#8).
Each new issue (#15, #16, #17) already carries the `@cursor` handoff + maintainer note embedded in its body.

## Queued ready-to-file specs
**NONE** — the pool-leak spec was filed this run as **#17**. No other grounded, net-new, ticketable candidate
exists while product code stays frozen. Lower-leverage observations that are **evidence for existing tickets,
not new tickets** (bot can't comment them onto the issues):
- **#8** — `ci.yml` ("CI"/`lint-and-test`) and `test.yml` ("Tests"/`test`) are **near-identical** (same
  push+PR triggers on main/master, same `postgres:15` + Node 20, build+test) → redundant/duplicated CI; and
  `ci.yml:60` lint is `npm run lint || echo …` over the stub `lint = echo 'No linter configured yet'` = a
  double no-op "fake" gate.
- **#9** — `coverage/parser.ts extractFunctionMappings:57` has **0 callers** (truly dead; note §7 of
  REPO_OVERVIEW wrongly also lists `parseTestNames` as dead — it IS used at `learn.ts:69`).

## Product & audit state (re-verified live run 108)
- Product code **frozen at `2e0d7bc`** ("adding new publish to marketplace") — empty `git diff --stat` for
  `src`/`package.json`/`package-lock.json`/`action.yml`/`jest.config.js`/`tsconfig.json`/`.github`/`scripts`/`docker-compose*.yml`. No PRs ever.
- `npm audit --omit=dev --package-lock-only` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (same as runs 93–107):
  `simple-git` CRIT (direct, RCE) · `undici`, `@fastify/busboy`, `brace-expansion`, `minimatch`, `picomatch`
  HIGH · `@actions/github` (direct) MOD, `@actions/http-client` MOD. **All covered by #7** → not a new ticket.
- `engines` undefined + no `.nvmrc`; CI tests only Node 20 / `postgres:15`; cron VM runs Node v22.23.5 / npm
  10.9.9 = three unenforced runtime truths (= #8). `lint` is still the stub `echo 'No linter configured yet'` (#8/#9).

## Known doc staleness (re-verified run 108)
- `REPO_OVERVIEW.md` + `AGENTS.md` exist only on `origin/cursor/setup-dev-environment-894a`, **not on `main`**
  (`git cat-file -e origin/main:REPO_OVERVIEW.md` → absent) = unmerged #12 — the always-load-context step has
  no file to read on `main`.
- `REPO_OVERVIEW.md` §7 calls `coverage/parser.ts#parseTestNames` dead, but it **is used**
  (`commands/learn.ts:69`). Only `extractFunctionMappings` (`coverage/parser.ts:57`, 0 callers) is truly dead.

## Core-promise grounding (code frozen `2e0d7bc`)
- `select.ts` — `execute(): Promise<void>:29`; exact per-fn `getFunction:126`; file-level broadening
  `getFunctionsByFilePaths:141`; fallback-to-all `runAllTests()` `:45/:165/:202` (def `:208`) + `catch:197-204`.
  Root cause `coverage/parser.ts normalizePath:160` never relativizes absolute Istanbul paths (stored `:89`)
  vs git-relative query paths → identity mismatch → full fallback (= #4). `#14` cross-product
  `learn.ts:112/115/131/145` + `createLink:151` (links every test in a file to every fn covered by the whole
  suite). Working-tree gap (= #15) `diff-analyzer.ts getCurrentRef:101` + `diffSummary([baseRef,currentRef]):39`.
  Prune/stats gap (= #16) `cli.ts` learn:36/select:67/init:100. Pool leak (= **#17**) `setup.ts` `beforeAll:3-11`
  opens instance A (eager `pg.Pool` `postgres-database.ts:12`) vs `afterAll:13-20` closing a new instance B;
  wired `jest.config.js:13`.

## Environment caveats (cron VM)
- `node_modules` absent each run; no PostgreSQL/Docker here, so a live DB-backed `learn → select` E2E repro
  of #4/#14/#15/#16/#17 is **not runnable** on this VM. The npm registry **is** reachable → `npm audit
  --package-lock-only` is cheap and was run live.
