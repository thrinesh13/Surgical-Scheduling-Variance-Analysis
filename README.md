<div align="center">

# Surgical Scheduling Variance Analysis

**How accurately are surgeries booked, what does the variation cost, and where should a hospital act first?**

![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-0F6CBD?style=flat-square)
![OneLake](https://img.shields.io/badge/OneLake-1B8A9A?style=flat-square)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square)
![Spark SQL](https://img.shields.io/badge/Spark_SQL-E25A1C?style=flat-square)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-6B5B95?style=flat-square)

[**▶ Open the live dashboard**](https://thrinesh13.github.io/Surgical-Scheduling-Variance-Analysis/) &nbsp;·&nbsp; [Data quality and lineage](DATA_QUALITY_AND_LINEAGE.md) &nbsp;·&nbsp; [Power BI project](powerbi/)

<sub>The dashboard runs in the browser. No sign-in or Power BI license needed.</sub>

</div>

---

Hospitals book every surgery with an estimated duration, but rarely check how accurate those estimates are. The data needed to check them sits in messy, untrusted extracts.

This project builds a **governed medallion architecture pipeline in Microsoft Fabric** that turns those extracts into a **self-serve Power BI report**, sizes the cost of case-time variation, and ranks the procedures to review first.

![Power BI dashboard overview](assets/report-overview.png)

---

## At a Glance

| | |
|---|---|
| **Built** | An end-to-end Fabric Lakehouse pipeline and interactive Power BI report, refreshed in a single orchestrated run |
| **Found** | 53.3% of cases miss their benchmark by more than 30 minutes, a $15.8M to $27.1M yearly cost exposure |
| **Recommended** | Fix bookings procedure by procedure, starting with the 133 that drive 53.6% of the variation |

---

## 1. The Problem

Operating room time costs about [$36 to $37 per minute](https://pubmed.ncbi.nlm.nih.gov/29490366/), so a booking miss in either direction is expensive:

* **Long cases** delay the cases that follow and push staff into overtime.
* **Early finishes** leave a staffed room unused.

Checking booking accuracy should be routine, but the raw case data wasn't ready for it:

| Data issue | What it looked like |
|---|---|
| **Scattered** | 4 separate extracts: patients, history, procedure events, complications |
| **Untrustworthy** | 1,366 duplicate rows, duplicate case IDs, 13 broken timestamps, procedure names that merge several operations |
| **Not repeatable** | One-off spreadsheets can't be refreshed, audited or traced |

**Data:** [MOVER](https://doi.org/10.24432/C5VS5G), de-identified surgical data from UC Irvine Medical Center. 65,728 surgical records narrowed to **48,118 cases** across **418 procedure types** over **5.75 years**.

---

## 2. The Solution: Medallion Architecture on Microsoft Fabric

### Why Fabric

* **One platform:** ingestion, cleaning, modeling and reporting run in one Fabric workspace, with no hand-offs between tools.
* **One copy of the data:** OneLake stores every layer as open Delta tables and can hold structured, semi-structured and unstructured data, so new sources such as scheduling or staffing data can land in the same place.
* **Business-ready output:** raw extracts become cleansed, validated, modeled tables the report uses directly.
* **Always current:** the report refreshes only after the SQL endpoint finishes syncing, and the pipeline can be scheduled daily, so decisions never rest on stale numbers.

```mermaid
flowchart LR
    A[OneLake Files<br/>4 raw CSVs, ~1.88M rows] --> B[(Bronze<br/>stored as received)]
    B -->|PySpark| C[(Silver<br/>cleaned, one row<br/>per surgery)]
    C -->|Spark SQL| D[(Gold<br/>analytics-ready<br/>tables)]
    D --> E[SQL analytics<br/>endpoint]
    E --> F[Power BI<br/>semantic model<br/>and report]
```

| Layer | Role |
|---|---|
| **Bronze** | All 4 extracts loaded as text, never edited |
| **Silver** | Cleansed case table: deduplicated, timestamps repaired, one row per surgery |
| **Gold** | Case fact table (48,118 rows) and procedure baseline table (418 rows) |
| **Power BI** | Star schema semantic model with DAX measures for timing, room hours and cost |

A **Fabric Data Pipeline** orchestrates ingestion, transformation, endpoint sync and model refresh as one job.

### Governance built in

* **Automated:** no manual steps between source files and report.
* **Traceable:** core report fields trace back to their source columns through Fabric lineage and the data lineage doc.
* **Flagged, not hidden:** every timestamp repair, suspect ID and combined procedure name carries a flag. The one record that couldn't be repaired was excluded, not guessed.
* **Reconciled:** row counts checked at every layer, and totals tie out across gold tables (2,600,928 minutes).

**Notebooks:** [01 Bronze](notebooks/01_bronze_ingest.ipynb) · [02 Silver](notebooks/02_silver_patient_information.ipynb) · [03 Gold](notebooks/03_gold.ipynb) · **Docs:** [Data quality and lineage](DATA_QUALITY_AND_LINEAGE.md)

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

## 3. The Power BI Report: Self-Service Analytics

The scheduling committee can answer its own questions without requesting a new analysis each time:

* **How big is the problem?** Cases, minutes and dollars at a glance.
* **Which procedures miss by more than 30 minutes, or by more than an hour?** Change the threshold and the view updates.
* **What needs attention now?** Set Review focus to Prioritize and the table lists those procedures with a suggested action.
* **Is a procedure unpredictable, or just high volume?** The review scatter separates the two.

<details>
<summary><b>Watch the dashboard demo</b></summary>
<br>

![Dashboard demo](assets/dashboard-demo.gif)

</details>

---

## 4. Key Findings

**1. Case times vary widely, even within the same procedure.**
53.3% of cases finish more than 30 minutes from their procedure's benchmark.

**2. The variation runs in both directions.**
29.7% of cases finish late and 23.6% finish early. Late cases delay the next case and early cases leave staffed rooms unused, so adding the same buffer to every booking can't fix both.

**3. The variation adds up to a significant cost exposure.**
7,539 room hours a year, worth $15.8M to $27.1M.

**4. One-third of procedures drive more than half of the variation.**
133 of 418 procedures account for 53.6% of it.

**5. Some of the variation comes from how procedures are named.**
207 procedure names combine more than one operation. They are flagged for clinical coding review, since one benchmark can't fairly cover cases of different scope.

| Review group | Procedures | Share of cases | Share of variation | Room hours a year |
|---|---:|---:|---:|---:|
| **Prioritize** (high variation, often misses) | **133** | **38.0%** | **53.6%** | **4,039** |
| Exposure (high variation, usually on time) | 76 | 39.7% | 29.4% | 2,214 |
| Variability (low variation, often misses) | 76 | 6.6% | 8.0% | 601 |
| Monitor (low on both) | 133 | 15.7% | 9.1% | 685 |

*High and low are measured against the typical procedure. Dollars are a scenario range, not a confirmed loss.*

---

## 5. Recommendations

**Focus first, fix the bookings, then track the results.**

1. **Start with the Prioritize group.** Use the report's Review focus filter to work through these 133 procedures first.
2. **Book each procedure from its own benchmark,** instead of adding the same buffer to every case, so late finishes drop without leaving more rooms unused.
3. **Split combined procedure names** with the clinical coding team, so each benchmark covers cases of the same scope.
4. **Judge variation relative to case length.** Add a percentage tolerance next to the 30-minute rule, since 30 minutes matters more on a 1-hour case than a 5-hour one.
5. **Make the report part of a regular scheduling review.** As new data is loaded, it shows whether variation and cost exposure fall after booking changes.

---

## 6. Next Steps

*Proposed extensions, not part of the current build.*

1. **Run it on live data.** Load new cases daily from the EHR (in Epic: `OR_CASE`, `OR_LOG`, `OR_LOG_CASE_TIMES`) instead of a one-time extract.
2. **Measure true schedule accuracy.** Compare booked duration with actual time once booked times are available.
3. **Explain the variation.** Break it down by ASA rating and anesthesia type, both already in the gold case table.

<details>
<summary><b>Production design</b></summary>
<br>

| Area | Built now | Production |
|---|---|---|
| **Load** | Full reload of CSV extracts | Daily incremental load by watermark |
| **Silver** | Rebuilt each run | Delta MERGE on case ID, so late corrections update in place |
| **Quality checks** | Inside notebooks | Pipeline gates that stop a bad batch before gold |
| **Orchestration** | On demand | Scheduled daily, with failure alerts |
| **Power BI** | Import mode | Direct Lake |

</details>

---

## 7. Limitations

* **No booked times,** so each benchmark is the procedure's historical median.
* **Cost rates are assumptions,** not hospital actuals.
* **16.8% of cases with a usable duration fall outside the cohort,** mostly low-volume procedures.
* **Dates are privacy-shifted,** so seasonal and weekday patterns can't be studied.
* **Duration is room time** (entry to exit), not surgery time alone.

---

## Key Decisions

<details>
<summary><b>Data engineering</b></summary>
<br>

* **Evidence-based repairs:** anesthesia start matched OR start (median gap 0 minutes), so it served as a second clock for repairs.
* **Long cases kept, not deleted:** a long duration alone isn't proof of bad data. Cases over 12 hours stayed in silver and were left out of the analysis cohort by rule.
* **Two gold grains:** procedure percentages are never averaged into case totals.
* **No calendar table:** MOVER shifts dates per patient, so a date dimension would suggest trends the data can't support.

</details>

<details>
<summary><b>Analysis</b></summary>
<br>

* **Median benchmark:** a few very long cases would skew an average and make ordinary cases look early.
* **Case weighting:** averaging per-procedure rates would overstate misses (58.4% vs. 53.3%).
* **Tested 30-case floor:** the lowest-volume quartile missed 61.5% of the time against 55.2% for the highest, so a higher floor would drop procedures for little gain.

</details>

---

## How to Run It

1. Request [MOVER](https://doi.org/10.24432/C5VS5G) access under its data use agreement.
2. Create a Fabric Lakehouse with bronze, silver and gold schemas.
3. Upload the 4 CSVs to Lakehouse Files.
4. Run the notebooks in `notebooks/` in order, or through a Data Pipeline.
5. Open `powerbi/OR_Scheduling_Reliability.pbip` and point it to your SQL analytics endpoint.

---

## Project Structure

```
Surgical-Scheduling-Variance-Analysis/
│── assets/                       # screenshots and demo
│── notebooks/                    # 01 bronze, 02 silver, 03 gold
│── powerbi/                      # Power BI project (PBIP)
│── index.html                    # live web dashboard
│── DATA_QUALITY_AND_LINEAGE.md
│── README.md
```

No patient-level data is stored in this repository. The web dashboard is a fixed snapshot.

---

## Author

**Thrinesh Vuribindi**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/thrineshv)
