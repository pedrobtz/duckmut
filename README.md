# duckmut

Mutation testing for SQL queries that run on DuckDB. It changes one thing in
a query at a time, a join type, a comparison, a `DISTINCT`, and the changes
that no test notices show where the tests are weak.

**There is no code here.** The tool is being built as a pytest plugin in
[`py-duckmut`](https://github.com/pedrobtz/py-duckmut). This repository holds
its [design](.agents/design.md) and [roadmap](.agents/roadmap.md), and is where
a DuckDB extension would go if the plugin turns out to miss too much.

## License

MIT
