# Data Quality and Lineage

How raw MOVER extracts become the trusted tables behind the Power BI report: what was checked, what was fixed, and how every report number traces back to its source.

[← Back to README](README.md)

---

## At a Glance

| | |
|---|---|
| **Rows in** | 65,728 surgical records in the patient information extract |
| **Rows out** | 48,118 analysis-ready cases across 418 procedures |
| **Fixed** | 1,366 duplicate rows removed, duplicate case IDs resolved, 13 timestamps repaired |
| **Flagged** | Every repair, 76 suspect IDs and 9,015 cases with combined procedure names |
| **Excluded, not guessed** | 1 record with a timestamp that couldn't be repaired with confidence |
| **Reconciled** | Variation totals match exactly across gold tables (2,600,928 minutes) |

---

## 1. Data Flow

```mermaid
flowchart LR
    A[MOVER CSV extracts] --> B[(Bronze<br/>stored as received)]
    B --> C[(Silver<br/>patient_information)]
    C --> D[(Gold<br/>fact_cases)]
    C --> E[(Gold<br/>procedure_baseline)]
    D --> F[Power BI<br/>semantic model]
    E --> F
    F --> G[OR report]
```

| Source file | Bronze | Silver | Gold | Status |
|---|---|---|---|---|
| `patient_information.csv` | `bronze.patient_information` | `silver.patient_information` | `gold.fact_cases`, `gold.procedure_baseline` | Feeds the report |
| `patient_history.csv` | `bronze.patient_history` | | | Staged for future work |
| `patient_procedure_events.csv` | `bronze.patient_procedure_events` | | | Staged for future work |
| `patient_post_op_complications.csv` | `bronze.patient_post_op_complications` | | | Staged for future work |

---

## 2. Row Reconciliation

Every step that changes the row count is recorded, so the final cohort can be traced back to the raw extract.

| Step | Rows | Change |
|---|---:|---|
| Bronze `patient_information` | 65,728 | Loaded as received |
| Exact duplicates removed | 64,362 | −1,366 identical rows |
| Duplicate case IDs resolved | 64,354 | −8, one row kept per `log_id` |
| Unrepairable timestamp excluded | 64,353 | −1 record |
| Cases with both OR timestamps | 57,861 | Usable duration available |
| **Gold analysis cohort** | **48,118** | Duration and volume rules applied |

---

## 3. Data Quality by Layer

### Bronze: keep the source intact

* All 4 extracts loaded with every field as text. No renaming, casting, trimming or filtering.
* Row and column counts reconciled between each source file and its Delta table.

| Bronze table | Rows | Columns |
|---|---:|---:|
| `patient_information` | 65,728 | 23 |
| `patient_history` | 970,741 | 3 |
| `patient_procedure_events` | 640,223 | 5 |
| `patient_post_op_complications` | 203,945 | 6 |

### Silver: one clean row per surgery

**Duplicates.** Trimming values and removing exact duplicates dropped 1,366 rows. Remaining duplicate case IDs had the same OR duration, so one row per `log_id` was kept using a fixed, repeatable rule.

**Suspect identifiers.** Some IDs appeared in scientific notation, a sign that digits were lost before the data arrived. They were flagged, not dropped, because they don't affect duration calculations.

| Flag | Records |
|---|---:|
| `log_id_corrupt` | 39 |
| `mrn_corrupt` | 37 |

**Missing timestamps.** 6,492 records lacked an OR entry or exit time. They were not filled in, because guessing would add assumptions to the core measure.

**Timestamp repairs.** OR and anesthesia timestamps come from separate systems but describe the same case. Their normal relationship was measured first, then anesthesia start was used as a second clock to repair clearly broken OR times.

| Check | Median gap | 95th percentile |
|---|---:|---:|
| OR entry vs. anesthesia start | 0 min | 2 min |
| OR exit vs. anesthesia stop | 8 min | 18 min |

| Repair | Rule | Cases |
|---|---|---:|
| One-day exit offset | Subtract one day when duration exceeded 24 hours | 8 |
| Negative duration | Replace the invalid OR entry with anesthesia start | 1 |
| Large entry gap | Replace the OR entry when it was far out of line with anesthesia start | 4 |
| Unrepairable record | No defensible pattern, so excluded | 1 |

