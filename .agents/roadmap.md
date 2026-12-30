# duckmut: roadmap

Status: revised 2026-12-28, after Stage 0 passed. The maintainer chose a Python
plugin before the C++ extension, and scoring tests before generating data, so
Stages 1 to 9 were replaced. Implements [design.md](design.md).
Target: v0.1.0 of `pytest-duckmut`, on
[PyPI](https://pypi.org/project/pytest-duckmut/0.1.0/) since 2026-12-30.
Tracking: [v0.1.0 (#1)](https://github.com/pedrobtz/duckmut/issues/1), in this
repository. The code lands in `py-duckmut`.

Adapted from the `pkg-roadmap` skill for R packages.

## CI policy

- **`quick`**, the default: lint, and the tests on Linux with the newest
  supported DuckDB. Under five minutes.
- **`full`**: Linux, macOS and Windows, with every supported Python and DuckDB.
  Only the three closing stages need it.

## Stages

| Stage | Title | Repository | CI | Issue | Pull request | Done |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | [Kill experiment](#stage-0--kill-experiment) | py-duckmut | quick | [#2](https://github.com/pedrobtz/duckmut/issues/2) | [#2](https://github.com/pedrobtz/py-duckmut/pull/2), [#3](https://github.com/pedrobtz/py-duckmut/pull/3), [#4](https://github.com/pedrobtz/py-duckmut/pull/4), [#5](https://github.com/pedrobtz/py-duckmut/pull/5), [#6](https://github.com/pedrobtz/py-duckmut/pull/6) | 2026-12-28 |
| 1 | [Quieter operators](#stage-1--quieter-operators) | py-duckmut | quick | [#5](https://github.com/pedrobtz/duckmut/issues/5) | [#9](https://github.com/pedrobtz/py-duckmut/pull/9) | 2026-12-28 |
| 2 | [Record mode](#stage-2--record-mode) | py-duckmut | quick | [#6](https://github.com/pedrobtz/duckmut/issues/6) | [#10](https://github.com/pedrobtz/py-duckmut/pull/10) | 2026-12-28 |
| 3 | [Mutate and report](#stage-3--mutate-and-report) | py-duckmut | quick | [#7](https://github.com/pedrobtz/duckmut/issues/7) | [#11](https://github.com/pedrobtz/py-duckmut/pull/11) | 2026-12-28 |
| 4 | [Remaining operators](#stage-4--remaining-operators) | py-duckmut | quick | [#8](https://github.com/pedrobtz/duckmut/issues/8) | [#12](https://github.com/pedrobtz/py-duckmut/pull/12), [#14](https://github.com/pedrobtz/py-duckmut/pull/14) | 2026-12-29 |
| 5 | [Parallel runs](#stage-5--parallel-runs) | py-duckmut | quick | [#9](https://github.com/pedrobtz/duckmut/issues/9) | [#15](https://github.com/pedrobtz/py-duckmut/pull/15) | 2026-12-29 |
| 6 | [Full CI](#stage-6--full-ci) | py-duckmut | full | [#10](https://github.com/pedrobtz/duckmut/issues/10) | [#17](https://github.com/pedrobtz/py-duckmut/pull/17) | 2026-12-29 |
| 7 | [v0.1.0 readiness](#stage-7--v010-readiness) | py-duckmut | full | [#11](https://github.com/pedrobtz/duckmut/issues/11) | [#18](https://github.com/pedrobtz/py-duckmut/pull/18) | 2026-12-29 |
| 8 | [Review](#stage-8--review) | py-duckmut | full | [#12](https://github.com/pedrobtz/duckmut/issues/12) | [#19](https://github.com/pedrobtz/py-duckmut/pull/19), [#20](https://github.com/pedrobtz/py-duckmut/pull/20) | 2026-12-29 |
| 9 | [Queries in fixtures](#stage-9--queries-in-fixtures) | py-duckmut | quick | [#43](https://github.com/pedrobtz/duckmut/issues/43) | [#21](https://github.com/pedrobtz/py-duckmut/pull/21) | 2026-12-29 |
| 10 | [Accepted survivors and changed code](#stage-10--accepted-survivors-and-changed-code) | py-duckmut | quick | [#44](https://github.com/pedrobtz/duckmut/issues/44) | [#23](https://github.com/pedrobtz/py-duckmut/pull/23) | 2026-12-29 |
| 11 | [Columns and text](#stage-11--columns-and-text) | py-duckmut | quick | [#45](https://github.com/pedrobtz/duckmut/issues/45) | [#22](https://github.com/pedrobtz/py-duckmut/pull/22), [#26](https://github.com/pedrobtz/py-duckmut/pull/26) | 2026-12-29 |
| 12 | [Queries written in tests](#stage-12--queries-written-in-tests) | py-duckmut | quick | [#49](https://github.com/pedrobtz/duckmut/issues/49) | [#24](https://github.com/pedrobtz/py-duckmut/pull/24) | 2026-12-29 |
| 13 | [Second review](#stage-13--second-review) | py-duckmut | full | [#46](https://github.com/pedrobtz/duckmut/issues/46) | [#27](https://github.com/pedrobtz/py-duckmut/pull/27), [#28](https://github.com/pedrobtz/py-duckmut/pull/28), [#29](https://github.com/pedrobtz/py-duckmut/pull/29), [#30](https://github.com/pedrobtz/py-duckmut/pull/30) | 2026-12-29 |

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

## Stage 1 — Quieter operators

**Issue.** [#5](https://github.com/pedrobtz/duckmut/issues/5), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** The mutator is part of the package, and no longer makes the mutants
Stage 0 showed to be pointless.

**Work.**

- Move the mutator from `layer_a/` into `pytest_duckmut`. `layer_a/` keeps the
  experiment and imports it, so its results stay reproducible.
- `NULL` as a value: only where an operand can be `NULL` and the difference
  can leave the filter.
- `UNION` to `UNION ALL`: not where duplicates are ignored, such as under an
  `EXCEPT`. `LEFT` to `INNER`: not where a declared foreign key and `NOT NULL`
  guarantee a match.
- Inserting a `DISTINCT` and dropping a `GROUP BY` key: off by default.
- The rules read declared constraints only, never the rows in a table: weak
  test data must not hide a mutant.

**Tests.**

- Each rule: a query where it must refuse and a near twin where it must not,
  with both results written out by hand, in `tests/test_operators.py`.
- Each schema rule: the same query with and without the constraint, refused
  only with it, in `tests/test_operators.py`.
- No rule reads data: the same mutants on empty and on filled tables, in
  `tests/test_operators.py`.
- Against Stage 0's evidence, in `tests/test_evidence.py`: no mutant that a
  test killed, and none labelled a real hole, is refused as equivalent. What
  is off by default is counted apart.

**Exit criteria.**

- The tests above pass and were seen to fail.
- The pull request gives, per set, how many survivors remain, and how many of
  the 11 labelled equivalent are gone. The rules were written knowing those
  11, so that count shows they work, not how well they generalise; Stage 4
  measures that.

**Design.** [§4](design.md#4-mutation-operators),
[§7](design.md#7-invalid-and-equivalent-mutants).

## Stage 2 — Record mode

**Issue.** [#6](https://github.com/pedrobtz/duckmut/issues/6), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** One run of a suite lists every mutation point its tests reach, and
which tests reach it.

**Work.**

- The hook of design §6, on only when asked for, and removed afterwards.
- Recording in the test body only. A view that a body's query reads is
  recorded, wherever it was created.
- Queries that cannot be mutated are counted and reported with the reason: not
  a `SELECT`, a `SELECT` DuckDB will not serialise such as `PIVOT`, built with
  relation methods, or run in a fixture.
- Mutant names from the normalised query and the node's path.

**Tests.** With pytest's `pytester`, in `tests/test_record.py`:

- Without the option, DuckDB's methods are the original objects; with it, they
  are again after the run.
- Each way to run a query (`execute`, `sql`, `query`, `executemany`, a cursor,
  the module's own functions, `from duckdb import connect`): recorded once,
  with the results of the same suite without the plugin.
- A query that reads a Python variable gives the same rows as without the
  plugin.
- A fixture's queries are not recorded; a view it creates is, for exactly the
  tests that read it, also through another view.
- Each kind of query that cannot be mutated is in the report, with its reason.
- Names are the same in two processes.

**Exit criteria.** The tests above pass, and the public project of Stage 0
records with all 50 of its tests passing.

**Design.** [§5](design.md#5-two-places-to-mutate) Layer A,
[§6](design.md#6-the-run).

## Stage 3 — Mutate and report

**Issue.** [#7](https://github.com/pedrobtz/duckmut/issues/7), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** One command scores a pytest suite and lists the survivors.

**Work.**

- For each mutant, rerun only the tests recorded for it, with the query
  replaced as it runs, and a changed view written into the queries that read it.
- Tests that do not pass twice in a row with nothing mutated are left out, and
  named.
- Verdicts: killed, query error, timeout, survived; invalid and trivially
  equivalent mutants are dropped first.
- Names that do not change with pytest's temporary folder. Stage 2 found that a
  view over a file in it gets new names on each run.
- Lines for views: DuckDB keeps a view's text on one line, so the line comes
  from the `CREATE VIEW` the suite ran, or is left out.
- The report: survivors by query or view, each with its line, the change and the
  tests that reached it. An option sets the exit status from the score.

**Tests.** With `pytester`, in `tests/test_mutate.py`:

- A planted weak suite reports exactly its known survivors, a strong one none.
- Each mutant reruns exactly the tests recorded for it.
- Failure, query error and timeout are reported apart.
- A mutant leaves nothing behind: after it, the original query and view give
  the original rows.
- A test that fails on its second run is named and left out.
- A view over a file in `tmp_path` has the same mutant names in two runs.
- A view's survivor names the line of its `CREATE VIEW`, also from a `.sql` file
  the suite read.

**Exit criteria.** The tests above pass. On Stage 0's public project, every
mutant that both make gets the verdict recorded in Stage 0, or the difference
is explained in the pull request.

**Design.** [§6](design.md#6-the-run),
[§7](design.md#7-invalid-and-equivalent-mutants).

## Stage 4 — Remaining operators

**Issue.** [#8](https://github.com/pedrobtz/duckmut/issues/8), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** The v0.1.0 operator set is complete, and its noise is measured on
code it was not written against.

**Work.** The window operators, and constant ± 1 from the Identifier family.
Replacing a column by another needs types, so it waits. `INNER` to `LEFT` gets
the foreign-key rule that `LEFT` to `INNER` has. The equivalence check also works
for queries and views that read CSV or Parquet files. Then a fresh sample of
50 survivors, from a project Stage 0 did not use, labelled as before.

**Tests.**

- Each operator: as in Stage 1.
- Files: the known-equivalent and known-different pairs of Stage 0, over a CSV
  and a Parquet file, in `tests/test_filters.py`.
- SQLMutation's published examples: our mutants contain theirs, for the
  families adopted, in `tests/test_sqlmutation.py`.

**Exit criteria.** The tests above pass. In the fresh sample fewer than one in
four is equivalent, or the operators at fault are off by default. The
maintainer checks the labels.

**Design.** [§4](design.md#4-mutation-operators).

## Stage 5 — Parallel runs

**Issue.** [#9](https://github.com/pedrobtz/duckmut/issues/9), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** `pytest-xdist` makes a run faster and changes nothing else.

**Work.** Share the mutants among workers, and join their results.

**Tests.** The same mutants and verdicts with no worker, one and four, in
`tests/test_xdist.py`. A worker that dies leaves its mutant reported as not
judged, never as survived.

**Exit criteria.** The tests above pass, and the pull request gives the time
for the public project with one worker and with four.

**Design.** [§6](design.md#6-the-run).

## Stage 6 — Full CI

**Issue.** [#10](https://github.com/pedrobtz/duckmut/issues/10), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `full`.

**Goal.** The plugin is green on everything it claims to support.

**Work.** `quick` runs on each pull request. `full` runs on `main`, weekly, by dispatch
and on a pull request with the label `full-ci`, with one job each for macOS and Windows.
No features. Fix what the full matrix finds. Take ten faults from
the history of tested projects and check that each has a matching mutant.

**Tests.** The seeded faults are the oracle for the operator set.

**Exit criteria.** `full` is green on `main`. Each seeded fault has a mutant
or a filed issue.

**Design.** [§10](design.md#10-testing-duckmut-itself).

## Stage 7 — v0.1.0 readiness

**Issue.** [#11](https://github.com/pedrobtz/duckmut/issues/11), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `full`.

**Goal.** The plugin could be released as it stands.

**Work.** User documentation, including what is not mutated; the changelog;
version 0.1.0; a PyPI release workflow, and a TestPyPI upload once the
maintainer has set up the account.

**Tests.** The README's commands, run in a clean environment, print what it
shows.

**Exit criteria.** `full` is green on the merge commit, and the TestPyPI
package installs and runs.

**Design.** [§15](design.md#15-repositories-and-the-contract-between-them).

## Stage 8 — Review

**Issue.** [#12](https://github.com/pedrobtz/duckmut/issues/12), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `full`.

**Goal.** The release candidate has been reviewed as a whole.

**Work.** A critical review of code, tests and documentation. Its blocking and
required findings become sub-issues.

**Tests.** Each bug fixed gets a test that failed before the fix.

**Exit criteria.** Every blocking and required finding is closed and `full` is
green on `main`.

## Stage 9 — Queries in fixtures

**Issue.** [#43](https://github.com/pedrobtz/duckmut/issues/43), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** A query that a fixture runs, and whose result a test checks, is judged.

**Work.** Change a `SELECT` that runs in a fixture or `setUp`, and attribute it to the tests that use the fixture. Queries that create or load tables stay as they are.

**Tests.** In `tests/test_mutate.py` and `tests/test_xdist.py`: fixtures of each scope, fixtures that use others, `autouse`, `setUp` and `setUpClass`; a strong test kills and a weak one does not; a query that a fixture runs only to prepare data is not a false kill.

**Exit criteria.** The tests above pass. On the two public projects the verdicts of all mutants that existed before are the same.

**Design.** [§6](design.md#6-the-run).

## Stage 10 — Accepted survivors and changed code

**Issue.** [#44](https://github.com/pedrobtz/duckmut/issues/44), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** A second run shows only what is new, and a pull request is judged by what it changed.

**Work.** A file of accepted survivors, written on request and read by each run. `--duckmut-since REF` judges only what changed since a commit.

**Tests.** An accepted change is not run, is counted apart and leaves the score; an entry whose query changed is reported as out of date. For `--duckmut-since`: a changed `.sql` file, helper module, test and fixture, a file that git does not know, and a wrong `REF`.

**Exit criteria.** The tests above pass, also with `pytest-xdist` and on Windows.

**Design.** [§6](design.md#6-the-run).

## Stage 11 — Columns and text

**Issue.** [#45](https://github.com/pedrobtz/duckmut/issues/45), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** duckmut imitates a wrong column and a wrong text.

**Work.** Three operators: a column for another of the same type and table, a text constant for another, and `ASC` for `DESC` and back. Rules for when they cannot matter. An option that turns on an operator that is off by default.

**Tests.** Each operator on hand-written queries in `tests/test_operators.py`, and random data for each rule. `tests/test_faults.py` shows what changes for the ten faults.

**Exit criteria.** Up to 25 survivors of each operator from the public projects are labelled. Each is on by default only if fewer than one in four is equivalent and at least one in three shows a hole.

**Design.** [§4](design.md#4-mutation-operators).

## Stage 12 — Queries written in tests

**Issue.** [#49](https://github.com/pedrobtz/duckmut/issues/49), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `quick`.

**Goal.** The report and the score are about the project's SQL, not about the queries that tests use to check it.

**Work.** Leave out a query whose text is written only in a test file or `conftest.py`, also as an f-string. Count these in the report. `--duckmut-test-queries` judges them too. In doubt a query is judged.

**Tests.** In `tests/test_choice.py`: a literal, an f-string and a text passed through a helper; a text that is also in a project file or in a `.sql` file is judged, and so is one of unknown origin; the option; a suite with nothing else says why nothing was judged.

**Exit criteria.** The tests above pass, also with `pytest-xdist` and on Windows. On sydney-bus-reliability exactly the queries in its test files are left out, and the verdicts of the others are the same.

**Design.** [§6](design.md#6-the-run).

## Stage 13 — Second review

**Issue.** [#46](https://github.com/pedrobtz/duckmut/issues/46), sub-issue of
[v0.1.0](https://github.com/pedrobtz/duckmut/issues/1).

**CI.** `full`.

**Goal.** The code added since the first review has been reviewed.

**Work.** A critical review of Stages 9 to 12 for wrong verdicts, tests and documentation, as in Stage 8. Then the TestPyPI upload that Stage 7 waits for.

**Tests.** Each bug fixed gets a test that failed before the fix.

**Exit criteria.** Every blocking and required finding is closed, `full` is green on `main`, and the TestPyPI package installs and runs. Publishing to PyPI follows, when the maintainer says so.

**Design.** [§10](design.md#10-testing-duckmut-itself).

## After 0.1.0

- [§8](design.md#8-later-data-that-kills), data that kills: the next product.
  Its target is to kill at least half of Stage 0's non-equivalent survivors.
- [§5](design.md#5-two-places-to-mutate) Layer B, the C++ extension: only if
  queries the plugin cannot see turn out to matter. Record mode counts them.
  Its stages are in this file's
  [last version before the change](https://github.com/pedrobtz/duckmut/blob/f9d325279acb292d8f4bf5462106f9cf6669d368/.agents/roadmap.md).
- [§9](design.md#9-other-drivers), the `testthat`, dbt and SQL drivers.
- [§2](design.md#2-scope), the kill matrix and mutating `INSERT`, `CREATE
  TABLE AS` and `MERGE`: not needed to score query tests.
- [§11](design.md#11-roadmap), operators for the real faults that Stage 6 missed or
  caught weakly: [#23](https://github.com/pedrobtz/duckmut/issues/23) is built
  ([PR 33](https://github.com/pedrobtz/py-duckmut/pull/33), 2026-12-30), and so is
  [#24](https://github.com/pedrobtz/duckmut/issues/24)
  ([PR 34](https://github.com/pedrobtz/py-duckmut/pull/34), 2026-12-30), and
  [#25](https://github.com/pedrobtz/duckmut/issues/25)
  ([PR 35](https://github.com/pedrobtz/py-duckmut/pull/35), 2026-12-30).
  [#26](https://github.com/pedrobtz/duckmut/issues/26) is out of scope (design §2), and
  [#27](https://github.com/pedrobtz/duckmut/issues/27) is built
  ([PR 36](https://github.com/pedrobtz/py-duckmut/pull/36), 2026-12-30), so none is left.
  They are in [0.2.0](https://pypi.org/project/pytest-duckmut/0.2.0/), on PyPI since 2026-12-30.

## Blocking open questions

All are in [§13](design.md#13-open-questions-for-the-owner).

- None blocks a stage. Question 8 was answered on 2026-12-29: DuckDB 2.x only, with
  Python 3.11 or newer.
- Question 7 is about the extension, and waits with it.
- Questions 5 and 6 block nothing in v0.1.0.
