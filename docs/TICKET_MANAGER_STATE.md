# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run (then `docs/TICKET_MANAGER_LOG.md` for full
> history, and `REPO_OVERVIEW.md` + `AGENTS.md` once #12 lands them on `main` — today they live
> only on `origin/cursor/setup-dev-environment-894a`, read via `git show`). This file is a concise
> snapshot, **overwritten every run** and pushed to `main`.

**Last run:** 112 — 2026-12-11 (daily cron) · **Filed:** 0 · **Backlog:** 14 / 15 open (1 slot free)

**Headline (run 112):** **Filed 0 — backlog healthy, product frozen, queue empty, no net-new grounded gap.**
Identical posture to runs 109–111. No product-code change since run 108 (HEAD == `origin/main` == `13ae87d`
[run 111 docs], product still frozen at `2e0d7bc`; no PRs ever). The core promise was **re-traced end-to-end from
fresh full reads** of `select.ts`, `coverage/parser.ts`, `diff-analyzer.ts`, `learn.ts` this run — the absolute-vs-
relative path + function-identity mismatch → full-fallback root cause (#4), the `learn` cross-product over-linking
(#14), and the committed-only working-tree gap (#15) are **confirmed unchanged**. New focus this run: a DB-dimension
spot-check found SQL already parameterized/centralized and the five performance indexes already present
(`schema.sql:36-40`) → "missing indexes" is **not** a gap; only VARCHAR/SSL/migrations remain (already #10). `npm
audit` still **8 vulns** `{crit:1, high:5, mod:2}` (all under #7). Every audit dimension **and every REPO_OVERVIEW
§7 backlog item** is already ticketed → **no busywork ticket filed**, and the 1 free slot is left empty on purpose.
Absent product-code changes or a genuinely new grounded gap, future runs should keep filing 0 and say so.

## Hard constraints
- **≤ 15 OPEN issues total** (user cap, re-stated run 112: "15 tickets maximum, don't create more if we've
  already got open"). Interpreted as an **upper bound**, not "never create while any are open" (matches the base
  template's "≤2 new/run, skip if healthy"). 14 open → **1 free**.
- **≤ 2 new work issues/run**; skip if the backlog is healthy (no busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs progress
  log/snapshot, committed and **pushed to `main` every run** (explicit maintainer instruction).

## ✅ Capability profile (create-only; last verified live run 110, not re-probed run 112)
| Action | Endpoint | Result |
|---|---|---|
| **Create issue** | `POST /issues` | **422 → WORKS** (passes auth, only invalid/missing body) |
| Comment | `POST /issues/{n}/comments` | 403 "Resource not accessible by integration" |
| Apply label | `POST /issues/{n}/labels` | 403 (same) |
| Edit issue | `PATCH /issues/{n}` | 403 (same) |

- **Not re-probed run 112** — filing 0 needs no create, so no POST was issued (no unnecessary writes). Create
  capability is well-established: #15/#16/#17 exist, authored by `app/cursor` (is_bot), created by prior runs.
- `gh api user` → 403 is **normal** for a `ghs_…` App token (no user context) and does **not** mean read-only.
  Git push to `main` works via the agent's git credential (every run).
- ⇒ For any new issue: **file with full body + `@cursor` handoff embedded in the body + "intended labels"
  noted** (can't comment or apply labels). A body `@cursor` mention does NOT auto-dispatch — a maintainer must
  paste the handoff as a real comment. The tracking digest lives in this file (can't edit issue #6).

## 🔝 Top 5 priorities (digest — highest leverage first; correctness → roadmap → hygiene)
1. **#4** (P0/bug) — Fix path & function-identity mismatch so `select` matches stored functions instead of
   always running all tests. *Core promise is broken until this lands.*
2. **#14** (P1/bug) — Fix `learn` cross-product over-linking (each test → only the functions it executed).
   *Second half of core-mapping correctness; independent of #4.*
3. **#5** (P1/test) — Add the E2E test proving `select` runs a SUBSET (not a full fallback). *The single
   most valuable missing test; verifies #4 + #14 together.*
4. **#15** (P1/bug) — Make `select` detect working-tree (uncommitted/staged) changes. *Unblocks the README
   local fast-feedback flow, which otherwise always hits the full fallback.*
5. **#7** (P1/bug-sec) — Patch `simple-git` critical RCE (+5 high / 2 mod) and add an `npm audit` CI gate.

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
| 17 | P2 / test | Fix leaked test-DB pool in global Jest setup (`setup.ts` opens in `beforeAll`, closes a *different* instance in `afterAll`) |
| 11 | P2 / feature | Add a SQLite `DatabaseAdapter` for no-Postgres local mode (roadmap) |
| 12 | P2 / docs (+gfi) | Add `REPO_OVERVIEW.md` + `AGENTS.md` to `main`; fix stale README "Project Structure" |
| 13 | P2 / bug | Fix Action outputs: real `tests-selected`/`tests-run` + propagate `base-ref`/sha |
| 6 | tracking | [Tracking] BuildLens backlog — top priorities & daily digest (live digest lives in this file) |

Closed: #1, #2, #3 (superseded by #4, #5, #6).

## Handoff order (a maintainer must paste `@cursor please implement this issue.` as a comment + apply labels — bot can't)
`#4 → #14 → #5 / #15` (core promise) · `#7 → #8` · `#9 / #10` · `#16` (pairs with #10) · `#17` (test hygiene) · `#11` (after #10) `/ #12` · `#13` (after #4/#8).
Each new issue (#15, #16, #17) already carries the `@cursor` handoff + maintainer note embedded in its body.

## Queued ready-to-file specs
**NONE** — the pool-leak spec was filed run 108 as #17; working-tree/prune-stats were filed run 107 as
#15/#16. No other grounded, net-new, ticketable candidate exists while product code stays frozen. Lower-
leverage observations that are **evidence for existing tickets, not new tickets** (bot can't comment them on):
- **#8** — `ci.yml` ("CI"/`lint-and-test`) and `test.yml` ("Tests"/`test`) are near-identical (same
  push+PR triggers, `postgres:15` + Node 20, build+test); `ci.yml:60` lint is `npm run lint || echo …` over
  the stub `lint = echo 'No linter configured yet'` (package.json:20) = a double no-op "fake" gate. Also
  **`publish-action.yml:43` uses the deprecated `actions/upload-artifact@v3`**, `ci.yml`/`test.yml` use
  **`codecov/codecov-action@v3`**, `.gitignore` excludes `dist/` so the `uses: slem050/BuildLens@v1` Action in
  `example-usage.yml` has no bundle and no `v1` release/tag exists → all part of #8's CI/release hardening.
- **#9** — `coverage/parser.ts extractFunctionMappings:57` has **0 callers** (truly dead); raw `console.error`
  at `diff-analyzer.ts:60,88` bypasses `Logger`. (REPO_OVERVIEW §7 wrongly also lists `parseTestNames` as
  dead — it IS used at `learn.ts:69`.)
- **#10** — SQL is already parameterized/centralized and the 5 perf indexes already exist (`schema.sql:36-40`);
  the only remaining DB gaps are VARCHAR→TEXT truncation (`queries.ts:6-7,17-18,20`), no SSL
  (`postgres-database.ts:11-21`), and no `schema_migrations` → all already in #10. **No "missing index" ticket.**
- **Roadmap (README:252-258) not yet ticketed:** per-test-case coverage, confidence scoring, UI dashboard,
  ML-ranking, language-agnostic, coverage history, test grouping. **Deliberately NOT filed** — Phase 2+ and
  premature while the core promise (#4/#14/#15) is still broken; filing now = inverted priority / busywork.

## Product & audit state (re-verified live run 112)
- Product code **frozen at `2e0d7bc`** ("adding new publish to marketplace") — empty `git diff --stat` vs
  `src`/`package.json`/`package-lock.json`/`action.yml`/`jest.config.js`/`tsconfig.json`/`.github`/`scripts`/`docker-compose*.yml`;
  `git log 2e0d7bc..HEAD -- <product>` empty. HEAD == `origin/main` == `13ae87d` (run 111). No PRs ever.
- `npm audit --omit=dev --package-lock-only` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (same as runs 93–111):
  `simple-git` CRIT (direct, RCE — 6 GHSAs) · `undici`, `@fastify/busboy`, `brace-expansion`, `minimatch`,
  `picomatch` HIGH · `@actions/github` (direct) MOD, `@actions/http-client` MOD. **All covered by #7** → not a new ticket.
- `engines` undefined + no `.nvmrc`; CI tests only Node 20 / `postgres:15`; cron VM runs Node v22.24.0 / npm
  10.9.9 = three unenforced runtime truths (= #8). `lint` is still the stub `echo 'No linter configured yet'` (#8/#9).

## Known doc staleness (re-verified run 112)
- `REPO_OVERVIEW.md` + `AGENTS.md` exist only on `origin/cursor/setup-dev-environment-894a`, **not on `main`**
  (`git ls-tree origin/main` → absent; `Read` on `main` → file-not-found) = unmerged #12 — the always-load-context
  step has no file to read on `main` (this run read them via `git show` from the setup branch).
- `REPO_OVERVIEW.md` §7 calls `coverage/parser.ts#parseTestNames` dead, but it **is used**
  (`commands/learn.ts:69`). Only `extractFunctionMappings` (`coverage/parser.ts:57`, 0 callers) is truly dead.

## Core-promise grounding (code frozen `2e0d7bc`; re-confirmed via fresh full reads run 112)
- `select.ts` — `execute(): Promise<void>:29`; exact per-fn `getFunction:126`; file-level broadening
  `getFunctionsByFilePaths:141`; fallback-to-all `runAllTests()` `:45/:165/:202` (def `:208`) + `catch:197-204`.
  Root cause `coverage/parser.ts normalizePath:160-162` never relativizes absolute Istanbul paths (stored `:89`)
  vs git-relative query paths (`diff-analyzer.ts normalizePath:229` + `getChangedFiles:40/51`) → identity
  mismatch → full fallback (= #4). `#14` cross-product `learn.ts:112/115/131/145` + `createLink:151` (links
  every test in a file to every fn covered by the whole suite). Working-tree gap (= #15) `diff-analyzer.ts
  getCurrentRef:101` (committed `GITHUB_SHA`/`HEAD` only) + `diffSummary([baseRef,currentRef]):39`.
  Prune/stats gap (= #16) `cli.ts` learn:36/select:67/init:100. Pool leak (= #17) `setup.ts` `beforeAll:3-11`
  opens instance A (eager `pg.Pool` `postgres-database.ts:12`) vs `afterAll:13-20` closing a new instance B;
  wired `jest.config.js:13`.

## Environment caveats (cron VM)
- `node_modules` absent each run; no PostgreSQL/Docker here, so a live DB-backed `learn → select` E2E repro
  of #4/#14/#15/#16/#17 is **not runnable** on this VM. The npm registry **is** reachable → `npm audit
  --package-lock-only` is cheap and was run live this run.
