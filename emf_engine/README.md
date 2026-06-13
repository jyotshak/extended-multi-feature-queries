# emf_engine

The EMF query generator/engine. See the [project README](../README.md) for background on EMF queries and overall setup.

## Running a query

From inside this directory:

```
python emf.py
```

You'll be asked whether to read the query spec from a file or enter it via prompts:

- **From a file (option 1)** — point it at one of the example `.emf` files, e.g. `examples/query1/query1.emf`. The file must contain exactly six lines, in order: `S`, `P`, `V`, `F`, `n`, `H` (see the [EMF specification format](../README.md#emf-specification-format)).
- **Via prompts (option 2)** — you'll be asked for each of the six values in turn.

Either way, `emf.py` writes a new `run_emf_query.py` in this directory. Run it to execute the query:

```
python run_emf_query.py
```

The result is printed to the terminal and written to `table_output.txt`.

## Configuration

Copy `.env.example` to `.env` and set your PostgreSQL credentials (`USER`, `PASSWORD`, `DBNAME`). The database should already have the `sales` table loaded from [`data/load_sales_10000.sql`](../data/load_sales_10000.sql).

## Examples

- `examples/query1/` — a simple EMF query with three independent grouping variables.
- `examples/query7/` — a more complex query where one grouping variable's predicate depends on another grouping variable's aggregate and on rows belonging to *other* groups. This folder also includes `run_emf_query.py` and `table_output.txt` as a worked example of what `emf.py` generates and produces.

Each example folder has a `.emf` file (the EMF spec) and a `.sql` file (an equivalent hand-written SQL query, for comparison).
