# RFC 0094: `duckmut`, mutation testing for queries that run on DuckDB

Adopted from [RFC 0094](https://github.com/pedrobtz/packages/blob/c1497b1da2c13902e50ea6e7f159a3ba68669db3/rfcs/not-started/0094-duckmut-mutation-testing-for-duckdb-queries.md)
on 2026-12-28. This file is the single source of truth for the design of
both `duckmut` and `pytest-duckmut`. Both repositories were created that
day, ahead of the order in §11 and §15.

**Decided by the maintainer on 2026-12-28, after Stage 0 passed:** v0.1.0 is a
Python plugin on Layer A (§5), because Stage 0 found real holes in two real
projects from the SQL text alone; and it scores existing tests before anything
generates data, because generating data needs the list of survivors. Where a
section describes the extension, it describes what may come later.

- **Status:** Proposed, and conditional. New packages are paused since
  27 December 2026 ([triage](https://github.com/pedrobtz/packages/blob/main/rfcs/triage-2026-12-26.md)), so this RFC starts
  nothing. No repository is created and no C++ is written unless Stage 0
  of §11 passes. Each question in §13 is the maintainer's.
- **Date:** 2026-12-28.
- **Packages:** `duckmut`, a DuckDB extension in C++, and
  `pytest-duckmut`, a pytest plugin that drives it. Neither exists: on
  2026-12-28 PyPI returned 404 for both names, and the DuckDB community
  extension registry has no `duckmut` entry. The name is a working name
  (§14). Outside the `zu*` family: it has no R package in v0.1.0. Two
  repositories, created at different stages (§15).
- **Source:** a web survey of 2026-12-28 of mutation testing and
  property-based testing in R, Python, SQL and Spark (Appendix A). Papers
  were read as abstracts and search excerpts, not in full. DuckDB's hooks
  were read from its documentation and from third-party descriptions, not
  from its source. Nothing was built and no query was mutated.
- **Related:** RFC 0066 (`zusql`, parked) parses DuckDB's dialect and
  could host the Stage 0 prototype for R. RFC 0036 and 0074 (`zutable`)
  build query plans that the same operators could mutate. `zufuzz` is the
  coverage-guided fuzzer for R packages; `dazdiff` compares two tables
  value by value, which is the comparison §6 needs. `zusmt` and `zusat`
  could later decide equivalence (§7). RFC 0081 (`zulake`) and RFC 0070
  (`zuspark`) are where the queries under test live.

## 1. What duckmut is

> **It changes one thing in a query at a time, a join type, a comparison,
> a `DISTINCT`, and reports which changes no test noticed.**

The tests are not mutated. They run unchanged, once per mutant, against a
query that DuckDB has altered inside the engine. A mutant that no test
fails on is a hole: either the test data cannot tell the two queries
apart, or the assertion does not look at what changed.

It measures tests of SQL. It does not test DuckDB.

## 2. Scope

**In v0.1.0:**

- `SELECT` queries, including CTEs, subqueries, joins, grouping,
  aggregates, set operations and window functions.
- Mutation of the query as the test runs it, with no change to the project's
  SQL files or to the test code. (Until 2026-12-28: inside the engine.)
- A pytest plugin: one command, a list of survivors with a SQL diff.
- A map from each test to the mutation points it reaches, so that a
  mutant reruns only the tests that can kill it.
- Detection of invalid mutants (the binder rejects them) and of trivially
  equivalent mutants (the optimised plans are identical).

**Later, when asked:**

- Generated data that kills survivors, shrunk to a few rows (§8).
- A kill matrix of test × mutant, with redundant tests and properties.
- Drivers for `testthat` and for dbt unit tests (§9).
- `INSERT ... SELECT`, `CREATE TABLE AS`, `MERGE`.

**Never:**

- Mutating Python, R or dbt Jinja. `mutmut`, `cosmic-ray`, `muttest` and
  `mutator` do that.
- Other engines. A query meant for Snowflake or Spark is mutated as
  DuckDB understands it, and nothing more is claimed.
- Finding bugs in DuckDB. SQLancer and the `sqlsmith` extension do that.
- Proving a query correct.
- Adding a condition to a query (decided 2026-12-30, issue #26). It would have to be made up,
  and most made-up conditions say nothing about the tests. So the fault of Stage 6 with a
  condition too many stays a miss.

## 3. Position

| | Mutates | Where | Maintained | Runs the tests |
| --- | --- | --- | --- | --- |
| SQLMutation (Oviedo, 2006) | SQL text | web service | yes, as TdRules | no |
| X-Data (IIT Bombay) | SQL, and generates killing data | research code | unclear | n/a |
| TRANSMUT-Spark | Spark RDD programs | Scala tool | research | yes |
| Mutant Swarm (added 2026-12-28) | Hive SQL text | Java library on HiveRunner | last push May 2021 | yes |
| `mutmut`, `cosmic-ray` | Python syntax | PyPI | yes | yes |
| `muttest`, `mutator` | R syntax | CRAN | yes | yes |
| `sqlsmith` (DuckDB core) | nothing: generates random queries | extension | yes | no |
| `duckmut` | the query plan | DuckDB extension | — | yes |

The survey found no tool that mutates relational operations in pandas,
polars or dplyr code, and no DuckDB extension that mutates user queries.
Generic mutation tools flip a `>` inside a filter but never touch
`how="left"` or `na.rm = TRUE`. That is the gap.

The engine-side design is what makes one tool cover several front ends.
SQL strings, views, dbt models, `dbplyr` pipelines and Python relations
all become a DuckDB plan before they run.

**Tools found on 2026-12-29**, all from 2026. The search of 2026-12-28 had missed them.

- [pysqlmut](https://github.com/pmayd/pysqlmut) is the closest: it changes `.sql` files
  with sqlglot and reruns pytest, also on DuckDB. It sees files that fixtures read,
  accepts survivors, and changes columns and text. It does not see SQL in Python code.
- [dbt-saboteur](https://github.com/johnmikel/dbt-saboteur) does this for dbt models, can
  take only what changed since a commit, and has a language model write missing tests.
- [pgmutate](https://github.com/SequencyLabs/pgmutate) changes SQL strings given to
  `psycopg`, and PostgreSQL views and functions.

What duckmut has that they lack: DuckDB's own parser and plans, so that few mutants are
invalid and many equivalent ones are left out; SQL wherever it is written; and, later,
data that kills (§8), which none of them offers.

## 4. Mutation operators

Two published catalogues are the starting point, and Stage 0 decides
which operators survive.

**From SQLMutation** (Tuya, Suárez-Cabal and de la Riva, 2007), four
families for `SELECT`:

| Family | Changes | Examples |
| --- | --- | --- |
| Clause | the shape of the query | `INNER` ↔ `LEFT` ↔ `RIGHT` ↔ `FULL`; add or drop `DISTINCT`; `SUM` ↔ `AVG`, `MIN` ↔ `MAX`, `COUNT(x)` ↔ `COUNT(*)`; `UNION` ↔ `UNION ALL` ↔ `INTERSECT` ↔ `EXCEPT`; drop a `GROUP BY` column; reverse an `ORDER BY` |
| Operator | an expression | `>` ↔ `>=` ↔ `=`; `AND` ↔ `OR`; `+` ↔ `-`; `BETWEEN` bounds; `LIKE` wildcards |
| NULL | three-valued logic | `IS NULL` ↔ `IS NOT NULL`; treat `NULL` as a value in a predicate; drop a `COALESCE` |
| Identifier | what is referred to | a column for another of the same type; a constant ± 1; a parameter for a constant |

**From TRANSMUT-Spark** (de Souza Neto et al., 2022), which defines 15
operators in two groups, on the data flow and on transformations. The
ones that carry over to a relational plan: delete a filter, negate a
filter, delete or swap two adjacent unary operators, swap the inputs of
a non-commutative binary operator, insert or delete a distinct.

Its results, read on 2026-12-28 from the arXiv version, Table VI, eight
programs, before its reduction rules: 45 of 228 mutants were equivalent, 25
of those from inserting a distinct (25 of 49). Join replacement gave few
mutants (3 of 6 equivalent), but the rest were among the hardest to kill.
Three of its reduction rules are adopted, since they carry over:

- no filter negation where the filter is also deleted: tests that kill the
  deletion always killed the negation;
- no `ORDER BY` reversal where the `ORDER BY` is also deleted, for the same
  reason;
- no `DISTINCT` inserted directly after grouping or aggregation.

**Added here**, because DuckDB queries use them and neither catalogue
covers them: window frame bounds (`ROWS` ↔ `RANGE`, a bound ± 1),
`PARTITION BY` column dropped, `lag` ↔ `lead`, `QUALIFY` removed,
`ASOF` join inequality, `rank` ↔ `dense_rank` ↔ `row_number`.

**Built in Stage 4** (2026-12-29), with these choices:

- `rank` ↔ `dense_rank` ↔ `row_number` and `ROWS` ↔ `RANGE` are off by default.
  They matter only where rows tie, and on Stage 0's public project no test
  noticed any of the 9. Stage 4's sample project added two `ROWS` ↔ `RANGE`,
  not noticed either, and no ranking function. That is still little evidence.
- `NULL` as a value in a predicate is off by default (2026-12-29): no test has
  noticed one in any project, and of 11 labelled none was a hole.
- A constant changes by one in one direction only, the one that a changed
  comparison does not already cover. Integers only: dates and decimals wait.
- `ASOF ... USING` is not covered.

**A `GROUP BY` without aggregates** (decided 2026-12-30, issue #23) is dropped as a `DISTINCT`
is, and on by default as that is, because it is the same change and brings back a real fault
that Stage 6 missed. No sample project has one, so its noise is not measured.

**Both columns of a join** (decided 2026-12-30, issue #24) change to two others of one type with
like names, on by default, because this brings back a real fault that Stage 6 missed. Only
where the `=` is the whole `ON`: tried on every `=`, 27 of 122 survived in two public projects,
all of them real holes, but at each the dropped condition had survived too. With that limit the
two projects have one such join, and its tests notice the change, so the noise is not measured.

**The first or last day of a range** (decided 2026-12-30, issue #25) moves by one, on by
default, because this brings back a real fault that Stage 6 missed: `< 3 January` becomes
`<= 2 January` for a timestamp. Only a day that is written in the query; the project with the
fault passes it as a parameter. The two sample projects have one such day in their own
queries, and its tests notice the change, so the noise is not measured.

**An alternative of an `OR`, and `count(*)` to `count(x)`** (decided 2026-12-30, issue #27).
Each makes a real fault exactly that Stage 6 caught only weakly. Dropping an alternative is on
by default: the two sample projects have 36, their tests notice 31, and the other 5 are real
holes, though at 4 of them older changes in the same `OR` survive too. Counting a column is off
by default: 38 of 39 survive, because the columns are almost never NULL.

**Columns and text** (decided 2026-12-29, Stage 11). A column for another of the same type
in the same table, and a text constant for another. Other tools have both, and Stage 6
missed a join on the wrong column. They may be noisy, so each is on by default only if
it passes Stage 4's gate on a sample. `ASC` for `DESC` and back was added on the same day and
terms: on a public project another tool found seven lines with it where duckmut had no
survivor.

**Stage 11's sample** (2026-12-29): 75 survivors from two public projects, and the maintainer
accepted the labels. A column (22 holes of 25, 1 equivalent) and a text (23 of 25, 2
equivalent) are on by default. The direction of a key had 6 holes of 25, so it was split:
in a window or an ordered aggregate it is on (5 holes of 8), and for the `ORDER BY` of a query
it is off (1 of 17). That split was made after the labels were known, and its 8 are from one
project.

Each operator has a name, a plan-node type it applies to, and a rule
that says when it cannot change the result. `ORDER BY` reversal under a
`LIMIT`-free subquery is one such rule; applying it there only produces
equivalent mutants.

## 5. Two places to mutate

**Layer A, the parsed query.** DuckDB's `json_serialize_sql` turns a
`SELECT` into a JSON tree and `json_deserialize_sql` turns a tree back
into SQL. A mutant is one edited node. This needs no extension and no
C++, which is why Stage 0 uses it. Its limits: `SELECT` only, and the
tree is unbound, so column types and nullability must be read from the
catalog. It also sees only the queries whose text the driver can get at.
This is the v0.1.0 design (decided 2026-12-28).

Probed on 2026-12-28 with DuckDB 2.0.1:

- `DuckDBPyConnection` accepts replaced methods, so the driver can wrap
  `execute`, `sql`, `query` and `executemany` on the class itself. Cursors
  are covered, and tests keep the real connection type. The module's own
  functions need wrapping too.
- Steps added with relation methods, such as `.filter('a > 0')`, never pass
  through a wrapped call. They are not mutated, and are reported as such.
- A wrapper adds a Python frame, which hides the caller's variables from
  DuckDB (`SELECT * FROM df`). `python_scan_all_frames = true` restores them;
  Stage 2 instead calls DuckDB from a line that has the caller's variables, so
  no setting changes.
- A temporary view of the same name takes the place of a view, also for
  `main.v` and for views that read it. Dropping it restores the original.
  A view can thus be mutated without changing the user's database.
  **Not used** (Stage 3, 2026-12-28): a relation runs its query each time it is
  read, so one read after the view was dropped gave the original's rows, a false
  "survived". The changed view is written into the query that reads it instead.
- `json_serialize_sql` keeps parameters (`?` comes back as `$1`), and refuses
  `CREATE VIEW`, `CREATE TABLE AS`, `INSERT` and `PIVOT`.

**Layer B, the logical plan.** An optimizer extension's pre-optimise
hook receives the bound logical plan before DuckDB's own optimisers and
may change it in place. The extension applies exactly one mutation,
chosen by a setting:

```sql
LOAD duckmut;
SET duckmut_mode = 'mutate';
SET duckmut_mutant = 'a41f:17';
```

The query text never changes, so every front end is covered at once.
Types are known, so identifier replacement can stay type-correct. This
was the v0.1.0 design until 2026-12-28; it now waits until queries that
Layer A cannot see turn out to matter.

Layer B's cost is the report. A plan node is not SQL, and a survivor
must be shown as a change the author recognises. The plan keeps each
expression's position in the original query text, which gives the line;
for the description, the operator's own name and the two operand texts
are enough ("`LEFT JOIN` → `INNER JOIN` at orders.sql:14"). The
community extension LPTS rebuilds SQL from a plan and shows it can be
done in full if that proves too thin.

Layer B needs DuckDB's C++ extension API. The stable C API covers
scalar and table functions only, so Rust, Go or C alone cannot reach
the plan.

## 6. The run

Written for the extension. In v0.1.0 (decided 2026-12-28) the steps are the
same, but the driver does the extension's part: it wraps DuckDB's methods
instead of loading anything, keeps the mutation points itself, and swaps the
query or view instead of setting `duckmut_mutant`.

1. **Hook.** The driver makes every DuckDB connection opened by the
   tests load the extension. In pytest that is a wrapper around
   `duckdb.connect`.
2. **Record.** The suite runs once, unmutated, with
   `duckmut_mode = 'record'`. For each query, the extension lists its
   mutation points and writes them to a table with the current test's
   name, which the driver sets before each test.
3. **Mutate.** For each mutation point, the driver sets
   `duckmut_mutant` and reruns only the tests recorded against that
   point.
4. **Judge.** A failing test kills the mutant. A query error also kills
   it, but is reported apart, because it says little about the
   assertions. A timeout is a third outcome.
5. **Report.** Survivors, grouped by file, each with its location, the
   change, and the tests that reached it.

**Mutant identity.** A mutant is named by a hash of the normalised
query and the path of the node in the plan. It must be the same in the
record run and in the mutate run, and across processes for
`pytest-xdist`. Queries built with different text on each run get
different hashes; the driver can tag those by call site instead.

**Scope of mutation.** Fixture queries that create and load tables must
not be mutated. The driver turns mutation on for the test body only,
using pytest's setup, call and teardown phases, and takes an include
pattern for SQL files or schemas. A view that a test body reads is mutated
wherever it was created (added 2026-12-28): both real projects of Stage 0
keep the SQL under test in views or models, not in the test.

**Queries in fixtures** (decided 2026-12-29, Stage 9). Many suites run the query in a
fixture and only check its rows in the test, and those got no verdict at all. So a `SELECT`
that a fixture or `setUp` runs is mutated too, and belongs to the tests that use
the fixture. What creates or loads tables is still left alone. A mutant that makes
the fixture itself fail counts like one that fails the test.

**Accepted survivors** (decided 2026-12-29, Stage 10). A file in the project names the
survivors that somebody has read and accepted. They are not run again, are
counted apart and leave the score. A mutant's name changes with its query, so a changed
query is judged again, and the report names entries that no longer fit.

**Only what changed** (decided 2026-12-29, Stage 10). `--duckmut-since REF` judges a
query or view if git shows a change in its `.sql` file, in a test that reads it, or in
a project file whose code ran it. In doubt it is judged.

**Queries written in tests** (decided 2026-12-29, Stage 12). A test often reads a view with
a query of its own, such as `SELECT total FROM sales WHERE id = 1`. Changing that query says
little about the project's SQL, and on a public project a quarter of the survivors, 134 of
546, were such changes. So a query whose text is written only in a test file or a
`conftest.py` is left out unless an option asks for it, and the report counts them. In doubt
it is judged.

**One DuckDB thread** while tests are judged (added 2026-12-28). With several,
rows without an `ORDER BY` come in any order: 34 of 866 verdicts on Stage 0's
public project depended on it, and some changed from run to run. With one, two
full runs agreed on all 866. The suite's own run keeps its setting.

**Parallel runs** with `pytest-xdist` (added 2026-12-29). Each worker runs its
share of the suite and sends what it recorded. The controller joins that and lists
the mutants once, so that names cannot differ. Every worker runs the tests once
more with nothing changed, and one that fails in any worker is left out in all.
Then each takes some mutants of one query or view at a time, with the original run
before and after them.

- A worker that dies while judging leaves the mutant it was trying as not judged;
  another worker does the rest. If it dies in the suite's own run, nothing is said
  to survive, because its tests might have noticed.
- The same test can run in two workers at once, also with xdist's groups. A DuckDB
  file that another process has open is therefore never a verdict. Other clashes,
  such as on a fixed path or a shared server, can look like a kill; the README says
  so. Keeping xdist's groups while judging would avoid it, at a cost in speed.

**Comparing results** is the test's job in v0.1.0. Where duckmut
compares results itself (§8), it compares multisets unless the query
ends in `ORDER BY`, and floating-point aggregates within a tolerance.
`dazdiff` already implements that comparison.

**Cost.** DuckDB is in-process, so changing mutant is one `SET`, with no
restart. The record run bounds the work at the sum, over mutants, of the
tests that reach them, not mutants × suite.

## 7. Invalid and equivalent mutants

- **Invalid.** A mutant the binder rejects is discarded before any test
  runs. Layer B produces few, since it edits a bound plan.
- **Trivially equivalent.** If the optimised plan of the mutant equals
  the optimised plan of the original, the mutant cannot be killed and is
  dropped. This is the compiler-equivalence trick from mutation testing
  of C, applied to a query optimiser. DuckDB's newer documentation lists
  `json_serialize_plan` with an `optimize` argument, which would expose
  the plans for this check. Tried on 2026-12-28 with DuckDB 1.4.0 and
  2.0.1: it works, but **the optimised plan depends on the data**. When
  every `c` in the table is above 1 (or, on 2.0.1, the table is empty),
  `c > 1` and `c >= 1` get the same plan, so the check would drop the
  very mutants that expose weak test data. With
  `disabled_optimizers = 'statistics_propagation'` they differ in every
  case tried, and `c > 1` and `1 < c` still match. The check must run
  with that optimiser off; whether others depend on data is open.
- **Files.** DuckDB cannot write the plan of a query that reads a CSV or
  Parquet file, so the check above finds nothing there, and equivalent mutants
  show as survivors: 11 on Stage 0's public project (Stage 3, 2026-12-28).
  Since Stage 4 (2026-12-29) the plans are compared with an empty table in
  place of each file, which finds all 11. Where the stand-in could mean
  something else, no mutant is dropped.
- **Equivalent under the schema.** `LEFT` → `INNER` is equivalent when a
  foreign key and `NOT NULL` guarantee a match. The operator rules of §4
  read declared constraints and skip these.
- **The rest** stay as survivors and are the user's to read. Bounded
  equivalence checkers such as VeriEQL, or `zusmt`, could later decide
  some of them. Out of scope for v0.1.0.

## 8. Later: data that kills

Many DuckDB users have few or no query tests, so scoring their tests
tells them little. The second product is to make the test data.

For each survivor, generate small tables from the schema (types, keys,
`CHECK`, `NOT NULL`), biased toward what distinguishes mutants: NULLs
in join keys and aggregated columns, duplicate keys, empty groups, ties
in orderings, boundary values of every constant in the query. Run the
original and the mutant on them and compare. A difference is a killing
dataset; shrink it by deleting rows and simplifying values while the
difference holds. The result is a fixture of a few rows that the user
pastes into a test.

X-Data did this with a constraint solver. Random generation with
shrinking is the cheaper bet in-process, and a solver stays available
as a fallback through `zusmt`. Failing to kill after a large budget is
also evidence, though not proof, that the mutant is equivalent.

This is where property-based testing joins mutation testing: the
property is "original and mutant differ", the generator is driven by
the schema, and the shrinker makes the counterexample readable.

## 9. Other drivers

The mutation logic is in the engine; a driver is a loop.

- **`testthat`.** An R driver would wrap `DBI::dbConnect(duckdb())` the
  same way. It would be a `zu*` package depending only on base R, and
  talk to the extension through SQL.
- **dbt unit tests.** Declarative fixtures and expected rows make them
  the easiest target after pytest: run `dbt test --select
  test_type:unit` once per mutant.
- **A plain SQL driver.** `CALL duckmut_run('tests/*.sql')` for suites
  written as SQL files that return zero rows on success.

## 10. Testing duckmut itself

- **Operators.** For each operator, a hand-written query and a table on
  which the mutant must differ, and one on which the operator's own rule
  says it must not be applied.
- **Identity.** The same suite, run twice and under `pytest-xdist`,
  yields the same mutant names and the same verdicts.
- **No mutation when off.** With `duckmut_mode = 'off'`, the plans of a
  query corpus (TPC-H, TPC-DS, DuckDB's own tests) are byte-identical to
  plans without the extension.
- **Oracle from SQLMutation.** For queries in its published examples,
  the set of mutants should contain theirs, for the families adopted.
- **Seeded faults.** Take a tested project, inject by hand the faults
  from its own bug history, and check that duckmut would have produced a
  mutant for each.
  Done on 2026-12-29 with ten faults from ten public projects; §11 has the result.

## 11. Roadmap

Moved to [roadmap.md](roadmap.md) on 2026-12-28, which owns the stages and
their exit criteria.

**Stage 0 passed on 2026-12-28**, by the maintainer's decision. Of 1956
mutants of three query sets, 1040 survived. 50 were read:

| Sets | Read | Real hole | Equivalent | Neither |
| --- | ---: | ---: | ---: | ---: |
| all three | 50 | 34 | 11 | 5 |
| without TPC-H | 33 | 20 | 8 | 5 |

The sample holds fewer of the common operators than the survivors do.
Weighted for that, and without TPC-H, about 47% are holes and 35%
equivalent. The two real projects are public ones; the second stands in
for the maintainer's own query set. Everything is in `py-duckmut`, under
`layer_a/results/`.

What it taught, for §4 and §7:

- Comparing optimised plans found 12 equivalent mutants of 1956. It
  cannot be the main filter; the operators' own rules have to be.
- `NULL` as a value in a predicate: all 233 survived, and all five read were
  equivalent. It must not be applied when both sides are known `NOT NULL`,
  nor where it only turns `NULL` into false inside a filter.
- Adding a `DISTINCT`: 113 of 115 survived; of five read, one was a hole.
- Dropping a `GROUP BY` key: all 39, in the two sets that had any, were
  invalid, because the key is also selected. The operator is left out
  until it has a form that binds.
- `UNION` to `UNION ALL` under an `EXCEPT` changes nothing.

Stage 1 turned these into rules (2026-12-28). Of the 1040 survivors, 184 are
refused as equivalent and 113 come from the two operators now off by default,
which leaves 743. Of the 11 labelled equivalent, 8 are gone. No mutant that a
test had killed is refused as equivalent. Leaving the two operators off costs
2 killed mutants and one labelled hole.

**Stage 4's sample** (2026-12-29): 50 survivors from `wowperf`, a public project
that Stage 0 did not use. The maintainer accepted the labels: 35 holes, 13
equivalent (26%), 2 neither. That missed the gate of fewer than one in four by
one, so `NULL` as a value in a predicate, 5 of the 13, is now off by default.
Without it 8 of 44 are equivalent (18%), counted on the same sample. Of those 8,
5 are join changes that the query alone shows to be equivalent, because a later
inner join or `WHERE` drops the added rows. A rule added the same day refuses 2 of
the 5. It keeps two because it asks for proof that no error can differ either:
DuckDB may cast text to a number for the added rows only, and only the caller knows
the types of a query's parameters. It keeps the third because another `SELECT` drops
the rows, and it looks at one. Everything is in
`py-duckmut`, under `layer_a/wowperf/`.

**Stage 6's ten faults** (2026-12-29): each is a query that a public project fixed
because it gave wrong rows. They were chosen by written rules before their mutants were
made, but by someone who knew the operators. For four, a default mutant is the fault
itself. For two, it gives the faulty rows only where the fault shows, so a test that does
not see the fault can still kill it. Four are missed, also with every operator on: a join
on another column of the same type, a join that repeats rows, a range that ends at its
last day's midnight, and a condition too many. Ten faults are too few to give a rate.
Everything is in `py-duckmut`, under `tests/faults/`.

## 12. Risks

- **Survivors are noise.** If most are equivalent, nobody reads the
  report. Stage 0 measures this first, and §7 is the mitigation.
- **DuckDB's C++ API moves.** It is tied to internals and changes
  between releases, so each DuckDB release costs maintenance. Supporting
  the current release and the LTS only limits it.
- **Python sees less than the engine.** Relation methods, and queries run by
  other libraries on their own connections, are missed (added 2026-12-28).
  Record mode counts what it can see and cannot mutate, which is the evidence
  for or against Layer B.
- **The hook may not suffice.** Applies to Layer B. It was not confirmed from source that
  the pre-optimise hook sees every query form that matters (prepared
  statements, relations built through the Python API, views expanded
  before or after). Stage 2 finds out.
- **Reports from a plan are hard to read.** See §5. If locations cannot
  be recovered well enough, Layer A remains for plain SQL files.
- **Dialect gap.** A team testing Snowflake SQL on DuckDB learns about
  its tests, not about Snowflake's semantics.
- **Few DuckDB users write query tests.** Then v0.1.0 has a small
  audience and §8 is the real product. Question 2 of §13.
- **It is not an R package.** It sits outside the portfolio's skills,
  CI and `zu*` rules, and needs its own.

## 13. Open questions for the owner

1. Does this start at all while new packages are paused, or wait as a
   written idea?
2. Which comes first after Stage 0: scoring existing tests (§6) or
   generating killing data (§8)? **Scoring** (2026-12-28).
3. Extension in C++ on the unstable API, or stay at Layer A in Python
   and accept SQL-text-only coverage? **Python** (2026-12-28).
4. Which query set of yours is the Stage 0 subject? **A public project
   instead** (2026-12-28).
5. Is an R driver in scope early, given `qak`, `zulake` and `zutable`?
6. Should the operator set also be offered for `zutable` plans, with
   duckmut's catalogue as a shared specification?
7. Community extension repository, or distribute unsigned at first?
8. Which DuckDB versions: current only, or current and LTS? **2.x only, with
   Python 3.11 or newer** (2026-12-29): 1.x lays out its parsed queries differently,
   so each operator and rule would need a second form and proof, and 2.x has no
   build for Python 3.10. The lower bound is 2.0.1 (2026-12-29): 2.0.0 gives no plan for
   some joins, which weakens the equivalence filter, and it cuts the comments off a
   script's statements, which loses a view's file.

## 14. Names

Checked on 2026-12-28: PyPI returned 404 for each, and the DuckDB
community extension registry has no entry of that name. CRAN and
crates.io were not checked.

| Name | Meaning | Note |
| --- | --- | --- |
| `duckmut` | DuckDB, mutation | says both; working name |
| `mutaduck` | the same, reversed | more playful, harder to search |
| `sqlmut` | SQL mutation | promises more engines than it covers |
| `dazmut` | in the `daz*` Python family | hides DuckDB; fits only if the Python driver is the product |

## 15. Repositories and the contract between them

Since 2026-12-28 this section applies to v0.1.0 only as far as it names the
repositories and `pytest-duckmut` on PyPI. The plugin holds the mutation logic,
and there is no contract until there is an extension.

Two repositories, because the two halves build, release and are
consumed differently:

| | `pedrobtz/duckmut` | `pedrobtz/py-duckmut` |
| --- | --- | --- |
| Holds | the extension, with all mutation logic | the pytest plugin, and the Layer A script |
| Built with | CMake, DuckDB's C++ extension template, DuckDB as a submodule | a Python build backend |
| Published as | `duckmut`, a community extension | `pytest-duckmut` on PyPI |
| Released | for every DuckDB release supported | when its own logic changes |
| Created at | Stage 1, only if Stage 0 passes | Stage 0 |

The community extension registry lists an extension by a repository and
a commit that builds with the template's CI, which a mixed repository
would complicate. A later `testthat` or dbt driver (§9) depends on the
extension and not on the Python code, which is the other reason to keep
the extension alone.

`py-duckmut` comes first because Stage 0 is a Python script, and that
script stays as the fallback for plain SQL files (§5). If Stage 0 fails,
no C++ repository exists to archive.

**The contract.** The driver and the extension share only this:

- the settings `duckmut_mode` (`off`, `record`, `mutate`),
  `duckmut_mutant` and `duckmut_test`, the name of the current test;
- the mutation-points table: its name and columns (mutant name, query
  hash, node path, operator, location, description, test);
- a scalar `duckmut_contract()` that returns the contract's version as
  an integer.

The contract has its own version, apart from either package's. It
increases when a setting or a column is removed or changes meaning, and
not when one is added. On load, a driver calls `duckmut_contract()` and
stops with a message naming both versions if it does not support the
one it finds. Nothing else in the extension is public.

**Loading.** In development, the driver loads an unsigned extension
built locally, from a path given by an option or an environment
variable, on a connection opened with unsigned extensions allowed. After
release it runs `INSTALL duckmut FROM community` and `LOAD duckmut`. The
plugin never downloads a binary itself.

**Testing across the two.** `py-duckmut`'s CI runs its suite against
the released extension on each supported DuckDB version, and `duckmut`'s
CI runs the plugin's suite against its own build, so that a change on
either side that breaks the contract fails before release.

## Appendix A. Sources

Read on 2026-12-28 as abstracts, documentation pages or search
excerpts. None was read in full.

**SQL and data-flow mutation.**

- Tuya, Suárez-Cabal, de la Riva. Mutating database queries.
  *Information and Software Technology* 49(4), 2007. Tool:
  <https://test4data.uniovi.es/sqlmutation>.
- de Souza Neto, Martins Moreira, Vargas-Solar, Musicante. TRANSMUT-Spark:
  transformation mutation for Apache Spark. 2022.
  <https://arxiv.org/abs/2108.02589>.
- Mutant Swarm, for Hive SQL: <https://github.com/HiveRunner/mutant-swarm>.
- Shah et al. Generating test data for killing SQL mutants: a
  constraint-based approach. ICDE 2011 (X-Data). Follow-up:
  <https://arxiv.org/abs/1411.6704>.
- He et al. VeriEQL: bounded equivalence verification for complex SQL
  queries with integrity constraints. 2024.
  <https://arxiv.org/abs/2403.03193>.

**DuckDB.**

- SQL to and from JSON, including `json_serialize_plan` in the preview
  documentation:
  <https://duckdb.org/docs/current/data/json/sql_to_and_from_json>.
- The `sqlsmith` extension:
  <https://duckdb.org/docs/current/core_extensions/sqlsmith>.
- Community extension development:
  <https://duckdb.org/community_extensions/development.html>.
- LPTS, SQL rebuilt from an optimised plan:
  <https://duckdb.org/community_extensions/extensions/lpts>.
- SQLancer++, testing engines with metamorphic oracles:
  <https://arxiv.org/abs/2503.21424>.

**Tests of SQL in practice.**

- dbt unit tests: <https://docs.getdbt.com/docs/build/unit-tests>.
- `pytest-duckdb`: <https://pypi.org/project/pytest-duckdb/>.
- SqlProof, property-based tests on PostgreSQL schemas (alpha):
  <https://pypi.org/project/sqlproof/>.

**Mutation and property-based testing together.**

- Braquehais, Runciman. FitSpec: refining property sets for functional
  testing. Haskell 2016.
  <https://eprints.whiterose.ac.uk/118200/1/FitSpec.pdf>.
- Bartocci et al. Property-based mutation testing. 2023.
  <https://arxiv.org/abs/2301.13615>.
- An empirical evaluation of property-based testing in Python. OOPSLA
  2025. <https://doi.org/10.1145/3764068>.
- `muttest`: <https://CRAN.R-project.org/package=muttest>. `mutator`:
  <https://CRAN.R-project.org/package=mutator>.
