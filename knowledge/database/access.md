# Database access

Run from the Wellness Tracker project directory. [postgres.py](../../postgres.py) uses `psycopg2` and loads the Git-ignored `config.json` relative to the current working directory. The default database is `LIVE_wellness_tracker`. The local configuration supplies `db_host`, `db_port`, `db_user`, and `db_password`. Keep credential values in the local configuration.

| Existing function in `postgres.py` | What it does |
| --- | --- |
| `load_config()` | Loads the local JSON configuration. The connection helper calls it internally. |
| `get_connection(database_name=DB_NAME)` | Opens a PostgreSQL connection. A caller can specify the database and is responsible for closing the connection. |
| `run_select(query, return_df=True, to_csv_path=None, show_errors=True)` | Executes a SQL string and returns a DataFrame by default, or `(rows, columns)` on success when `return_df=False`. It can optionally write a CSV. |
| `display_query(query, to_csv_path=None, show_errors=True, *, return_df=False)` | Uses `run_select` and displays a scrollable table in a notebook. Set `return_df=True` to keep the DataFrame. |

## Read an existing report

```python
from postgres import run_select
from queries import sleep_history

sessions = run_select(sleep_history)
```

Use `run_select` with known read-only queries. A successful SELECT with zero rows still has column headers. On failure, the default DataFrame has no columns and `show_errors=True` prints the error. The non-DataFrame mode returns an empty list on failure. Check for failure before interpreting empty results.

## Read selected records

`run_select` accepts a SQL string and has no parameter argument or read-only transaction setting of its own. For custom queries with values supplied by the user, use `get_connection()`, set `connection.set_session(readonly=True)` before the first statement, and pass values through `cursor.execute(sql, params)`. Close the connection when finished.

When a report omits [log notes](schema.md#notes-in-the-logs), use a targeted SELECT on the source table. Retrieve `notes` with the date, record identifier, and relevant measurement. Limit the lookup to the logs and dates involved. For overnight sleep, use the session timestamps and Indianapolis wake date when aligning notes with daily sleep measures.

Database administration and writing use other entry points in `postgres.py`, including `run_ddl_dml(query, params=None)`, `run_sql_file(file_path, database_name=DB_NAME)`, `initiate_database(database_name=DB_NAME)`, and `reset_database(database_name, action)`. Obtain explicit approval before modifying records. If a report needs to be saved, keep exports containing personal data under `knowledge/private/`.
