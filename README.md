# Delta Lake Under the Hood

![Databricks, Delta Lake, PySpark, Spark SQL](assets/stack.svg)

A single update produces two useful views of a Delta table. An analyst can read **the table as it stood after the write**, while a downstream pipeline can consume **only the rows that changed**.

This project follows a write from a PySpark `MERGE` through the Delta transaction log to a versioned snapshot and a Change Data Feed.

## Highlights

| Feature | What it does |
| --- | --- |
| 🔀 **Upserts** | A merge key separates updates to existing rows from inserts for new records. |
| 🧬 **Schema evolution** | Explicit evolution allows new columns to enter the table while schema enforcement guards other writes. |
| 🕰️ **Time travel** | A versioned read reconstructs an earlier snapshot while the required log and data files remain available. |
| 📡 **Change Data Feed** | With the feed enabled, consumers can read inserts, deletes, and before-and-after images of updates by commit version. |

## One commit, two read paths

![A MERGE creates a transaction log version that supports full snapshot reads and incremental Change Data Feed reads.](assets/architecture.svg)

## What changes on disk

Where deletion vectors are enabled, Delta can mark affected rows in an existing file without immediately rewriting the entire file. A reader uses the transaction log and those row markers to reconstruct the requested table version.

## References

[▶ Delta Lake Overview](https://youtu.be/HQvAl0Bwpu8) · Ansh Lamba &nbsp;·&nbsp; [Delta notebook archive](https://github.com/anshlambagit/AnshLambaYoutube/tree/main/DeltaLake4.0)  
[Transaction log · 1:01:50](https://youtu.be/HQvAl0Bwpu8?t=3710) &nbsp;·&nbsp; [MERGE · 1:27:00](https://youtu.be/HQvAl0Bwpu8?t=5220) &nbsp;·&nbsp; [Change Data Feed · 2:34:54](https://youtu.be/HQvAl0Bwpu8?t=9294)
