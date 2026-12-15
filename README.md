# Investment Screening Suite

**Data engineering case study · Python 3.13 · PostgreSQL 18**

A company can disappear from one investment screen and still appear on another. Compare only the two lists of companies and you miss that change. I built the Investment Screening Suite (ISS) to track which instruments qualified, under which criteria, and what changed between runs.

[Worked example](#worked-example) · [Migration checks](#migration-checks) · [David Gallacher](https://github.com/gabnash)

## From source data to a research shortlist

```mermaid
flowchart TD
    A[Prices and corporate actions] --> D[Python ingestion]
    B[Quotes and financial statements] --> D
    C[Listing reference data] --> E[(PostgreSQL)]
    D --> E
    E --> F[Verify refresh records and price freshness]
    F --> G[Run screens and record qualifications]
    G --> H[Coverage, candidates and changes]
    G --> I[Report regeneration without rerunning screens]
```

I use Python to coordinate the daily run and SQL to compare records across instruments and dates. The command-line interface lets me regenerate reports without repeating the screening calculation. This distinction matters when investigating an earlier result.

| Design decision | Why it matters |
|---|---|
| Distinguish a security from its exchange listings | A security can have more than one listing. Counting listings and counting securities answer different questions. |
| Report data coverage alongside results | A missing price is a reason to investigate coverage, not evidence on its own that a company failed a financial test. |
| Count qualifications separately from instruments | One instrument can qualify for several screens. A single total hides movement between them. |
| Verify backups and rehearse restores in isolation | A successful file copy alone does not establish that the database can be recovered. |

## Migration checks

When moving to a more detailed securities and listings model, I needed to establish that the change had not silently altered the shortlist. During a migration rehearsal I compared checksums for the original columns across 12 existing tables and checked membership for all 199 qualifications. The checksums matched and there were no membership differences.

A **separate, subsequent daily run** illustrates how the results reconcile:

| Measure | Count |
|---|---:|
| Screens executed | 17 |
| Distinct qualifying instruments | 155 |
| Continuing qualifications | 160 |
| New qualifications | 37 |
| Dropped qualifications | 39 |

The current run contained **197 qualifications** (160 continuing + 37 new), down from 199 (160 continuing + 39 dropped). The net change of two conceals 76 individual changes in membership.

## Worked example

The fictional listing L02 still qualifies for screen B after leaving screen A. Comparing only distinct listings would miss its exit from A.

This standalone example uses Python’s built-in SQLite so you can run it without installing PostgreSQL or downloading market data. It illustrates the comparison, not the private implementation. It assumes two distinct, complete runs with unchanged screen definitions. The primary key ensures a listing can count only once per screen in each run.

Save the following as `compare.py` and run `python3 compare.py`.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("""
    CREATE TABLE qualification (
        run_id INTEGER NOT NULL,
        screen TEXT NOT NULL,
        listing TEXT NOT NULL,
        PRIMARY KEY (run_id, screen, listing)
    )
""")
db.executemany("INSERT INTO qualification VALUES (?, ?, ?)", [
    (1, "A", "L01"), (1, "A", "L02"), (1, "B", "L02"),
    (2, "A", "L01"), (2, "B", "L02"), (2, "B", "L03"),
])

query = """
    SELECT screen, listing,
           CASE WHEN COUNT(*) = 2 THEN 'continuing'
                WHEN MAX(run_id) = :current THEN 'new'
                ELSE 'dropped' END AS status
    FROM qualification
    WHERE run_id IN (:previous, :current)
    GROUP BY screen, listing
    ORDER BY screen, listing
"""
rows = list(db.execute(query, {"previous": 1, "current": 2}))
assert rows == [
    ("A", "L01", "continuing"),
    ("A", "L02", "dropped"),
    ("B", "L02", "continuing"),
    ("B", "L03", "new"),
]
for row in rows:
    print(*row)
db.close()
```

Expected output:

```text
A L01 continuing
A L02 dropped
B L02 continuing
B L03 new
```

The comparison tells us **what** changed, not **why**. Before attributing a change to a company’s financial position, I would check the source data, the reporting period and the screen definition.

## Implementation and scope

The full system uses Python, pandas, psycopg and PostgreSQL, with pytest for regression testing and Ruff for code checks. This public case study contains aggregate engineering results and a synthetic example. The production source, screening rules, raw data and individual investment records remain private.
