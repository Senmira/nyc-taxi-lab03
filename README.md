\# NIBM Data Engineering — Lab 03 (Completed)



Lecture 04: incremental ingestion and change capture.



All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup, and corrected January). No TLC download or archive backfill is needed.



\## Setup

\- Copy `.env.example` to `.env` and configure local PostgreSQL credentials (never committed).

\- Dedicated database: `nyc\_taxi\_lab03`.

\- `uv sync --project etl` and `uv sync --project dbt`.

\- `uv run --project etl python etl/cli.py setup` initializes schemas and loads 3 reference zones.



\## Implemented TODOs

\- \*\*TODO 1 (`etl/policy.py` — `choose\_action`)\*\*: checksum-based load/skip/replace policy, with optional `force`.

\- \*\*TODO 2 (`etl/pipeline.py` — `apply\_month`)\*\*: atomic monthly replacement (`DELETE` by `source\_month`, `COPY`, row-count verification, upsert into `meta.loaded\_files`); no inner commit; failures preserve prior successful state.

\- \*\*TODO 3 (`etl/pipeline.py` — `run\_range`)\*\*: inclusive bounded month-range backfill loop; commits per month and stops on first failure.

\- \*\*TODO 4 (`sql/cdc\_demo/apply.sql`)\*\*: transactional CDC applier locking the singleton checkpoint (`FOR UPDATE`), applying ordered insert/update/delete events to `target\_customers`, and advancing `last\_event\_id` atomically.



\## Verification Results

\- \*\*Unit tests\*\*: 9/9 passing (`uv run --project etl python -m unittest discover -s tests -p "test\_\*.py"`).

\- \*\*Initial loads \& idempotency\*\*:

&#x20; - `2024-01` loaded: source\_rows=4, accepted\_rows=3, loaded\_rows=3, fare=60.00.

&#x20; - Unchanged rerun `2024-01`: `SKIP` (checksum and `completed\_at` unchanged).

&#x20; - `2024-02` loaded: 2 rows, fare=40.00 (`tip\_amount` NULL).

&#x20; - `2024-03` loaded via bounded backfill: 2 rows, fare=30.00 (one unknown pickup zone).

&#x20; - Second 3-month backfill: all three `SKIP`.

&#x20; - Ledger vs raw reconciliation (FULL JOIN): 0 mismatched rows.

\- \*\*Correction, rollback \& retry\*\*:

&#x20; - Staged corrected January (`stage-correction`), injected failure (`--force --fail-after-delete`): `RuntimeError: Simulated failure after DELETE`.

&#x20; - Prior state intact (7 rows / 130.00); failed attempt recorded in `meta.ingestion\_failures`.

&#x20; - Normal retry `2024-01`: `REPLACE`; old January rows replaced.

&#x20; - Final dataset: \*\*6 accepted trips / 103.00 total fare\*\* (Jan 2/33.00, Feb 2/40.00, Mar 2/30.00).

&#x20; - Rerun corrected `2024-01`: `SKIP`.

\- \*\*dbt reconciliation\*\*:

&#x20; - Cleared inherited `DB\_\*` variables; `dbt debug` confirmed connection to `nyc\_taxi\_lab03`.

&#x20; - `dbt build`: \*\*PASS=17, WARN=0, ERROR=0, SKIP=0\*\*.

&#x20; - `raw.yellow\_taxi\_trips`, `analytics\_core.fct\_trips`, and `analytics\_marts.daily\_taxi\_report` all reconcile to \*\*6 trips / 103.00\*\*.

&#x20; - March unknown pickup location appears as `Unknown`.

\- \*\*CDC demo\*\*:

&#x20; - Ran `setup.sql`, `reset.sql`, then seeded customers 101–103 (3 insert events, checkpoint 0).

&#x20; - Initial `apply.sql`: target = 101 Colombo, 102 Kandy, 103 Galle; checkpoint = 3.

&#x20; - Applied update (102 → Matara), delete (103), insert (104 Negombo): events 4–6.

&#x20; - Rollback test (`COMMIT` replaced with `ROLLBACK`): target and checkpoint remained at 3.

&#x20; - Normal apply + replay: checkpoint = 6; target = 101 Colombo, 102 Matara, 104 Negombo; replay changed nothing.

&#x20; - Source-to-target and target-to-source `EXCEPT` checks both returned 0 rows.



\## Notes

\- Bundled synthetic fixtures under `data/samples/` remain tracked; `data/raw/`, `.env`, and virtual environments are ignored.

\- CDC exercise assumes sequential source transactions and one applier; production systems require log-based capture and commit-ordered checkpoints.

