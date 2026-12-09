# 🍕 PM4Py Process Mining — Pizzeria Mamma Mia Event Log

This project analyzes a takeaway pizza ordering process using **PM4Py** on `Pizzeria_cut.csv`.  
The main notebook (`notebook.ipynb`) covers event-log profiling, process discovery, variant analysis, channel comparison, performance bottlenecks, and conformance checking.

## ✨ At a Glance

| Metric | Value |
|---|---:|
| Cases | 851 |
| Events | 6,541 |
| Unique activities | 9 |
| Trace variants | 3 |
| Min case duration | 2 minutes |
| Max case duration | 101 minutes |

## 📊 Notebook-Generated Visualizations

Below are the actual visual outputs extracted from `notebook.ipynb`.

### Q2 — DFG (100% Activities, 100% Paths, Case Frequency)

![Q2 DFG Case Frequency](assets/images/07_f5541f73_1.png)

### Q3 — Variant Comparison Chart

![Q3 Variant Comparison](assets/images/10_bad9e302_1.png)

### Q4 — Channel Comparison (`Order by phone` vs `Order at the counter (shop)`)

**Phone-order process model (DFG):**

![Q4 Phone DFG](assets/images/13_db34d79d_1.png)

**Counter-order process model (DFG):**

![Q4 Counter DFG](assets/images/13_db34d79d_2.png)

**Case duration distribution:**

![Q4 Duration Distribution](assets/images/13_db34d79d_3.png)

### Q5 — Advanced PM4Py Models and Performance Views

**Performance DFG (mean transition time):**

![Q5 Performance DFG](assets/images/16_5bf65803_1.png)

**Petri Net (Inductive Miner):**

![Q5 Petri Net](assets/images/16_5bf65803_2.png)

**BPMN (Inductive Miner):**

![Q5 BPMN](assets/images/16_5bf65803_3.png)

### Variant complexity overview

| Variant | Cases | Share | Events/Case | Avg Duration |
|---|---:|---:|---:|---:|
| Variant 1 — Phone (normal) | 378 | 44.42% | 8 | 41.70 min |
| Variant 2 — Counter | 281 | 33.02% | 5 | 13.08 min |
| Variant 3 — Phone + rework | 192 | 22.56% | 11 | 65.14 min |

## 🔍 Key Findings

- **Longest path:** Variant 3 is the slowest flow due to repeated cooking steps (*rework*).
- **Main bottleneck:** `Pizza arrives at customer -> Payment customer` averages ~20.11 minutes.
- **Most frequent channel:** Phone orders dominate (66.98%) and drive most process variability.
- **Consistent channel:** Counter orders are simpler (single variant, no rework).

## 🧱 Dataset

Expected input file:

```text
Pizzeria_cut.csv
```

Used columns:

| Column | Description |
|---|---|
| `Case ID` | Unique order identifier |
| `Activity` | Process activity name |
| `Complete Timestamp` | Event completion time |
| `Variant` | Variant label |
| `Variant index` | Variant numeric index |
| `Automation` | Event automation attribute |

## 🛠️ Methods Used in Notebook

1. Event-log exploration and statistics.
2. DFG discovery with **Case Frequency** and 100% activity/path coverage.
3. Variant and rework analysis.
4. Comparison of `Order by phone` vs `Order at the counter (shop)`.
5. Performance DFG, Petri Net, BPMN, and conformance metrics (fitness, precision, generalization, simplicity).

## 🚀 Run Locally

```bash
git clone https://github.com/kavinhibrizy/pm4py-pizza-store.git
cd pm4py-pizza-store
pip install pm4py pandas matplotlib notebook
jupyter notebook notebook.ipynb
```

> Ensure Graphviz is installed and `dot` is available in your system `PATH`.

## 📁 Repository Structure

| File | Description |
|---|---|
| `notebook.ipynb` | Main analysis notebook |
| `Pizzeria_cut.csv` | Event log dataset |
| `README.md` | Project documentation |

## ✅ Conformance Quality Snapshot

| Metric | Value |
|---|---:|
| Fitness (`log_fitness`) | 1.0000 |
| Precision (TBR) | 0.8401 |
| Generalization (TBR) | 0.9573 |
| Simplicity | 0.8571 |

---

**Repository:** [kavinhibrizy/pm4py-pizza-store](https://github.com/kavinhibrizy/pm4py-pizza-store)
