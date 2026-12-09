# 🍕 PM4Py Process Mining Report — Pizzeria Mamma Mia

This repository documents a complete **process mining analysis** of takeaway pizza orders using **PM4Py** and the event log `Pizzeria_cut.csv`.  
The notebook (`notebook.ipynb`) is structured as Q1–Q5 and includes data profiling, process discovery, variant analysis, channel-level comparison, performance diagnostics, and conformance evaluation.

---

## 1) Executive Summary

The process contains **851 cases**, **6,541 events**, and **9 unique activities** across **3 trace variants**. The most important finding is that phone orders are the primary source of variability and delay.

- `Order by phone` contributes **570 cases (66.98%)** and includes rework in **192 cases**.
- `Order at the counter (shop)` contributes **281 cases (33.02%)** with a single consistent variant and no rework.
- The main bottleneck is the transition `Pizza arrives at customer -> Payment customer` with an average duration of **20.11 minutes**.
- The slowest variant is phone ordering with rework, averaging **65.14 minutes** per case.

---

## 2) Dataset and Event Log Scope (Q1)

### Input data

```text
Pizzeria_cut.csv
```

### Columns used

| Column | Description |
|---|---|
| `Case ID` | Unique order/case identifier |
| `Activity` | Activity in the process |
| `Complete Timestamp` | Event completion timestamp |
| `Variant` | Variant label |
| `Variant index` | Variant numeric index |
| `Automation` | Event-level automation attribute |

### Baseline statistics from notebook

| Metric | Value |
|---|---:|
| Number of cases | 851 |
| Number of events | 6,541 |
| Number of unique activities | 9 |
| Number of variants | 3 |
| Earliest timestamp | 2018-01-11 12:31:13 |
| Latest timestamp | 2018-10-18 22:26:07 |
| Minimum case duration | 120 sec (2 min) |
| Maximum case duration | 6,060 sec (101 min) |
| Missing values | None across all 6 columns |

Interpretation: the log quality is clean (no nulls), has broad temporal coverage, and already shows substantial variability between short and long cases.

---

## 3) Process Structure with Case Frequency (Q2)

The notebook builds a DFG with **100% activities** and **100% paths** using **Case Frequency** (unique-case count), then contrasts this with event frequency.

### Core structural findings

- Total included activities: **9**
- Total included directly-follows paths: **10**
- Activities appearing in **all 851 cases (100%)**:
	1. `Start preparing pizza`
	2. `Start baking pizza`
	3. `Baking pizza ready`
	4. `Payment customer`
- Start activities:
	- `Order by phone`: **570 cases (66.98%)**
	- `Order at the counter (shop)`: **281 cases (33.02%)**
- End activity:
	- `Payment customer`: **851 cases (100%)**

### Supporting visualization

![Q2 DFG Case Frequency](assets/images/07_f5541f73_1.png)

Interpretation: all cases converge on a common cooking-and-payment core, while only phone orders branch into route and delivery stages.

---

## 4) Variant Analysis (Q3)

There are **3 variants** confirmed by `pm4py.get_variants_as_tuples(df)`.

| Variant | Cases | Share | Events per Case | Total Events | Avg Duration |
|---|---:|---:|---:|---:|---:|
| Variant 1 — Phone (normal, no rework) | 378 | 44.42% | 8 | 3,024 | 41.70 min |
| Variant 2 — Counter order | 281 | 33.02% | 5 | 1,405 | 13.08 min |
| Variant 3 — Phone with rework | 192 | 22.56% | 11 | 2,112 | 65.14 min |

### Supporting visualization

![Q3 Variant Comparison](assets/images/10_bad9e302_1.png)

Interpretation:

- Variant 3 is the most expensive in time due to repeated loop:  
	`Start preparing pizza -> Start baking pizza -> Baking pizza ready`
- Variant 2 is the leanest path because it excludes delivery logistics and rework.
- Variant 1 and Variant 3 together explain why phone-based operations dominate total workload and delay distribution.

---

## 5) Channel Comparison: Phone vs Counter (Q4)

The notebook splits the log by start activity and compares structure, complexity, and performance.

### Quantitative comparison

| Metric | Order by phone | Order at the counter (shop) |
|---|---:|---:|
| Cases | 570 (66.98%) | 281 (33.02%) |
| Events | 5,136 (78.52%) | 1,405 (21.48%) |
| Variants | 2 | 1 |
| Unique activities | 8 | 5 |
| Rework cases | 192 (33.68% of phone cases) | 0 |
| Avg duration | 2,975.68 sec (49.59 min) | 784.70 sec (13.08 min) |
| Duration range | 780–6,060 sec | 120–1,380 sec |

### Transition-level insight

- Counter flow: `Baking pizza ready -> Payment customer` averages **38.6 sec**.
- Phone flow: payment happens after delivery, and `Pizza arrives at customer -> Payment customer` averages **1,206.8 sec (20.11 min)**.

### Supporting visualizations

Phone-order process model:

![Q4 Phone DFG](assets/images/13_db34d79d_1.png)

Counter-order process model:

![Q4 Counter DFG](assets/images/13_db34d79d_2.png)

Case duration distribution:

![Q4 Duration Distribution](assets/images/13_db34d79d_3.png)

Interpretation: the phone channel is operationally richer but significantly slower and more variable, mainly because of delivery and rework behavior.

---

## 6) Advanced PM4Py Outputs (Q5)

The notebook demonstrates advanced discovery and conformance capabilities using the full event log.

### Performance DFG (time perspective)

![Q5 Performance DFG](assets/images/16_5bf65803_1.png)

### Inductive Miner models

Petri Net:

![Q5 Petri Net](assets/images/16_5bf65803_2.png)

BPMN:

![Q5 BPMN](assets/images/16_5bf65803_3.png)

### Conformance quality metrics

| Metric | Value |
|---|---:|
| Fitness (`log_fitness`) | 1.0000 |
| Precision (TBR) | 0.8401 |
| Generalization (TBR) | 0.9573 |
| Simplicity | 0.8571 |

Interpretation:

- **Perfect fitness** means observed traces are fully replayable by the discovered model.
- **Good precision** indicates the model does not over-allow behavior excessively.
- **High generalization** suggests robust behavior coverage beyond exact seen traces.
- **High simplicity** indicates the model remains interpretable.

### Additional notebook findings

- Average case inter-arrival gap is about **7.92 hours**.
- `Automation` attribute pattern:
	- `B` appears on early/planning activities (`Order by phone`, `Order at the counter (shop)`, `Plan route`).
	- Execution and closing stages are dominated by `A`.

---

## 7) Main Business Conclusions

1. The biggest improvement opportunity is in the **phone-order channel**, especially post-delivery payment delay and rework loop reduction.
2. The **counter channel** can serve as a benchmark for a lean, stable flow.
3. If the business wants shorter cycle time, prioritize controls that reduce remake probability and shorten the delivery-to-payment interval.

---

## 8) How to Run

```bash
git clone https://github.com/kavinhibrizy/pm4py-pizza-store.git
cd pm4py-pizza-store
pip install pm4py pandas matplotlib notebook
jupyter notebook notebook.ipynb
```

> Ensure Graphviz is installed and `dot` is available in your system `PATH`.

---

## 9) Repository Structure

| File | Description |
|---|---|
| `notebook.ipynb` | Full analysis notebook (Q1–Q5) |
| `Pizzeria_cut.csv` | Event log dataset |
| `assets/images/` | Extracted notebook visualization outputs |
| `README.md` | Analysis report summary |

---

**Repository:** [kavinhibrizy/pm4py-pizza-store](https://github.com/kavinhibrizy/pm4py-pizza-store)
