# duckmut

A DuckDB extension for mutation testing of SQL queries. It changes one thing
in a query at a time, a join type, a comparison, a `DISTINCT`, and the
changes that no test notices show where the tests are weak.

**Status: design only.** There is no extension to build or install yet. The
design is in [`.agents/design.md`](.agents/design.md). Work starts in
[`py-duckmut`](https://github.com/pedrobtz/py-duckmut), with an experiment
that decides whether this extension gets written.

## License

MIT