Each repair is traceable through `out_or_repaired_flag` and `in_or_repaired_flag`. After repairs, no negative durations remained.

**Long cases.** A long duration alone is not proof of bad data. 508 cases over 12 hours stayed in silver as genuine and were left out of the analysis only by the gold cohort rule.

**Procedure names.** Names were uppercased, trimmed and cleaned of extra spaces. A punctuation-free match found and merged 2 groups of spelling variants (1,768 names became 1,765). Names joining several operations with "AND" or "OR" were flagged with `is_compound_name` rather than merged:

* 207 compound procedure names
* 9,015 cases, about 14% of silver

**Missing values.** Kept as missing rather than filled in.

| Field | Finding | Treatment |
|---|---|---|
| `asa_rating` | 6,809 missing (10.6%) | Kept as missing |
| `los_days` | 14 missing | Kept as missing |
| `procedure_nm` | 6 missing | Excluded in gold |
| `icu_admit` | Some missing | Treated as not admitted |

### Gold: analysis-ready tables at two grains

A case enters the cohort only if it has both OR timestamps, a duration of 10 to 720 minutes, a procedure name, and a procedure with at least 30 qualifying cases.

| Table | One row per | Rows | Used for |
|---|---|---:|---|
| `gold.fact_cases` | Surgical case | 48,118 | Every KPI and timing outcome |
| `gold.procedure_baseline` | Procedure | 418 | Benchmarks and procedure comparisons |

Keeping the grains separate means procedure percentages are never averaged into case totals.

---

## 4. Field Lineage

How the core report numbers are built, from source column to KPI.

```mermaid
flowchart LR
    A[Source timestamps] --> B[Parsed and repaired]
    B --> C[OR duration]
    C --> D[Procedure benchmark]
    C --> E[Case variation]
    D --> E
    E --> F[Report KPIs]
```

| Report concept | Gold field or calculation | Built from |
|---|---|---|
| Actual OR duration | `or_duration_min` | Repaired OR entry and exit times |
| Benchmark | `expected_duration_min` | Median OR duration for the procedure |
| Case variation | `schedule_error_min` | Actual duration minus benchmark |
| Absolute variation | `abs_error_min` | Size of the variation, either direction |
| Timing outcome | `overrun_30`, `overrun_60`, `early_30` | Variation compared with 30 and 60 minutes |
| Procedure variation | `total_deviation_min` | Sum of absolute variation per procedure |
| Room hours a year | Total variation ÷ 5.75 years | Gold variation totals |
| Cost exposure | Yearly variation × $35 or $60 per minute | Scenario range, not a confirmed loss |

**Review groups.** Each procedure is compared with the typical (median) procedure on yearly variation (613 minutes) and miss rate (58.4% of cases outside 30 minutes). Above both is Prioritize, below both is Monitor, and the two mixed cases are Exposure and Variability.

**No calendar table.** MOVER shifts dates per patient for privacy, so a date dimension would suggest seasonal or weekday trends the data can't support.

---

## 5. Controls

| Control | Status |
|---|---|
| Source-to-bronze row and column reconciliation | Built |
| Repeatable duplicate resolution | Built |
| Flags on every repair, suspect ID and compound name | Built |
| Silver row-count and schema checks | Built |
| Case-to-procedure total reconciliation | Built |
| Source schema contract and drift alerts | Proposed |
| Load date and batch ID in bronze | Proposed |
| Quality checks as pipeline gates | Proposed |
| Automated Power BI regression checks | Proposed |

---

## 6. Limits on Interpretation

* **Benchmarks are historical medians,** because booked durations are not in the data.
* **Duration is room time** (entry to exit), not surgery time alone.
* **Dates are privacy-shifted,** so calendar trends can't be studied.
* **Cost figures are scenarios,** not accounting losses or guaranteed savings.
* **Three staged extracts** are not part of the current findings.

---

**Executable record:** [01 Bronze](notebooks/01_bronze_ingest.ipynb) · [02 Silver](notebooks/02_silver_patient_information.ipynb) · [03 Gold](notebooks/03_gold.ipynb). This document summarizes the decisions; the notebooks hold the code.
