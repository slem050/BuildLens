# BuildLens Ticket Manager — Current State & Task Flow

> **Read this first** at the start of every run (then `docs/TICKET_MANAGER_LOG.md` for full
> history, and `REPO_OVERVIEW.md` + `AGENTS.md` once #12 lands them on `main` — today they live
> only on `origin/cursor/setup-dev-environment-894a`, read via `git show`). This file is a concise
> snapshot, **overwritten every run** and pushed to `main`.

**Last run:** 113 — 2026-12-12 (daily cron) · **Filed:** 0 · **Backlog:** 14 / 15 open (1 slot free)

**Headline (run 113):** **Filed 0 — backlog healthy, product frozen, no net-new grounded gap.**
Same posture as runs 109–112. No product-code change since run 108 (HEAD == `origin/main` == `2ab918f`
[run 112 docs]; product frozen at `2e0d7bc`; **no PRs ever**). This run re-traced the core promise from
**fresh FULL reads of all 11 core source files** (`function-parser`, `coverage/parser`, `diff-analyzer`,
`select`, `learn`, `jest-runner`, `queries`, `repository`, `schema.sql`, `action`, `cli`) + both CI
workflows + a live `npm audit`. Every finding maps to an existing ticket (#4–#17): #4 path + function-
identity mismatch → full fallback, #14 cross-product over-linking, #15 committed-only diff, #13 Action
0/0 outputs, #10 VARCHAR, #9 `console.error`/dead code, #8 `ci.yml`≈`test.yml` + soft lint, #7 the 8
vulns. `npm audit` **still 8** `{crit:1, high:5, mod:2}` — same packages as runs 93–112, all under #7.
**No new ticket filed**; the 1 free slot is left empty on purpose (quality over volume). Absent a
product-code change or a genuinely new grounded gap, future runs should keep filing 0 and say so.

## Hard constraints
- **≤ 15 OPEN issues total** (user cap, re-stated runs 112–113: "15 tickets maximum, don't create more
  if we've already got open"). Interpreted as an **upper bound** (matches the base template's "≤2 new/run,
  skip if healthy"). 14 open → **1 free**. Either reading (hard cap, or "don't add while open") ⇒ file 0.
- **≤ 2 new work issues/run**; skip if the backlog is healthy (no busywork).
- **Issues only** — never open PRs or change product code. The one allowed write is this docs progress
  log/snapshot, committed and **pushed to `main` every run** (explicit maintainer instruction).

## ⚠️ Capability (re-assessed run 113 against CURRENT sanctioned tooling)
There is **no sanctioned GitHub issue-write / comment / label tool available to this run**:
| Surface | Tools | Can it write issues? |
|---|---|---|
| `cursor-github` MCP | all `GET` (list/get/search) | **No — read-only** |
| Cursor Automation Tools MCP | `open_git_pr`, `automation_memory` | **No issue/comment/label tool** (PR + memory only) |
| `gh` CLI | authenticated | Platform marks it **READ-ONLY**; "do NOT use for creating issues" |
| git push | agent credential | **Yes — docs → `main`** (every run) |

- Prior runs (107/108) created #15/#16/#17 via a `gh api POST /issues` probe and recorded "create-only
  (422 WORKS; comment/label 403)". This run the current platform instruction explicitly marks `gh`
  read-only, so the gh-create probe was **not re-run** (it conflicts with that instruction, and filing 0
  needs no create). ⇒ Whether gh-create still authenticates is **unverified this run**; regardless, there
  is no new grounded gap to file, so capability is moot for run 113's output.
- Consequence for dispatch: a maintainer (or a token with `issues:write`/`pull_requests:write`) must paste
  `@cursor please implement this issue.` as a real comment + apply labels — a body `@cursor` mention does
  not auto-dispatch. #15/#16/#17 carry the embedded handoff text in their bodies. The Top-5 digest lives
  in this file (issue #6 can't be edited by this run's tooling).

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

## Current OPEN backlog (14; all show 0 labels / 0 comments — this run's tooling can't apply)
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

## Handoff order (a maintainer must paste `@cursor please implement this issue.` + apply labels)
`#4 → #14 → #5 / #15` (core promise) · `#7 → #8` · `#9 / #10` · `#16` (pairs with #10) · `#17` (test hygiene) · `#11` (after #10) `/ #12` · `#13` (after #4/#8).
Each of #15/#16/#17 already carries the `@cursor` handoff + maintainer note embedded in its body.

## Queued ready-to-file specs
**NONE.** No net-new grounded, non-dup, ticketable candidate exists while product code stays frozen.
Lower-leverage observations found this run that are **evidence for existing tickets or deliberate skips,
not new tickets**:
- **#8** — `ci.yml` ("CI"/`lint-and-test`) and `test.yml` ("Tests"/`test`) are near-identical (same
  push+PR on `main`/`master`, `postgres:15` + Node 20, build+test); `ci.yml:60` lint = `npm run lint ||
  echo …` over the stub `lint = "echo 'No linter configured yet'"` (package.json:20) = double no-op gate.
  Workflows also pin `codecov/codecov-action@v3`; `.gitignore` excludes `dist/` while `example-usage.yml`
  consumes `slem050/BuildLens@v1` (no committed bundle, no `v1` tag) → all under #8's CI/release hardening.
- **#9** — `coverage/parser.ts extractFunctionMappings:57` has **0 callers** (truly dead; `learn.ts` does
  its own inline mapping at `:114-155`); raw `console.error` at `diff-analyzer.ts:60,88` bypasses `Logger`;
  `learn.ts testBaseName:113` computed-but-unused (dead). (REPO_OVERVIEW §7 wrongly also calls
  `parseTestNames` dead — it IS used at `learn.ts:69`.)
- **#10** — SQL fully parameterized/centralized and the 5 perf indexes already exist (`schema.sql:36-40`);
  only VARCHAR→TEXT (`queries.ts:6-7,17-18,20`), no SSL (`postgres-database.ts`), no `schema_migrations`
  remain → all already in #10. **No "missing index" ticket.**
- **Deliberate skips (grounded but blocked behind #4/#14 / too low-leverage for the free slot):**
  (a) `select.ts` never force-includes changed *test* files in the run set — `learn.ts:116` skips
  `.spec./.test.` files when storing functions, so a test-only change maps to no function → full fallback
  (safe, not reduced). Latent design gap, dominated by #4/#14. (b) `learn.ts:131-153` creates links
  one-by-one (`repository.createLink` per pair, no transaction/batch) → atomicity + perf, but link volume
  collapses once #14 is fixed. (c) `learn.ts:64` extracts the Jest JSON via greedy `/\{[\s\S]*\}/` mixed
  with `--coverageReporters=text` — fragile but works in practice; folds into #9 hygiene.
- **Roadmap (README:252-258) not yet ticketed:** per-test-case coverage, confidence scoring, UI dashboard,
  ML-ranking, language-agnostic, coverage history, test grouping. **Deliberately NOT filed** — Phase 2+ and
  premature while the core promise (#4/#14/#15) is still broken; filing now = inverted priority / busywork.

## Product & audit state (re-verified live run 113)
- Product code **frozen at `2e0d7bc`** ("adding new publish to marketplace") — empty `git diff --stat
  2e0d7bc..HEAD` vs `src`/`package.json`/`package-lock.json`/`action.yml`/`jest.config.js`/`tsconfig.json`/
  `.github`/`scripts`/`docker-compose*.yml`. HEAD == `origin/main` == `2ab918f` (run 112). No PRs ever.
- `npm audit --omit=dev --package-lock-only` = **8 vuln pkgs** `{crit:1, high:5, mod:2}` (same as runs
  93–112): `simple-git` CRIT (direct, RCE) · `undici`, `@fastify/busboy`, `brace-expansion`, `minimatch`,
  `picomatch` HIGH · `@actions/github` (direct) MOD, `@actions/http-client` MOD. **All covered by #7.**
- `engines` undefined + no `.nvmrc`; CI tests only Node 20 / `postgres:15`; cron VM runs Node v22.x (= #8).
  `lint` is still the stub `echo 'No linter configured yet'` (#8/#9).

## Known doc staleness (re-verified run 113)
- `REPO_OVERVIEW.md` + `AGENTS.md` exist only on `origin/cursor/setup-dev-environment-894a`, **not on
  `main`** (`Read` on `main` → file-not-found) = unmerged **#12** — the always-load-context step has no
  file to read on `main` (read via `git show` from the setup branch).
- `REPO_OVERVIEW.md` §7 calls `coverage/parser.ts#parseTestNames` dead, but it **is used**
  (`commands/learn.ts:69`). Only `extractFunctionMappings` (`coverage/parser.ts:57`, 0 callers) is truly dead.

## Core-promise grounding (code frozen `2e0d7bc`; re-confirmed via fresh FULL reads run 113)
- `select.ts` — `execute(): Promise<void>:29`; exact per-fn `getFunction:126`; file-level broadening
  `getFunctionsByFilePaths:141`; fallback-to-all `runAllTests()` `:45/:165/:202` (def `:208`) + `catch:197-204`.
  Root cause: `coverage/parser.ts normalizePath:160-162` only strips `./` → never relativizes absolute
  Istanbul paths (stored `:89`, passed `learn.ts:138/147`) vs git-relative query paths (`diff-analyzer.ts
  normalizePath:229` + `getChangedFiles:51`). Compounded by name identity: `learn` stores bare Istanbul
  `fnCoverage.name` (`learn.ts:133`) while `select` queries ts-morph `Class.method` names
  (`function-parser.ts extractMethodInfo:128`), and stores `decl.end.line` vs queries whole-body end. ⇒
  `getFunction` + `getFunctionsByFilePaths` both miss → `impactedTests.length===0` → full fallback (= **#4**).
- `#14` cross-product `learn.ts:112-153` + `createLink:151` (links every test in a file to every fn covered
  by the whole suite). Working-tree gap (= **#15**) `diff-analyzer.ts getCurrentRef:101` (committed
  `GITHUB_SHA`/branch/HEAD only) + `diffSummary([baseRef,currentRef]):39`. Prune/stats gap (= **#16**)
  `cli.ts` learn:36/select:67/init:100 (no prune/stats). Pool leak (= **#17**) `setup.ts` `beforeAll` opens
  instance A vs `afterAll` closing a new instance B; wired `jest.config.js`.

## Environment caveats (cron VM)
- `node_modules` absent each run; no PostgreSQL/Docker here, so a live DB-backed `learn → select` E2E repro
  of #4/#14/#15/#16/#17 is **not runnable** on this VM. The npm registry **is** reachable → `npm audit
  --package-lock-only` is cheap and was run live this run.
