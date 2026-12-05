# ⏱️ Operating Room Case Duration Variance Analysis

End-to-end Microsoft Fabric analytics project that turns raw hospital surgery extracts into a governed, self-serve Power BI report on operating room (OR) scheduling accuracy, sizes the cost of case-time variation, and ranks the procedures to review first.

### [▶ Open the live dashboard](https://thrinesh13.github.io/Operating-Room-Case-Duration-Variance-Analysis/)
*Runs in the browser. No sign-in or Power BI license needed.*

![Power BI dashboard overview](assets/report-overview.png)

---

## 📌 Overview

OR time costs about [$36 to $37 per minute](https://pubmed.ncbi.nlm.nih.gov/29490366/). Every surgery is booked with an estimated duration, and a miss in either direction is expensive:

* **Long cases** delay the cases that follow and push staff into overtime.
* **Early finishes** leave a staffed room unused.

Hospitals rarely check how accurate these estimates are, because the data needed to check them is not ready to use:

* **Scattered:** 4 separate extracts covering patients, history, procedure events and complications.
* **Untrustworthy:** 1,366 duplicate rows, duplicate case IDs, 13 broken timestamps and procedure names that merge several operations.
* **Not repeatable:** one-off spreadsheets can't be refreshed, audited or traced.

This project builds a governed medallion pipeline in Microsoft Fabric and a self-serve Power BI report to answer:

1. How often, and by how much, do case times vary from their procedure's benchmark?
2. Does the variation run late, early, or both?
3. What does the variation cost each year?
4. Which procedures should the scheduling committee review first?

**Data:** [MOVER](https://doi.org/10.24432/C5VS5G), de-identified surgical data from UC Irvine Medical Center. 65,728 surgical records narrowed to 48,118 cases across 418 procedure types over 5.75 years.

**Data quality and lineage:** [DATA_QUALITY_AND_LINEAGE.md](DATA_QUALITY_AND_LINEAGE.md) covers every cleaning step, repair and row count from raw extract to report.

---

## 🏗️ Microsoft Fabric Solution

```mermaid
flowchart LR
    A[OneLake Files<br/>4 raw CSVs, ~1.88M rows] --> B[(Bronze<br/>stored as received)]
    B -->|PySpark| C[(Silver<br/>cleaned, one row<br/>per surgery)]
    C -->|Spark SQL| D[(Gold<br/>analytics-ready<br/>tables)]
    D --> E[SQL analytics<br/>endpoint]
    E --> F[Power BI<br/>semantic model<br/>and report]
```

* **One platform:** ingestion, cleaning, modeling and reporting run in one Fabric workspace, with no hand-offs between tools.
* **One copy of the data:** OneLake stores every layer as open Delta tables and can hold structured, semi-structured and unstructured data, so new sources such as scheduling or staffing data can land in the same place.
* **Business-ready output:** raw extracts become cleansed, validated, modeled tables the report uses directly.

| Layer | Role |
|---|---|
| **Bronze** | All 4 extracts loaded as text, never edited |
| **Silver** | Cleansed case table: deduplicated, timestamps repaired, one row per surgery |
| **Gold** | Case fact table (48,118 rows) and procedure baseline table (418 rows) |
| **Power BI** | Star schema semantic model with DAX measures for timing, room hours and cost |

**Data quality controls:**

| Dimension | Control | Result |
|---|---|---|
| **Accuracy** | Timestamps repaired only with evidence, using anesthesia start as a second clock | 13 broken timestamps repaired. The 1 that couldn't be repaired was excluded, not guessed |
| **Completeness** | Every case checked for both OR entry and exit times | 57,861 of 64,353 cases (89.9%) have a usable duration |
| **Consistency** | Row counts checked at every layer, and totals tied out across gold tables | 2,600,928 minutes match across tables |
| **Timeliness** | A Fabric Data Pipeline refreshes the report only after the SQL endpoint finishes syncing | Decisions never rest on stale or partly loaded numbers |
| **Traceability** | Every repair, suspect ID and combined procedure name carries a flag, and Fabric lineage links report fields to source columns | Any report number traces back to its raw extract |

**Tech stack:** Microsoft Fabric (Lakehouse, OneLake, Notebooks, Data Pipeline, SQL analytics endpoint) · PySpark · Spark SQL · Delta Lake · Power BI (PBIP) · DAX

<details>
<summary><b>Fabric screenshots</b></summary>
<br>

![Pipeline run](assets/fabric-pipeline.png)
![Lakehouse layers](assets/fabric-lakehouse.png)
![Fabric lineage](assets/fabric-lineage.png)
![Gold notebook](assets/fabric-notebook-gold.png)
![Power BI model](assets/powerbi-model.png)

</details>

---

## 📊 Power BI Report

A self-serve report, so the scheduling committee can answer its own questions without requesting a new analysis each time:

| Question | How the report answers it |
|---|---|
| **How big is the problem?** | Cases, minutes and dollars at a glance |
| **Which procedures miss by more than 30 minutes, or by more than an hour?** | Change the threshold and the view updates |
| **What needs attention now?** | Set Review focus to Prioritize to list those procedures with a suggested action |
| **Is a procedure unpredictable, or just high volume?** | The review scatter separates the two |

<details>
<summary><b>Watch the dashboard demo</b></summary>
<br>

![Dashboard demo](assets/dashboard-demo.gif)

</details>

---

## 📈 Key Findings

* **Case times vary widely, even within the same procedure.** 53.3% of cases finish more than 30 minutes from their procedure's benchmark.
* **The variation runs in both directions.** 29.7% of cases finish late and 23.6% finish early, so adding the same buffer to every booking can't fix both.
* **The variation adds up to a significant cost exposure.** 7,539 room hours a year, worth $15.8M to $27.1M.
* **One-third of procedures drive more than half of the variation.** 133 of 418 procedures account for 53.6% of it.
* **Some of the variation comes from how procedures are named.** 207 procedure names combine more than one operation and are flagged for clinical coding review.

| Review group | Procedures | Share of cases | Share of variation | Room hours a year |
|---|---:|---:|---:|---:|
| **Prioritize** (high variation, often misses) | **133** | **38.0%** | **53.6%** | **4,039** |
| Exposure (high variation, usually on time) | 76 | 39.7% | 29.4% | 2,214 |
| Variability (low variation, often misses) | 76 | 6.6% | 8.0% | 601 |
| Monitor (low on both) | 133 | 15.7% | 9.1% | 685 |

*High and low are measured against the typical procedure. Dollars are a scenario range at $35 to $60 per OR minute, not a confirmed loss.*

---

## 💡 Recommendations

1. **Start with the Prioritize group.** Use the report's Review focus filter to work through these 133 procedures first.
2. **Book each procedure from its own benchmark,** instead of adding the same buffer to every case, so late finishes drop without leaving more rooms unused.
3. **Split combined procedure names** with the clinical coding team, so each benchmark covers cases of the same scope.
4. **Judge variation relative to case length.** Add a percentage tolerance next to the 30-minute rule, since 30 minutes matters more on a 1-hour case than a 5-hour one.
5. **Make the report part of a regular scheduling review.** As new data is loaded, it shows whether variation and cost exposure fall after booking changes.

---

## 🧠 Key Decisions

* **Benchmark against the median, not the average.** A few very long cases would skew an average and make ordinary cases look early.
* **Repair timestamps only with evidence.** Anesthesia start matched OR start (median gap of 0 minutes), so it served as a second clock for repairs.
* **Keep long cases, don't delete them.** A long duration alone isn't proof of bad data, so cases over 12 hours stayed in silver and were left out of the analysis by rule.
* **Build gold at two grains.** A case table drives every KPI and a procedure table drives comparisons, so procedure percentages are never averaged into case totals.
* **Weight results by case, not by procedure.** Averaging per-procedure rates would overstate the miss rate (58.4% instead of 53.3%).
* **Require at least 30 cases per procedure, after testing it.** The lowest-volume quartile missed 61.5% of the time against 55.2% for the highest, so a higher floor would drop procedures for little gain.
* **No calendar table.** MOVER shifts dates per patient, so a date dimension would suggest trends the data can't support.

---

## ⚠️ Limitations

* No booked times, so each benchmark is the procedure's historical median.
* Cost rates are assumptions, not hospital actuals.
* 16.8% of cases with a usable duration fall outside the cohort, mostly low-volume procedures.
* Dates are privacy-shifted, so seasonal and weekday patterns can't be studied.
* Duration is room time (entry to exit), not surgery time alone.

---

## 🚀 Future Scope

* **Run it on live data:** load new cases daily from the EHR (in Epic: `OR_CASE`, `OR_LOG`, `OR_LOG_CASE_TIMES`) with incremental loads and Delta MERGE on case ID.
* **Measure true schedule accuracy:** compare booked duration with actual time once booked times are available.
* **Explain the variation:** break it down by ASA rating and anesthesia type, both already in the gold case table.
* **Harden the pipeline:** move quality checks into pipeline gates, add failure alerts and switch Power BI to Direct Lake.

---

## 📁 Project Structure

```
Operating-Room-Case-Duration-Variance-Analysis/
│── assets/                        # report and Fabric screenshots, demo
│── notebooks/                     # 01 bronze, 02 silver, 03 gold
│── powerbi/                       # Power BI project (PBIP)
│── index.html                     # live web dashboard
│── DATA_QUALITY_AND_LINEAGE.md    # cleaning, repairs and lineage
│── README.md
```

MOVER access requires a data use agreement, so **no patient-level data is stored in this repository**. The web dashboard is a fixed snapshot.

---

## 🧑‍💻 Author

**Thrinesh Vuribindi**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/thrineshv)
