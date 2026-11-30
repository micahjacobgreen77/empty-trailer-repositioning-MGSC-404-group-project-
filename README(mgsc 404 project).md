# Empty Trailer Repositioning in a Shared Trailer Pool

**MGSC 404 – Foundations of Decision Analytics · McGill University, Desautels Faculty of Management · Project 2, Group 4**

Micah Green · Henry Huang · Michael Raposo · Sabina Frankova · Elena Hanusova

A mixed-integer program, solved with Gurobi, that decides **which empty trailers to move, when, and with which tractor** so that every shipment in a shared trailer pool is served at the lowest total cost. An independent checker re-verifies every plan without trusting the solver.

| | Nearest-empty baseline | Our Gurobi plan |
|---|---:|---:|
| **Total weekly cost** | $277,779 | **$165,705** |
| Saving | | **−$112,074 (−40.3%)** |
| Excess empty-trailer hours | 5,919 | 176 (−97%) |
| Status | | OPTIMAL, gap 0, solved in ~4 s |

---

## Contents

1. [The problem](#1-the-problem)
2. [The data](#2-the-data)
3. [Approach](#3-approach)
4. [Mathematical model](#4-mathematical-model)
5. [Results](#5-results)
6. [Penalty analysis](#6-penalty-analysis)
7. [Independent feasibility checker](#7-independent-feasibility-checker)
8. [Recommendations](#8-recommendations)
9. [Assumptions and limitations](#9-assumptions-and-limitations)
10. [Repository structure](#10-repository-structure)
11. [How to run](#11-how-to-run)

---

## 1. The problem

In **drop-and-hook** trucking, a driver drops an empty trailer at a shipper's yard and leaves; the trailer is loaded later, without a tractor waiting. This only works if an empty trailer is already parked at the facility before loading starts.

In a **shared trailer pool**, any empty can cover any shipment, but freight is directionally imbalanced. Loaded trailers flow from plants toward stores, so empties pile up downstream and run short upstream. A network can have enough trailers in total and still miss loads because the trailers are in the wrong yards.

Trailers cannot move themselves. A tractor–driver pair, based at a home depot, must drive to the trailer, hook it, tow it, drop it and return home, all within its shift, driving and duty limits and the facilities' opening hours. Once an empty is ready, a separate carrier loads it, hauls it to the destination and unloads it; only then is it a usable empty again, at the destination.

**The decision:** choose the empty movements and the tractors that perform them so that every shipment is served exactly once, at minimum total cost:

- bobtail (tractor-only) distance
- empty-towing distance
- tractor duty time (waiting counts)
- empty-move fees
- fixed loaded-service charges
- penalties for late readiness and for empties above a yard's allowance

**Physical yard capacity can never be exceeded**, and a penalty can never make a trailer available before it arrives.

## 2. The data

| | Main file (evaluation) |
|---|---|
| Facilities | 24, with varying opening hours (some open 24 h) |
| Depots | 4 (tractor-only, never hold trailers) |
| Tractor–driver pairs | 32, each with its own shift, driving and duty limits and rates |
| Trailers | 96, all empty at the start |
| Shipments | 168 on Days 1–7 |
| Horizon | 10 days (Days 0–9), modelled in 960 quarter-hour steps |
| Late penalty | $60–$120 per hour, by shipment |
| Excess-empty penalty | $20 per trailer-hour above the yard's allowance |

Each yard has three counts that must be tracked separately:

- **Usable empties**: can be promised to a shipment or hooked for a move.
- **Physical empties**: what the empty-trailer allowance counts.
- **Yard occupancy**: every trailer in the yard, including those being loaded or unloaded. It must stay within capacity.

A development file (8 facilities, 12 tractors, 24 shipments, hard deadlines and allowances) was used for testing.

## 3. Approach

```mermaid
flowchart LR
    A[Excel workbook] --> B[Module 1<br/>Data and time]
    B --> C[Module 2<br/>Candidate tours]
    C --> D[Module 3<br/>Gurobi MIP]
    D --> E[Exported plan<br/>tours, moves, shipments, costs]
    E --> F[Independent checker]
    A --> F
    A --> G[Nearest-empty baseline]
    G --> F
```

Before Gurobi runs, Python computes four things:

1. **Candidate tours.** Every legal tractor shift with one or two empty moves: depot → bobtail → hook → tow → drop → (second move) → depot. A tour is kept only if the tractor returns by the earlier of shift end and depot closing, hooks and drops only while facilities are open (waiting outside counts as duty), and stays within its driving and duty limits. Each tour is priced at that tractor's own rates.
2. **Move timing.** Each move has a hook start, drop start and drop end. An empty becomes usable only at drop end, not when the tractor arrives.
3. **Shipment coverage options.** Each shipment can get its empty from stock already at the origin, or from the empty dropped by one specific move. On the main file an empty may be up to 12 hours late, with the penalty built into the option's cost.
4. **Shipment timelines.** For every possible ready time, loading start, carrier departure, destination service start and release are recomputed, respecting opening hours at both ends. A late empty pushes everything downstream later.

Because every rule that concerns a single tour or shipment is enforced while building these sets, every option Gurobi sees is already legal. Gurobi's job is to choose the cheapest combination that keeps every yard feasible over time.

## 4. Mathematical model

### Sets and variables

| Symbol | Meaning |
|---|---|
| $G$, $J$, $T$ | facilities (24), shipments (168), quarter-hour steps (960) |
| $R$ | candidate tours (138,930) |
| $M$ | moves inside candidate tours (201,990) |
| $W$ | coverage options (146,043); $W_j$ = options of shipment $j$, $W^m$ = options using move $m$'s empty |
| $z_r \in \{0,1\}$ | 1 if tour $r$ is driven |
| $x_w \in \{0,1\}$ | 1 if a shipment is covered by option $w$ |
| $U_{g,t}, P_{g,t}, L_{g,t} \ge 0$ | usable empties, physical empties, loaded trailers in yard $g$ at step $t$ |
| $E_{g,t} \ge 0$ | empties above the allowance |

### Objective

$$
\min \sum_{r \in R} c_r z_r \;+\; \sum_{w \in W} lc_w x_w \;+\; \sum_{g \in G}\sum_{t \in T} 0.25\,\beta_g E_{g,t} \;+\; K
$$

Tour cost (bobtail, towing, duty, fees) + late penalties + excess-empty charges over the whole horizon (including closed hours) + the fixed loaded-service charges $K$ = $86,815, identical in every plan.

### Constraints

| # | Constraint | Rule enforced |
|---|---|---|
| (1) | $\sum_{w \in W_j} x_w = 1 \quad \forall j$ | every shipment served exactly once |
| (2) | $\sum_{w \in W^m} x_w \le z_{r(m)} \quad \forall m$ | a moved empty exists only if its tour runs, and serves at most one shipment |
| (3) | $\sum_{r \in R_{k,d}} z_r \le 1 \quad \forall k, d$ | one shift per tractor per day |
| (4) | $U_{g,t} = U_{g,t-1} + \Delta U_{g,t}(z,x),\; U_{g,t} \ge 0$ | no trailer used before it is there |
| (5) | $P_{g,t} = P_{g,t-1} + \Delta P_{g,t}(z,x)$ | physical empties balance |
| (6) | $L_{g,t} = L_{g,t-1} + \Delta L_{g,t}(x)$ | trailers being loaded or unloaded |
| (7) | $P_{g,t} + L_{g,t} \le cap_g$ | physical yard capacity, always hard |
| (8) | $E_{g,t} \ge P_{g,t} - allow_g$ | excess empties, charged in the objective |

The $\Delta$ terms are the events at each yard: a hook start removes a usable empty, the tractor's departure removes a physical one, a drop start adds a physical empty and the drop end adds a usable one (unless it is promised); loading turns an empty into a loaded trailer, and release turns it back into a usable empty at the destination. Because each option uses its own times, a late option automatically delays loading, the loaded trip and the release. On the development file, (8) becomes the hard limit $P_{g,t} \le allow_g$ and no late options exist.

### Candidate limits (main file)

To keep the model solvable, the candidate set was limited:

| Limit | Value |
|---|---|
| Departure times | every 1 h (two-move tours every 2 h) |
| Pickup facilities per drop | 6 nearest by lane distance |
| Tractors kept per identical tour | 3 cheapest (same depot, day, route and times) |
| Second drop of a two-move tour | one of the 2 nearest yards to the first drop, in either direction |
| Second pickup | the first drop yard itself (a chain) or one of the 6 nearest sources |
| Move options | drop from 6 h before to 12 h after the deadline (earlier drops count as stock) |
| Own-stock options | from the deadline to 12 h late, every 15 min |

A zero gap therefore means **optimal over these candidate tours**, not a proven global optimum. Without the limits, the candidate set would grow to millions of tours.

## 5. Results

**Solver:** Gurobi 13.0.3, MIPGap 10⁻⁴, TimeLimit 3,600 s. The model has 377,133 variables (284,973 binary) and 182,669 constraints. Status **OPTIMAL**, gap 0, solved in about 4 seconds; building the candidate tours in Python takes about two minutes.

### Cost and service against the baseline

| Main file | Nearest-empty baseline | Gurobi plan | Difference |
|---|---:|---:|---:|
| Bobtail | $32,268.03 | $29,020.27 | −$3,247.76 |
| Empty towing | $18,993.59 | $24,317.51 | +$5,323.92 |
| Duty time | $20,131.00 | $19,945.00 | −$186.00 |
| Empty-move fees | $1,186.00 | $1,567.00 | +$381.00 |
| Late penalty | $0.00 | $515.00 | +$515.00 |
| Excess-empty penalty | $118,385.00 | $3,525.00 | −$114,860.00 |
| Loaded-service charges (fixed) | $86,815.00 | $86,815.00 | $0.00 |
| **Total cost** | **$277,778.62** | **$165,704.78** | **−$112,073.84 (−40.3%)** |
| Repositioning cost (total − loaded service) | $190,963.62 | $78,889.78 | −58.7% |

| Service and activity | Baseline | Gurobi plan |
|---|---:|---:|
| Shipments ready by the deadline | 168 / 168 | 164 / 168 (4 late, 6.0 h in total) |
| Excess empty-trailer hours | 5,919.25 | 176.25 |
| Empty moves / tractor shifts | 76 / 76 | 100 / 78 |
| Two-move tours | 0 | 22 |
| Shipments covered by an empty already at the origin | 92 | 100 (28 starting + 72 released) |
| Bobtail km / empty-towing km | 30,693 / 12,074 | 27,748 / 16,144 |
| Bobtail share of tractor km | 71.8% | 63.2% |

Both plans were accepted by the independent checker.

### Where the saving comes from

**Almost the entire saving is the excess-empty charge (−$114,860).** The baseline only reacts to shipments, so empties released by loads accumulate in downstream yards with small allowances and it pays $118,385 in excess charges. The model treats yard balance as part of the decision: of its 100 moves, 68 deliver an empty that a later shipment uses and 32 move surplus empties out of over-full yards.

That costs more towing and move fees, but the model **chains moves**. In 22 two-move tours, the tractor hooks a second empty where it dropped the first, which cuts bobtail by $3,248 (2,945 km) and lowers the bobtail share of tractor kilometres from 71.8% to 63.2%.

> The plan exports 164 shipments labelled "own stock" because an empty dropped more than 6 h before the deadline is counted as stock. Matching trailers between the moves and shipments sheets gives the true count: 100 shipments use an empty already at the origin, and 68 use a moved empty.

### Where it does not save

Service is slightly worse: four shipments (J012, J080, J126, J134) are ready late, 6 h and $515 in total, against none in the baseline. These delays are deliberate trade-offs.

**Example – shipment J012 (F04 → F24, deadline Day 1, 16:00):**

| Step | If ready on time | Plan (ready 30 min late, $30 fee) |
|---|---|---|
| Loading starts | Day 1 16:00 | Day 1 16:30 |
| Carrier leaves F04 | Day 1 17:15 | Day 1 17:45 |
| Drop + unloading starts at F24 | Day 1 20:30 | Day 2 06:00 (F24 closes at 22:00) |
| Release at F24 | Day 1 21:45 | Day 2 07:15 |
| Physical empties at F24 overnight (allowance 5) | 6 for 9.5 h (≈ $190 excess) | 5 |

A $30 late fee avoids about $190 of excess charges.

### Example tour: one shift covers two loads

Tractor **T16** (depot D04), Day 0:

| Time | Activity |
|---|---|
| 06:00 | Leaves depot D04 without a trailer |
| 08:15–08:30 | Hooks empty TR_F21_01 at F21 |
| 08:30–10:45 | Tows it to F20 |
| 10:45–11:00 | Drops it at F20; usable at 11:00 |
| 11:00–11:15 | Hooks a second empty, TR_F20_03, at F20 (chain, no bobtail) |
| 11:15–13:30 | Tows it to F01 |
| 13:30–13:45 | Drops it at F01; it later covers shipment J006 (due Day 1, 12:00) |
| 13:45–16:15 | Returns to D04 |

Driving 9.25 h ≤ 11, duty 10.25 h ≤ 14, home by 16:15 ≤ 18:00.
Cost = 343 km × $1.18 + 306 km × $1.44 + 10.25 h × $28 + 2 × $12 = **$1,156.38**.

## 6. Penalty analysis

A MIP has no shadow prices, so we re-solved the main file with the penalty rates scaled in the objective and recomputed each plan's cost at the workbook rates.

| Objective uses | Total at workbook rates | vs base | Late hours | Excess trailer-h | Moves | Shifts |
|---|---:|---:|---:|---:|---:|---:|
| Workbook rates | $165,704.78 | – | 6.0 | 176.25 | 100 | 78 |
| Excess rate × 0 | $256,889.42 | +$91,185 | 36.75 | 5,841.25 | 59 | 58 |
| Excess rate × 2 | $165,955.58 | +$251 | 4.75 | 137.25 | 100 | 80 |
| Late rate × 0.5 | $166,459.31 | +$755 | 37.0 | 221.25 | 94 | 77 |
| Late rate × 2 | $166,068.67 | +$364 | 0.5 | 176.0 | 101 | 79 |

All runs OPTIMAL (Excess × 2: gap 0.0068%, within the 0.01% tolerance).

- **The excess charge drives the plan.** If the model ignores it, it stops clearing yards, makes only 59 moves, and the real cost jumps to $256,889, close to the baseline. Doubling it changes little, so the plan already captures most of the value of yard clearing.
- **The late rate controls the service level.** Halving it raises lateness to 37 h; doubling it brings lateness down to 0.5 h for only $364 more (+0.2%). Because costs are so flat, management can choose the service level almost freely.

## 7. Independent feasibility checker

The checker reads **only the workbook and the exported plan**. It shares no code with the model and never looks at a solver status, because a constraint could be missing from the model. From the plan it rebuilds:

- every tractor's timeline: shift and depot hours, opening hours, driving and duty limits, one shift per day, one trailer at a time, home depot
- every trailer's location over time: hooked only where it is and once it is free, never in two activities at once
- each shipment's ready time, loading, loaded trip and release, recomputed from the actual ready time
- the three yard counts every quarter hour: usable empties, physical empties and occupancy
- the cost by component, compared with what the plan claims

On the main file it separates **permitted, correctly charged** late hours and excess-empty hours from actions that are **still forbidden**, such as exceeding yard capacity or using a trailer before it arrives.

The Gurobi plan was **ACCEPTED** in 0.12 s, recomputing the same $165,704.78 total.

### Tests

Each broken plan is a copy of a valid plan with one deliberate change.

| Test plan | Expected | Checker | Reason given |
|---|---|---|---|
| Development file: valid plan from the model | Accept | ACCEPTED | no violation |
| Development file: tour given to T07, which already drives that day | Reject | REJECTED | T07 double-booked |
| Development file: move delivering J019's empty runs one day later | Reject | REJECTED | missed deadline |
| Development file: valid plan, F03 capacity lowered to 3 | Reject | REJECTED | yard over capacity |
| Main: valid plan (late hours and excess charged) | Accept | ACCEPTED | permitted, charged |
| Main: J152's empty 1 h late, penalty and later release charged | Accept | ACCEPTED | permitted, charged |
| Main: same late drop, release left at its on-time value | Reject | REJECTED | wrong loaded-trip times |
| Main: same late drop, no late penalty charged | Reject | REJECTED | penalty misreported |
| Main: 16 idle trailers sent to F13, excess penalty paid | Reject | REJECTED | over physical capacity |
| Main: move hooks a trailer that is at another yard | Reject | REJECTED | trailer not at that yard |

**10 / 10 tests pass.**

## 8. Recommendations

1. **Plan empties around yard balance, not only around shipments.** Most of the cost of a shipment-driven rule is excess empties at downstream yards. Moving surplus empties out of yards with small allowances is where the money is.
2. **Use empties already in place and chain moves.** Reusing released trailers and hooking a second empty where the first is dropped cut bobtail kilometres by 2,945.
3. **Set the late rate to the service level you want.** At current rates the model accepts a few short, deliberate delays; doubling the rate gives near-perfect service for about $364. The remaining $3,525 of excess charges suggests more allowance or space at the small yards would pay off.

## 9. Assumptions and limitations

- **Static week.** Every shipment is known in advance. Delays or new loads would require re-solving, for example with a rolling horizon.
- **Deterministic times.** Drive, loading and unloading times are exact.
- **Limited candidate set.** The main-file optimum is over the limited candidate tours, so a better plan might exist outside them.
- **Bounded lateness.** Late readiness is capped at 12 hours; delays are chosen by the model and charged at each shipment's rate.

## 10. Repository structure

```
.
├── MGSC_404_Group_4_Model.ipynb         # data, tours, Gurobi model, penalty analysis, baseline
├── MGSC_404_Group_4_Checker.ipynb       # independent checker and its tests
├── MGSC_404_Group_4_Report.pdf          # full report with formulation and appendix
├── MGSC_404_Group_4_Presentation.pdf    # slides
├── data/
│   ├── project2_main.xlsx               # evaluation instance
│   └── project2_simplified.xlsx         # development instance
└── results/                             # plans written by the notebooks
```

**Model notebook**

| Step | Contents |
|---|---|
| 1 | Read the workbook and build shipment timelines (Module 1) |
| 2 | Build and price the candidate tours (Module 2) |
| 3 | Gurobi model and plan export (Module 3) |
| 4 | Solve the main file; cost breakdown, status, gap, runtime |
| 5 | Penalty analysis (four re-solves) |
| 6 | Nearest-empty baseline and side-by-side comparison |

**Nearest-empty baseline rule** (no solver, fully reproducible):

1. Take shipments in deadline order (ties by shipment ID).
2. If a free empty is at the origin by the deadline, use it with no move (the one free longest, then lowest trailer ID).
3. Otherwise try source facilities from nearest to farthest by lane distance (ties by facility ID), their empties in the order they became free (ties by trailer ID), days from the deadline day back to Day 0, and tractors in ID order with no tour that day. Take the first combination that obeys every tractor and yard rule and drops by the deadline. One move per shift.
4. Main file only: if nothing drops in time, take the combination with the smallest lateness (up to 12 h) and charge the penalty.

Excess empties are never managed by the rule, only charged.

## 11. How to run

**Requirements**

- Python 3 with `pandas`, `numpy`, `openpyxl` and `gurobipy`
- A Gurobi licence. The main model (377k variables) exceeds the size limit of the free licence that ships with `pip install gurobipy`; a free [academic licence](https://www.gurobi.com/academia/academic-program-and-licenses/) works.

**Steps**

1. Clone the repository and keep the folder layout above: the notebooks next to `data/` and `results/`.
2. Run `MGSC_404_Group_4_Model.ipynb` top to bottom. It writes `results/plan_main.xlsx`, the four penalty-analysis plans and `results/baseline_main.xlsx`. Building the tours takes about two minutes; each solve takes a few seconds.
3. Run `MGSC_404_Group_4_Checker.ipynb`. It checks `results/plan_main.xlsx` and runs the test suite, saving the results to `results/checker_tests.xlsx`. The development-file tests run only if `results/plan_simplified.xlsx` is present.

Both notebooks are saved with their outputs, so every result above can be read on GitHub without running anything.

---

*Built for MGSC 404 at McGill University, Fall 2026. Solver: Gurobi Optimizer 13.0.3.*
