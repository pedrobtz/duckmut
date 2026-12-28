# CLAUDE.md

<!-- markdownlint-disable-next-line MD013 -->
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`duckmut` is a planned DuckDB extension in C++ that applies one mutation at a
time to a query's logical plan, so that a test suite can be scored by the
mutants it fails to notice. All mutation logic belongs here; test drivers
live elsewhere. The first driver is the pytest plugin in
[`py-duckmut`](https://github.com/pedrobtz/py-duckmut).

[`.agents/design.md`](.agents/design.md) is the specification for both
repositories and outranks this file. A decision changes the design, with a
dated one-line reason. [`.agents/roadmap.md`](.agents/roadmap.md) owns the
order of work for both repositories.

This is not an R package. The portfolio's shared R rules and `r-actions`
workflows do not apply, so the r-skills marker is left out on purpose.

## Current state

Created 2026-12-28; design only, no code. Stage 0, a Python script in
`py-duckmut`, passed the same day (design §11). **Write no C++ here until the
maintainer has answered question 3 of design §13**, C++ or Python. If it is
C++, Stage 1 brings in DuckDB's extension template, with DuckDB as a submodule,
and CI.

The open questions in design §13 are the maintainer's to answer.

## Commands

None yet. The extension template brings the build in Stage 1.

## Architecture

To be written as stages land; see design §5 (where mutation happens) and
§6 (the run).

## Invariants that are easy to break

Fixed by the design, before any code:

- **Off means off.** With `duckmut_mode = 'off'`, plans are byte-identical
  to plans without the extension (§10).
- **Mutant names are stable** across the record run, the mutate run and
  separate processes. Otherwise `pytest-xdist` and reruns judge the wrong
  mutant (§6).
- **The contract in §15 is the only public surface**: the `duckmut_*`
  settings, the mutation-points table and `duckmut_contract()`. Removing a
  setting or column, or changing its meaning, increases the contract version;
  adding one does not.

## Testing

None yet. Design §10 lists the required checks.
