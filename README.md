# Airline-Planning-after-flight-disruption-using-AMPL-
Optimization project solving resource allocation using Gurobi (Python) and AMPL. Covers LP/MIP modelling, alpha &amp; beta sensitivity analysis, and a maintenance cost extension. Includes cross-verification between solvers, parameter sweeps, and visualizations. Built for coursework in Operations Research / Mathematical Optimization.

# ✈️ Airline Disruption Recovery — Optimization with Gurobi & AMPL

A course assignment solving the **Airline Planning After Flight Disruption** problem using integer programming. Implemented in both **Gurobi (gurobipy)** and **AMPL (amplpy)**, with a maintenance cost extension and sensitivity analyses.

---

## 📌 Problem Overview

Weather disruptions (snowstorms, icy runways, heavy rain) force airlines to rapidly decide which flights to operate or cancel — minimising revenue loss while respecting disrupted airport capacities.

This project models that decision using binary integer programming on real flight rotation data from a French airline (1 July 2006), sourced from the **ROADEF 2009 challenge**.

---

## 🗂️ Project Structure

| Part | Description |
|------|-------------|
| **Part A** | Original Gurobi (`gurobipy`) implementation |
| **Part B** | AMPL re-implementation via `amplpy` |
| **Part C** | Extension with aircraft maintenance costs |

---

## 🧮 Model Summary

### Decision Variables
- `x[a,f] ∈ {0,1}` — 1 if aircraft `a` operates flight `f`
- `y[a,f1,f2] ∈ {0,1}` — 1 if aircraft `a` flies directly from `f1` to `f2`

### Objective
Minimise total revenue lost from cancelled flights:
```
min Σ (1 - x[a,f]) · r[f]
```

Extended in Part C to include a maintenance penalty:
```
min Σ (1 - x[a,f]) · r[f]  +  β · Σ m[a,f] · x[a,f]
```

### Constraints
- **Flow constraints** — each aircraft departs its source once, arrives at sink once, flow balance at intermediate nodes
- **Link constraint** — flight active only when traversed in routing
- **Airport capacity** — departures and arrivals bounded by `α × normal capacity`

---

## 📊 Dataset

- **Source:** ROADEF 2009 Disruption Management Challenge (Amadeus)
- **Date:** Flight rotations for 1 July 2006 (French airline)
- **Files used:** `flight_rotations_2006-07-01.csv`, `starting_positions.csv`, `ending_positions.csv`, `flight_itineraries.csv`
- Top 4 airports selected via NetworkX degree ranking

---

## 🔍 Key Results

### Cross-Verification (α = 0.5)

| Model | Revenue Loss | Flights Operated |
|-------|-------------|-----------------|
| Gurobi (Part A) | $0.5611M | 51 |
| AMPL (Part B) | $0.5611M | 51 |
| **Difference** | **< $1** | **0** |

✅ AMPL re-implementation confirmed correct.

### Alpha Sensitivity (Part B)

| α | Effect |
|---|--------|
| 0.1 | Severe disruption — few flights, huge loss |
| 0.5 | Moderate — ~half cancelled (default) |
| 1.0 | No disruption — all flights operate, zero loss |

Revenue loss decreases monotonically as α increases.

### Beta Sensitivity (Part C, α = 0.5)

| β | Revenue Loss | Maint. Cost | Obj. Value |
|---|-------------|-------------|------------|
| 0.0 | $0.56M | $0.10M | $0.56M |
| 0.5 | $0.56M | $0.10M | $0.61M |
| 1.0 | $0.56M | $0.10M | $0.66M |

At high β, only flights where recovered revenue clearly exceeds maintenance cost are operated.

---

## 🛠️ Tech Stack

- Python, Jupyter Notebook
- `gurobipy` — Part A solver
- `amplpy` — Part B & C solver (AMPL interface)
- `networkx` — airport graph construction
- `matplotlib` — sensitivity visualisations

---
