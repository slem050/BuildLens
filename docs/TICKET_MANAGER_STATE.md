# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run, then skim the tail of `docs/TICKET_MANAGER_LOG.md`
> for history. `REPO_OVERVIEW.md` + `AGENTS.md` are the shared source of truth but live **only** on
> `origin/cursor/setup-dev-environment-894a` (still unmerged = **#12**); read them via
> `git show origin/cursor/setup-dev-environment-894a:REPO_OVERVIEW.md` and `…:AGENTS.md`. This file
> is a concise snapshot, **overwritten every run** and pushed to `main` (per maintainer instruction).

**Last run:** 124 — 2027-01-01 (daily cron) · **Filed:** 0 · **Backlog:** 14 / 15 open (1 slot free)

## Headline (run 124)
**Filed 0 — backlog healthy, product frozen, no net-new grounded gap, and no sanctioned
issue-creation tool this run.** Identical posture to runs 109–123. No product-code change since run
108 (`git diff --stat 2e0d7bc..HEAD -- <product paths>` is **empty**; HEAD == `origin/main` ==
`2b2ac7a` [run 123 docs]; `git rev-list --left-right --count origin/main...HEAD` = `0 0`; **no PRs
ever** — `gh pr list --state all` → none). Re-synced live and grounded by **FRESH reads** of the
core path this run: `select.ts`, `coverage/parser.ts`, `commands/learn.ts`, `git/diff-analyzer.ts`,
plus `README` + `package.json` + `gh issue list` / `cursor-github` + last 15 commits + a live
`npm audit`. Every finding maps to an existing ticket (#4–#17). `npm audit` **still 8**
`{crit:1, high:5, mod:2}` — same packages as runs 93–123, all under #7. The 1 free slot is left empty
on purpose (quality over volume, per the user's ≤15 cap).

## ⚠️ The real blocker is dispatch/implementation, not ticket creation
**No ticket has ever been implemented: there are no PRs on this repo, ever, and all 14 open issues
carry 0 comments / 0 labels (re-confirmed live run 124 via `gh issue list --json comments,labels`).**
The core promise (#4) is still broken — `select` always falls back to the full suite. Filing a 15th
ticket does not move the project; what moves it is a maintainer (or a token with
`issues:write`+`pull_requests:write`) that can **paste `@cursor please implement this issue.` + apply
labels** on the top tickets (starting with **#4**) so an engineering agent picks them up and opens
PRs. A body-only `@cursor` mention does not auto-dispatch. #15/#16/#17 already carry the embedded
handoff text in their bodies.

## Hard constraints (user, re-stated run 124)
- **≤ 15 OPEN issues total** — "make sure we got 15 tickets maximum, don't create more if we got
  already open." 14 open → **1 free**. Upper bound, not a floor: file 0 unless a genuinely
  high-leverage new gap appears (no padding to 15).
- **≤ 2 new work issues/run**; skip if healthy (no busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs
  progress log/snapshot under `docs/`, committed and **pushed to `main` every run** via
  `git push origin HEAD:main`, and **read at the start of every run** (explicit maintainer
  instruction, re-confirmed run 124).

## ⚠️ Capability (re-assessed run 124 vs current sanctioned tooling)
No sanctioned GitHub issue-write / comment / label tool is available to this run:
| Surface | Tools | Can it write issues? |
|---|---|---|
| `cursor-github` MCP | all `GET` (list/get/search) | **No — read-only** |
| Cursor Automation Tools MCP | `open_git_pr`, `automation_memory` | **No issue/comment/label tool** (PR + memory only) |
| `gh` CLI | authenticated (`ghs_…`) | Platform marks it **READ-ONLY** this run ("do NOT use for creating issues") |
| git push | agent credential | **Yes — docs → `main`** (every run) |

`GetDynamicTools` on the Automation Tools namespace this run returned exactly `open_git_pr` +
`automation_memory`; a catalog-wide `issue|comment|label` search returned only `cursor-github` **GET**
endpoints + `subscribe_*` — **no create/comment/label tool anywhere**. Step 6 (`@cursor` handoff
comment) is therefore unexecutable this run — and moot, since 0 issues were filed and the task forbids
commenting on pre-existing/already-assigned issues.

## 🔝 Top 5 priorities (digest — highest leverage first; correctness → roadmap → hygiene)
1. **#4** (P0/bug) — Fix path & function-identity mismatch so `select` matches stored functions
   instead of always running all tests. *Core promise is broken until this lands.*
2. **#14** (P1/bug) — Fix `learn` cross-product over-linking (each test → only functions it executed).
   *Second half of core-mapping correctness; independent of #4.*
3. **#5** (P1/test) — Add the E2E test proving `select` runs a SUBSET (not a full fallback). *Single
   most valuable missing test; verifies #4 + #14 together.*
4. **#15** (P1/bug) — Make `select` detect working-tree (uncommitted/staged) changes. *Unblocks the
   README local fast-feedback flow, which otherwise always hits the full fallback.*
5. **#7** (P1/bug-sec) — Patch `simple-git` critical RCE (+5 high / 2 mod) and add an `npm audit` CI gate.

## Current OPEN backlog (14; all show 0 labels / 0 comments — this run's tooling can't apply)
| # | Priority / type | Title |
|---|-----------------|-------|
| 4 | P0 / bug | Fix path & function-identity mismatch so `select` matches stored functions (not full fallback) |
| 14 | P1 / bug | Fix `learn` cross-product over-linking (each test → only functions it executed) |
| 5 | P1 / test | Add E2E test proving `select` runs a SUBSET of tests (not a full fallback) |
| 15 | P1 / bug | Make `select` detect working-tree (uncommitted/staged) changes, not just committed diffs |
| 16 | P1 / feature | Add `prune` + `stats` CLI commands to clean stale functions / inspect the mapping DB |
| 7 | P1 / bug (sec) | Patch crit/high dep vulns (`simple-git` RCE, `@actions/github`/undici) + npm audit CI gate |
| 8 | P1 / chore | Harden CI/release: commit & verify `dist/`, Node×PG matrix, coverage gate, runtime pin, de-dup `ci.yml`≈`test.yml` |
| 9 | P1 / chore (+gfi) | Real ESLint+Prettier+EditorConfig lint gate; route output via `Logger`; stop swallowing errors |
| 10 | P1 / chore (db) | DB schema hygiene: `TEXT` path/name cols, SSL for managed PG, versioned migrations |
| 17 | P2 / test | Fix leaked test-DB pool in global Jest setup (`setup.ts` opens in `beforeAll`, closes a *different* instance in `afterAll`) |
| 11 | P2 / feature | Add a SQLite `DatabaseAdapter` for no-Postgres local mode (roadmap) |
| 12 | P2 / docs (+gfi) | Add `REPO_OVERVIEW.md` + `AGENTS.md` to `main`; fix stale README "Project Structure" |
| 13 | P2 / bug | Fix Action outputs: real `tests-selected`/`tests-run` + propagate `base-ref`/sha |
| 6 | tracking | [Tracking] BuildLens backlog — top priorities & daily digest (live digest lives in this file) |

Closed: #1, #2, #3 (superseded by #4, #5, #6).

## Handoff order (a maintainer must paste `@cursor please implement this issue.` + apply labels)
`#4 → #14 → #5 / #15` (core promise) · `#7 → #8` · `#9 / #10` · `#16` (pairs with #10) · `#17`
(test hygiene) · `#11` (after #10) `/ #12` · `#13` (after #4/#8).
Each of #15/#16/#17 already carries the `@cursor` handoff + maintainer note embedded in its body.

## Queued ready-to-file specs
**NONE actionable now.** No net-new grounded, non-dup, high-leverage candidate exists while product
code stays frozen. The best-grounded future candidate (keep documented, do **not** file until the
core bug #4 lands, or it is inverted priority / busywork):
- **`select` never force-includes a directly-changed test file in the run set.** `diff-analyzer`
  treats `*.spec.ts`/`*.test.ts` as source files (`isSourceFile` `diff-analyzer.ts:224-226`), but
  `learn.ts:116-118` skips storing functions for `.spec.`/`.test.` files, so a test-only change maps
  to **no** stored function → `impactedTests.length===0` → full fallback. A proper TIA tool should
  always run a directly-edited test file. Distinct from #4/#14/#15, but **dominated** by #4 (select
  sub-selects nothing at all today). File as P2/bug *after* #4.

Other grounded-but-not-filed observations (evidence for existing tickets or deliberate skips):
- **#8** — `ci.yml` ("CI"/`lint-and-test`) ≈ `test.yml` ("Tests"/`test`) near-identical (both: push+PR
  on `main`/`master`, `postgres:15` service on 5433, Node 20, `npm ci` → build → `test:ci`). `ci.yml`
  adds `npm run lint || echo …` over the stub `lint = "echo 'No linter configured yet'"`
  (`package.json:20`) = double no-op gate; `.gitignore` excludes `dist/` while `example-usage.yml`
  consumes `slem050/BuildLens@v1` (no committed bundle, no `v1` tag) → all under #8. 5 workflow files.
- **#9** — `coverage/parser.ts extractFunctionMappings:57` has **0 callers** (dead; grep-confirmed
  run 124 — only its own definition in `src/`); raw `console.error` at `diff-analyzer.ts:60,88`;
  empty/warn-only catch blocks swallow errors (`learn.ts:71`, `diff-analyzer.ts:111/131/138/149`);
  `learn.ts testBaseName:113` computed-but-unused. (REPO_OVERVIEW §7 also calls `parseTestNames` dead
  — it IS used at `learn.ts:69`; see staleness note.)
- **#10** — SQL fully parameterized/centralized and the **5 perf indexes already exist**
  (`queries.ts:38-42`); `GET_FUNCTION` (`queries.ts:67-70`) + `GET_FUNCTIONS_BY_FILE_PATHS`
  (`queries.ts:76-78`, `= ANY($1::text[])`) are exact-match. Only VARCHAR→TEXT (`queries.ts:5-6,16-17,20`),
  no SSL, no `schema_migrations` remain → all in #10.
- **#7 (run 124)** — `simple-git` still enumerates several RCE/option-parsing-bypass advisories, but the
  fix (bump the package) is unchanged and already #7's headline → no new ticket.
- **Roadmap (README:250-259) not yet ticketed** — per-test-case coverage, confidence scoring, UI
  dashboard, ML-ranking, language-agnostic, coverage history, test grouping, **SQLite local mode**
  (SQLite = #11). **Deliberately NOT filed** — Phase 2+ and premature while the core promise
  (#4/#14/#15) is still broken; filing now = inverted priority / busywork.

## Product & audit state (re-verified live run 124)
- Product code **frozen at `2e0d7bc`** ("adding new publish to marketplace") — empty
  `git diff --stat 2e0d7bc..HEAD` vs `src`/`package.json`/`package-lock.json`/`action.yml`/
  `jest.config.js`/`tsconfig.json`/`.github`/`scripts`/`docker-compose*.yml`. HEAD ==
  `origin/main` == `2b2ac7a` (run 123). `git rev-list --left-right --count origin/main...HEAD` = `0 0`.
  No PRs ever.
- `npm audit --omit=dev --package-lock-only` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (same count as
  runs 93–123): `simple-git` CRIT (direct, RCE) · `undici`, `@fastify/busboy`, `brace-expansion`,
  `minimatch`, `picomatch` HIGH · `@actions/github` (direct) MOD, `@actions/http-client` MOD. **All
  covered by #7.**
- `engines` undefined + no `.nvmrc`; CI tests only Node 20 / `postgres:15`; cron VM runs Node
  **v24.24.0** / npm 10.9.9 (the unpinned-runtime drift #8 warns about). `lint` is still the stub
  `echo 'No linter configured yet'` (#8/#9).

## Known doc staleness (re-verified run 124)
- `REPO_OVERVIEW.md` + `AGENTS.md` exist only on `origin/cursor/setup-dev-environment-894a`,
  **not on `main`** (`git cat-file -e origin/main:…` → file-not-found for each) = unmerged **#12** —
  the always-load-context step has no file to read on `main`.
- `REPO_OVERVIEW.md` §7 calls `coverage/parser.ts#parseTestNames` dead, but it **is** used
  (`commands/learn.ts:69`; def `parser.ts:124`). Only `extractFunctionMappings` (`coverage/parser.ts:57`,
  0 callers) is dead. (Fold the §7 correction into #12 when it lands.)
- README "Project Structure" (`README.md:223-248`) still lists the old `db/repository.ts` +
  `db/schema.sql`-only layout, missing `db/interface.ts`, `db/postgres-database.ts`, `db/queries.ts`,
  `action.ts`, `index.ts`, `src/__tests__/**` → folds into #12.

## Core-promise grounding (code frozen `2e0d7bc`; anchors re-confirmed run 124 by FRESH reads)
- `select.ts` — `execute(): Promise<void>:29`; fallback-to-all `runAllTests()` called at `:45/:165/:202`
  (def `:208`); `impactedTests.length === 0` guard `:159`. **It does not use the coverage parser at
  all** — it identifies changed functions via ts-morph (`function-parser`) over the working-tree file.
  Root cause: `learn` stores the Istanbul coverage key via `coverage/parser.ts normalizePath:160-163`
  which only strips `./` → never relativizes absolute Istanbul paths (stored `learn.ts:138`) vs
  git-relative query paths (`diff-analyzer.ts normalizePath:229-230` + `getChangedFiles:51`). Compounded
  by name identity: `learn` stores bare Istanbul `fnCoverage.name` (`learn.ts:133`) while `select`
  queries ts-morph `Class.method` names, and stores `decl` span (`learn.ts:134-135`) vs queries
  whole-body span → `getFunction` (`select.ts:126` → `GET_FUNCTION` exact 4-tuple, `queries.ts:67-70`)
  + file-only fallback `getFunctionsByFilePaths` (`select.ts:141` → `GET_FUNCTIONS_BY_FILE_PATHS` exact
  path, `queries.ts:76-78`) both miss → `functionIds=[]` → `getTestsForFunctions([])` returns `[]`
  (`repository.ts:107`) → `impactedTests==0:159` → `runAllTests:165`. **Verified full-fallback.** (= **#4**)
- `#14` cross-product `learn.ts:112-153`: outer loop per test FILE (`:112`), inner loop over **ALL**
  covered files in the aggregate run (`:115`), per covered function links **every** test in that file
  (`createLink:151`) → every test ↔ every covered function. So even with #4 fixed, `select` would still
  pick ~all tests. Dead `testBaseName:113`.
- `#15` working-tree gap `diff-analyzer.ts getCurrentRef:101` (committed `GITHUB_SHA`/branch/HEAD only)
  + `diffSummary([baseRef,currentRef]):39`. `#16` prune/stats gap (`cli.ts` only wires learn/select/init).
  `#17` pool leak `setup.ts` (`beforeAll` opens instance A vs `afterAll` closing instance B).
  `#13` `action.ts:51-52` hardcodes `'0'`/`'0'`; only re-sets `GITHUB_BASE_REF`/`GITHUB_SHA` when
  already set. `#11` `database.ts` factory only constructs `PostgresDatabase` (adapter seam is
  `interface.ts` — a SQLite adapter is the clean extension point).

## Environment caveats (cron VM)
- `node_modules` absent each run. Per `AGENTS.md`, this VM has **native PostgreSQL 16 on 5433** (no
  Docker; `buildlens` + `buildlens_test` exist; start with `sudo pg_ctlcluster 16 main start`), so a
  live DB-backed `learn → select` E2E repro of #4/#14 **is** runnable here — but it needs `npm ci` +
  `tsc` + a full Jest `learn` cycle, which is **not cheap** and would not change this run's decision
  (file 0; #4 already filed with an airtight static trace). Deferred deliberately; the npm registry is
  reachable so `npm audit --package-lock-only` is cheap and was run live this run.
- ~95 stale `origin/cursor/buildlens-issue-backlog-*` remote branches have accumulated. Cosmetic
  clutter from the per-run branch model; not filed. A maintainer could prune.
- `docs/TICKET_MANAGER_LOG.md` is ~672 KB / ~7173 lines (append-only history). Still fine to read the
  STATE snapshot + LOG tail; if the LOG becomes unwieldy a maintainer may rotate/archive it (not done
  unprompted — it is the audit trail).
