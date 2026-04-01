# GLASS Database: FK Risk & Table-Replace Safety — Full Thread

---

## Thread 1

### Question

> Which keys are the most critical and if deleted, can set a cascading effect that potentially can delete rows in most if not all tables?

---

### Analysis

#### Important Caveat: No CASCADE DELETE is Configured

Every single FK relationship in the schema has `ON DELETE = NO ACTION` and `ON UPDATE = NO ACTION`. This means **deleting a parent row will not automatically cascade** — instead, PostgreSQL will **raise an error and block the delete** if any child rows reference it. There are no automatic cascading deletes in this schema as currently modeled.

That said, the question is still meaningful: **which key, if you *forced* a delete (or if CASCADE were ever added), would ripple through the most tables?**

---

#### The Dependency Chain

The FK hierarchy (child → parent) is:

```
clinical.case_projects   clinical.case_sources
        ↑                        ↑
        └──── clinical.cases ────┘
                    ↑  (via case_barcode)
          biospecimen.samples
                    ↑  (via sample_barcode)
          biospecimen.aliquots     ← aliquot_barcode is the most connected hub
              ↑         ↑         ↑
      analysis.files  readgroups  snv_genotypes
           ↑               ↑
    files_readgroups  files_readgroups
```

---

#### The Answer: `aliquot_barcode` in `biospecimen.aliquots`

`aliquot_barcode` is the **central hub** — it is a FK target referenced by **3 downstream tables simultaneously**:

| Referencing Table | FK Column | Tables that further depend on it |
|---|---|---|
| `analysis.files` | `aliquot_barcode` | → `analysis.files_readgroups` (via `file_name`) |
| `biospecimen.readgroups` | `aliquot_barcode` | → `analysis.files_readgroups` (via `readgroup_idtag`) |
| `analysis.snv_genotypes` | `aliquot_barcode` | _(leaf table)_ |

Deleting one aliquot row would (if cascaded) destroy rows in **5 tables**: `files`, `readgroups`, `snv_genotypes`, and both sides of `files_readgroups`.

---

#### Ranked Criticality

| Rank | Key | Table | Tables Affected if Deleted (with cascade) |
|---|---|---|---|
| 🥇 **#1** | `aliquot_barcode` | `biospecimen.aliquots` | `analysis.files`, `biospecimen.readgroups`, `analysis.snv_genotypes`, `analysis.files_readgroups` **(4 tables, 5 with itself)** |
| 🥈 **#2** | `sample_barcode` | `biospecimen.samples` | All of the above + `aliquots` itself **(5 tables, 6 with itself)** |
| 🥉 **#3** | `case_barcode` | `clinical.cases` | All of the above + `samples` **(6 tables, 7 with itself)** |
| **#4** | `file_name` | `analysis.files` | `analysis.files_readgroups` (1 table) |
| **#5** | Lookup PKs (`case_project`, `case_source`, `sample_type`, etc.) | Lookup tables | Only their direct child (1 table each) |

---

#### The True Root: `case_barcode` in `clinical.cases`

If you trace the **full transitive chain**, a single row deletion in `clinical.cases` (by its natural key `case_barcode`) can propagate all the way down through **7 of the 8 non-lookup tables** (everything except `analysis.snvs`, which is a shared variant catalogue not tied to a specific case):

```
clinical.cases → biospecimen.samples → biospecimen.aliquots
    → analysis.files → analysis.files_readgroups
    → biospecimen.readgroups → analysis.files_readgroups
    → analysis.snv_genotypes
```

---

#### Summary

> **`case_barcode`** (in `clinical.cases`) is the most critical key from a data integrity standpoint — it sits at the root of the entire biospecimen-analysis hierarchy. However, since `aliquot_barcode` is the direct FK parent of 3 tables and is the operational hub of the analysis schema, **`aliquot_barcode`** is the most practically sensitive key for day-to-day data management.
>
> Since all FKs are `NO ACTION`, any accidental deletion attempt will be blocked by the database engine — but enabling `CASCADE DELETE` on any of these relationships without careful thought could be catastrophic.

---

#### FK Relationship Inventory (Full)

All relationships extracted from `dbm/glass.dbm`:

