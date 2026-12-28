# CLAUDE.md

<!-- markdownlint-disable-next-line MD013 -->
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repository holds the design and the roadmap of duckmut, mutation testing
for queries that run on DuckDB. The code is in
[`py-duckmut`](https://github.com/pedrobtz/py-duckmut), a pytest plugin. The
name is kept for a C++ DuckDB extension that may come later (design §5,
Layer B).

[`.agents/design.md`](.agents/design.md) is the specification for both
repositories and outranks this file. A decision changes the design, with a
dated one-line reason. [`.agents/roadmap.md`](.agents/roadmap.md) owns the
order of work for both repositories.

This is not an R package. The portfolio's shared R rules and `r-actions`
workflows do not apply, so the r-skills marker is left out on purpose.

## Current state

No code here, and none planned for v0.1.0. On 2026-12-28 the maintainer chose
the Python plugin first and scoring before data generation (design §13).
**Write no C++ here until the maintainer asks for the extension.** Stages are
tracked in this repository's issues, under `v0.1.0`; their code lands in
`py-duckmut`.

The open questions in design §13 are the maintainer's to answer.

## Invariants for the extension, if it is written

- **Off means off.** With `duckmut_mode = 'off'`, plans are byte-identical
  to plans without the extension (§10).
- **Mutant names are stable** across the record run, the mutate run and
  separate processes (§6). The plugin already has to keep this one.
- **The contract in §15 is the only public surface.** Removing a setting or
  column, or changing its meaning, increases the contract version; adding one
  does not.
