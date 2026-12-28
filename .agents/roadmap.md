# duckmut: roadmap

Status: draft 2026-12-28; Stage 0 passed the same day, and the operator rules
moved from Stage 4 to Stage 3 on its evidence. Implements [design.md](design.md).
Target: v0.1.0 of both the `duckmut` extension and `pytest-duckmut`.
Tracking: [v0.1.0 (#1)](https://github.com/pedrobtz/duckmut/issues/1), in this
repository, for both.

Adapted from the `pkg-roadmap` skill for R packages. This is the one roadmap
for `duckmut` and `py-duckmut`; each stage names the repository its pull
request lands in.

**Stage 0 was a gate, and it passed** ([design §11](design.md#11-roadmap)).
Stages 1 to 9 stay provisional, without issues, until questions 2 and 3 of
[design §13](design.md#13-open-questions-for-the-owner) are answered: the
answers decide whether the extension comes next at all.

## CI policy

- **`quick`**, the default: lint, and the tests on Linux with the newest
  supported DuckDB. Under five minutes.
- **`full`**: every supported platform and DuckDB version, plus the other
  repository's suite against this build once both exist (design §15). A stage
  is `full` only for the reason it gives.

## Stages

| Stage | Title | Repository | CI | Issue | Pull request | Done |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | [Kill experiment](#stage-0--kill-experiment) | py-duckmut | quick | [#2](https://github.com/pedrobtz/duckmut/issues/2) | [#2](https://github.com/pedrobtz/py-duckmut/pull/2), [#3](https://github.com/pedrobtz/py-duckmut/pull/3), [#4](https://github.com/pedrobtz/py-duckmut/pull/4), [#5](https://github.com/pedrobtz/py-duckmut/pull/5), [#6](https://github.com/pedrobtz/py-duckmut/pull/6) | 2026-12-28 |
| 1 | [Extension skeleton](#stage-1--extension-skeleton) | duckmut | full | | | |
| 2 | [Record mode](#stage-2--record-mode) | duckmut | quick | | | |
| 3 | [Mutate mode](#stage-3--mutate-mode) | duckmut | full | | | |
| 4 | [Remaining operators](#stage-4--remaining-operators) | duckmut | quick | | | |
| 5 | [pytest plugin](#stage-5--pytest-plugin) | py-duckmut | quick | | | |
| 6 | [Filters and xdist](#stage-6--filters-and-xdist) | both | quick | | | |
| 7 | [Full CI](#stage-7--full-ci) | both | full | | | |
| 8 | [v0.1.0 readiness](#stage-8--v010-readiness) | both | full | | | |
| 9 | [Review](#stage-9--review) | both | full | | | |

## Stage 0 — Kill experiment

**Issue.** [#2](https://github.com/pedrobtz/duckmut/issues/2), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** Know whether surviving mutants point at real holes in tests, before
any C++ is written.

**Work.**

- `layer_a/`, a script outside the published package: parse a `SELECT` to
  JSON, list mutation points, emit one mutant per point as SQL.
- The Clause, Operator and NULL families of design §4. Identifier
  replacement waits for bound types; window operators only if a query set
  uses them. The three reduction rules adopted in §4 apply from the start.
- Filters: a mutant that does not bind is *invalid*; one whose optimised
  plan equals the original's is *trivially equivalent*. Plans are compared
  with `json_serialize_plan(..., optimize := true)` and data-dependent
  optimisers off, at least `statistics_propagation` (design §7).
- Three query sets, each with a small adapter that says what a test is:
  the maintainer's; one public dbt project with unit tests, using the SQL
  dbt compiles so that dbt itself does not run once per mutant; and TPC-H
  with hand-made fixtures.
- A run that writes one row per mutant (set, query, operator, location,
  change, verdict) to a file, and a report of counts per set and operator.
- A random sample of 50 survivors, drawn with a recorded seed and spread
  over the sets, or all of them if there are fewer. Each is labelled *real
  hole*, *equivalent* or *neither*, with one line of reasoning. The
  maintainer checks the labels before the verdict.
- The verdict, with its numbers, recorded in the design.

**Tests.**

- Each operator: on a hand-written query and table the mutant's result
  differs from the original's, with both results written out by hand, in
  `tests/test_operators.py`.
- One change per mutant: the JSON trees of original and mutant differ at
  exactly the reported node, in `tests/test_operators.py`.
- No change when nothing is mutated: each query in the three sets returns
  the same rows, compared as multisets, after the JSON round trip, in
  `tests/test_round_trip.py`.
- Filters: known-equivalent pairs (`c > 1` and `1 < c`) are dropped, and
  known-different pairs (`c > 1` and `c >= 1`) are kept, each on an empty
  table, on one where the pair's results agree and on one where they
  differ, in `tests/test_filters.py`.
- Verdicts: a planted weak test leaves its known mutant alive and a planted
  strong test kills it, in `tests/test_run.py`.

**Exit criteria.**

- Every test above exists and was seen to fail.
- A second run gives the same mutants and verdicts.
- **The gate.** Of the survivors read, at least one in three is a real hole
  and fewer than half are equivalent. Counts are reported per set, and the
  gate must also hold with TPC-H left out: its fixtures are written for this
  experiment, so holes in them prove little.
- If the gate fails, the project stops: the design says so, `v0.1.0` is
  closed as not planned, and no later stage starts.

**Design.** [§4](design.md#4-mutation-operators),
[§5](design.md#5-two-places-to-mutate) Layer A,
[§7](design.md#7-invalid-and-equivalent-mutants).

## Stage 1 — Extension skeleton

**CI.** `full — first C++, and the supported platforms and versions are fixed
here`.

**Goal.** An extension that loads everywhere it must and changes nothing.

**Work.** DuckDB's C++ extension template with DuckDB as a submodule; CI on
the versions chosen; the settings and `duckmut_contract()` of design §15; a
pre-optimise hook that only observes. A spike lists which query forms reach
the hook: prepared statements, views, Python relations, CTEs, and
`EXPLAIN`.

**Tests.**

- Off means off: serialised plans of the TPC-H and TPC-DS queries equal those
  of the same DuckDB without the extension.
- Contract version and settings: SQL tests with written-out answers.
- Each query form: a counter in the hook goes up by the number of statements
  run.

**Exit criteria.** Tests pass on every supported platform and version, and
the spike's table is in the design. A form that never reaches the hook is
either out of scope in §2 or stops the stage.

**Design.** [§5](design.md#5-two-places-to-mutate) Layer B,
[§15](design.md#15-repositories-and-the-contract-between-them).

## Stage 2 — Record mode

**CI.** `quick`.

**Goal.** For each query, the extension lists its mutation points under
stable names.

**Work.** Record mode, the mutation-points table, mutant naming, and source
locations.

**Tests.**

- Points: compared with Layer A's for the Stage 0 queries, where both apply;
  each difference is listed with its reason.
- Names: equal across two processes and two connections.
- Locations: the text at each location contains the construct named.

**Exit criteria.** The tests above pass, and a survivor's location and
description are readable without the plan, judged on ten examples by the
maintainer.

**Design.** [§6](design.md#6-the-run).

## Stage 3 — Mutate mode

**CI.** `full — it edits plans in memory, so sanitizers and every DuckDB
version must agree before more operators build on it`.

**Goal.** One setting applies exactly one Clause or Operator mutation.

**Work.** Mutate mode and the first two operator families, each with its
"cannot change the result" rule. The rules that read `NOT NULL`, keys and
foreign keys come here, not later: Stage 0 showed that comparing plans catches
almost no equivalent mutant.

**Tests.**

- Each operator: a query and table with a hand-written differing result, and
  one where its rule must refuse.
- Agreement: for mutants both layers can make, the results equal Layer A's
  on the same data.
- Each schema rule: the same query with and without the constraint, refused
  only with it.
- Off means off, as in Stage 1, after a mutant has been set and cleared.
- An unknown mutant name is an error, not a silent original run.

**Exit criteria.** The tests above pass, also under ASan and UBSan.

**Design.** [§4](design.md#4-mutation-operators).

## Stage 4 — Remaining operators

**CI.** `quick`.

**Goal.** The v0.1.0 operator set is complete.

**Work.** NULL, Identifier and window operators. `NULL` as a value is applied
only where a column can be `NULL` and the difference can leave the filter.

**Tests.**

- Each operator: as in Stage 3.
- SQLMutation's published examples: our mutants contain theirs, for the
  families adopted.

**Exit criteria.** The equivalent share on the Stage 0 sets is below Layer
A's.

**Design.** [§4](design.md#4-mutation-operators),
[§7](design.md#7-invalid-and-equivalent-mutants).

## Stage 5 — pytest plugin

**CI.** `quick`.

**Goal.** One command scores a pytest suite and lists the survivors.

**Work.** The connection hook, test naming, mutation on in the test body
only, rerunning only the tests that reach a mutant, timeouts, the report,
and the contract check on load.

**Tests.** With pytest's own `pytester`, on small suites written for it:

- a planted weak suite reports exactly its known survivors, a strong one
  none;
- a fixture's queries never appear among the mutation points;
- each mutant reruns exactly the tests recorded for it;
- failure, query error and timeout are reported apart;
- an unsupported contract version stops the run, naming both versions.

**Exit criteria.** The tests above pass, and one command completes on a
public project whose Python tests use DuckDB, named in the pull request.

**Design.** [§6](design.md#6-the-run),
[§15](design.md#15-repositories-and-the-contract-between-them).

## Stage 6 — Filters and xdist

**CI.** `quick`.

**Goal.** Mutants that cannot be killed are dropped, and parallel runs are
safe.

**Work.** The invalid and trivially-equivalent filters in the extension;
`pytest-xdist` support.

**Tests.**

- Filters: the known-equivalent and known-different pairs of Stage 0.
- Dropped mutants: none gives a different result on the Stage 0 data.
- `xdist`: the same mutants and verdicts with one worker and with four.

**Exit criteria.** The tests above pass.

**Design.** [§7](design.md#7-invalid-and-equivalent-mutants).

## Stage 7 — Full CI

**CI.** `full`.

**Goal.** Both repositories are green on everything they claim to support.

**Work.** No features. Fix what the full profile, the sanitizers and the
cross-repository runs of design §15 find. Inject faults from a tested
project's bug history and check that each has a matching mutant.

**Tests.** No new behaviour. The seeded faults are the oracle for the
operator set.

**Exit criteria.** `full` is green on both default branches. Each seeded
fault has a mutant or a filed issue.

**Design.** [§10](design.md#10-testing-duckmut-itself).

## Stage 8 — v0.1.0 readiness

**CI.** `full`.

**Goal.** Both halves could be released as they stand.

**Work.** User documentation, changelogs, version 0.1.0, the community
extension descriptor, a PyPI release workflow, and a TestPyPI upload.

**Tests.** The commands in both READMEs, run in a clean environment, print
what the READMEs show.

**Exit criteria.** `full` is green on the merge commits, and the TestPyPI
package installs and runs.

**Design.** [§15](design.md#15-repositories-and-the-contract-between-them).

## Stage 9 — Review

**CI.** `full`.

**Goal.** The release candidate has been reviewed as a whole.

**Work.** A critical review of code, tests and documentation in both
repositories. Its blocking and required findings become sub-issues.

**Tests.** Each bug fixed gets a test that failed before the fix.

**Exit criteria.** Every blocking and required finding is closed and `full`
is green on both default branches. Submitting to the community registry and
PyPI follows, when the maintainer says so.

## After 0.1.0

- [§8](design.md#8-later-data-that-kills), data that kills: a second product.
  Its target is to kill at least half of Stage 0's non-equivalent survivors.
  Question 2 of §13 could move it ahead of Stage 5.
- [§9](design.md#9-other-drivers), the `testthat`, dbt and SQL drivers: each
  needs a stable contract first.
- [§2](design.md#2-scope), the kill matrix and mutating `INSERT`, `CREATE
  TABLE AS` and `MERGE`: not needed to score query tests.

## Blocking open questions

All are in [§13](design.md#13-open-questions-for-the-owner).

- Questions 2 and 3 block everything after Stage 0.
- Questions 7 and 8 block Stage 1, if question 3 is answered with C++.
- Question 4 was settled with a public project in place of the maintainer's.
- Questions 5 and 6 block nothing in v0.1.0.