| Parent Table | Child Table | Relationship Name | ON DELETE | ON UPDATE |
|---|---|---|---|---|
| `clinical.cases` | `biospecimen.samples` | rel_samples_cases | NO ACTION | NO ACTION |
| `biospecimen.sample_types` | `biospecimen.samples` | rel_samples_sample_types | NO ACTION | NO ACTION |
| `biospecimen.samples` | `biospecimen.aliquots` | rel_aliquots_samples | NO ACTION | NO ACTION |
| `biospecimen.analyte_types` | `biospecimen.aliquots` | rel_aliquots_analyte_types | NO ACTION | NO ACTION |
| `biospecimen.analysis_types` | `biospecimen.aliquots` | rel_aliquots_analysis_types | NO ACTION | NO ACTION |
| `biospecimen.aliquots` | `analysis.files` | rel_files_aliquots | NO ACTION | NO ACTION |
| `analysis.file_formats` | `analysis.files` | rel_files_file_formats | NO ACTION | NO ACTION |
| `biospecimen.aliquots` | `biospecimen.readgroups` | rel_readgroups_aliquots | NO ACTION | NO ACTION |
| `clinical.case_projects` | `clinical.cases` | rel_cases_case_projects | NO ACTION | NO ACTION |
| `clinical.case_sources` | `clinical.cases` | rel_cases_case_sources | NO ACTION | NO ACTION |
| `analysis.files` | `analysis.files_readgroups` | rel_files_readgroups_files | NO ACTION | NO ACTION |
| `biospecimen.readgroups` | `analysis.files_readgroups` | rel_files_readgroups_readgroups | NO ACTION | NO ACTION |
| `biospecimen.aliquots` | `analysis.snv_genotypes` | rel_snv_genotypes_aliquots | NO ACTION | NO ACTION |
| `analysis.snvs` | `analysis.snv_genotypes` | rel_snv_genotypes_snvs | NO ACTION | NO ACTION |

---

---

## Thread 2

### Question

> What if I replace either `clinical.cases` or `biospecimen.aliquots` table from say Python or R API?

---

### Answer

In Python (`pandas`) and R (`DBI`/`dbplyr`), "replace" typically means:

**Python:**
```python
df.to_sql('cases', engine, schema='clinical', if_exists='replace')
```

**R:**
```r
DBI::dbWriteTable(con, DBI::Id(schema='clinical', table='cases'), df, overwrite=TRUE)
```

Both operations internally execute: **`DROP TABLE` → `CREATE TABLE` → `INSERT`**

---

#### What PostgreSQL will actually do

**It will block the DROP.** Since `biospecimen.samples` holds a FK constraint pointing *to* `clinical.cases`, PostgreSQL refuses to drop the parent table and raises:

```
ERROR:  cannot drop table clinical.cases because other objects depend on it
DETAIL:  constraint rel_samples_cases on table biospecimen.samples depends on table clinical.cases
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

The same applies to `biospecimen.aliquots` — `analysis.files`, `biospecimen.readgroups`, and `analysis.snv_genotypes` all hold FKs pointing to it.

---

#### If you force it with CASCADE (or use a raw SQL workaround)

If someone manually runs `DROP TABLE clinical.cases CASCADE` or the driver issues it, the cascade drops the FK **constraints** on the child tables (not the child rows themselves):

| Consequence | Detail |
|---|---|
| FK constraints gone | Child tables lose referential enforcement — orphaned rows become possible silently |
| Child data intact but unvalidated | `biospecimen.samples` still has its rows, but `case_barcode` values are no longer checked |
| New table has no FKs | The recreated table is a plain unrelated table |
| Mismatched barcodes cause silent orphans | If the new `cases` data has different `case_barcode` values, all downstream data becomes unlinked |

---

#### Safe patterns to use instead

| Goal | Safe approach |
|---|---|
| Refresh all rows | `TRUNCATE clinical.cases CASCADE` (removes dependent rows), then re-insert |
| Preserve child data, update parent | `INSERT ... ON CONFLICT (case_barcode) DO UPDATE SET ...` (upsert) |
| Python upsert | SQLAlchemy `insert(...).on_conflict_do_update(index_elements=['case_barcode'], set_={...})` |
| R upsert | `DBI::dbExecute(con, "INSERT INTO clinical.cases ... ON CONFLICT (case_barcode) DO UPDATE SET ...")` |
| Bulk replace (transactional) | Wrap in a transaction: disable triggers → truncate → reload → re-enable → verify → commit |

---

#### Comparison: `clinical.cases` vs `biospecimen.aliquots`

| Aspect | `clinical.cases` | `biospecimen.aliquots` |
|---|---|---|
| Direct FK children | 1 (`biospecimen.samples`) | 3 (`analysis.files`, `biospecimen.readgroups`, `analysis.snv_genotypes`) |
| Total transitive downstream tables | 7 | 5 |
| Replace blocked by FK? | Yes — `biospecimen.samples` FK blocks it | Yes — 3 FK constraints block it |
| DROP CASCADE drops constraints on | `biospecimen.samples` | `analysis.files`, `biospecimen.readgroups`, `analysis.snv_genotypes` |
| Risk level | Higher (root of entire hierarchy) | High (hub of all analysis data) |

---

#### Bottom Line

> Never use `if_exists='replace'` / `overwrite=TRUE` on tables that are FK parents in this schema. PostgreSQL will block it (which is protective), but if bypassed, you lose all referential integrity silently. Always use **upsert** (`ON CONFLICT DO UPDATE`) for safe, FK-preserving updates from Python or R.
