# Differential Leveling in Python

Automated reduction, arithmetic verification, and closing adjustment of differential leveling field observations using Python, pandas, NumPy, and Jupyter Notebooks.

This project implements both standard surveying reduction methods in separate, self-contained notebooks backed by a single shared dataset, demonstrating that independent workflows converge on identical reduced levels to millimeter precision (3 decimal places).

## Methods Implemented

* **Height of Plane of Collimation (HPC) Method** — [`hpc_method.ipynb`](./hpc_method.ipynb)  
  Computes the instrument line-of-sight height (`HPC`) at each setup, derives initial reduced levels (`IRL`) for intermediate sights, change points, and the closing benchmark, applies cumulative closing adjustments (`Adj`), and outputs final reduced levels (`FRL`).
* **Rise and Fall Method** — [`rise_and_fall_method.ipynb`](./rise_and_fall_method.ipynb)  
  Compares consecutive staff readings within each setup to record elevation changes as `Rise` or `Fall`, updates `IRL` sequentially across all stations, applies cumulative closing adjustments (`Adj`), and outputs `FRL`.

Both notebooks share the same closing adjustment across the 3 instrument setups and run the standard surveying arithmetic checks in a summary table (`misclose_table`).

## Project Structure

```text
differential-leveling/
├── sample-data/
│   └── levels.csv                # Shared 9-station synthetic leveling field book (BS, IS, FS)
├── hpc_method.ipynb              # Height of Plane of Collimation reduction & checks
├── rise_and_fall_method.ipynb    # Rise and Fall reduction & checks
├── .gitignore                    # Excludes IDE and Jupyter checkpoint files
└── README.md
```

## Sample Dataset & Results

The included [`sample-data/levels.csv`](./sample-data/levels.csv) file is a synthetic 9-station field book spanning 3 instrument setups and 2 change points (`P2` and `P4`), designed with a balanced mix of **4 rises and 4 falls** across intermediate sights, change points, and the closing foresight.

* **Starting benchmark (`BM1`):** `100.000 m`
* **Known closing benchmark (`BM2`):** `99.516 m`
* **Computed misclose:** `-0.006 m` (`99.510 m − 99.516 m`)
* **Adjustment per setup (3 setups):** `+0.002 m` cumulative per setup

| Station | HPC (m) | Rise (m) | Fall (m) | IRL — Both Methods (m) | Adj (m) | FRL — Both Methods (m) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| BM1 | 101.850 | — | — | 100.000 | 0.000 | 100.000 |
| P1 | — | 0.530 | — | 100.530 | 0.002 | 100.532 |
| P2 (CP) | 100.560 | — | 1.090 | 99.440 | 0.002 | 99.442 |
| P3 | — | — | 0.565 | 98.875 | 0.004 | 98.879 |
| P4 (CP) | 101.980 | 0.745 | — | 99.620 | 0.004 | 99.624 |
| P5 | — | 0.545 | — | 100.165 | 0.006 | 100.171 |
| P6 | — | — | 0.825 | 99.340 | 0.006 | 99.346 |
| P7 | — | 0.695 | — | 100.035 | 0.006 | 100.041 |
| BM2 | — | — | 0.525 | 99.510 | 0.006 | 99.516 |

### Arithmetic Verification Checks

$$\sum \text{BS} - \sum \text{FS} = 5.330 - 5.820 = -0.490\text{ m}$$

$$\sum \text{Rise} - \sum \text{Fall} = 2.515 - 3.005 = -0.490\text{ m}$$

$$\text{Last IRL} - \text{First IRL} = 99.510 - 100.000 = -0.490\text{ m}$$

All three checks agree identically, and both notebooks match at every station.

## Tools & Technologies

* **Python**
* **pandas** (tabular field book processing & 3-decimal-place display formatting)
* **NumPy** (column summations for arithmetic checks)
* **Jupyter Notebook**
* **Git & GitHub**

## Planned Improvements

* Add explicit input validation (`else` guard) to flag malformed CSV rows (such as duplicate readings in the same row or blank entries).
* **Longitudinal profile plotting:** Plot an elevation profile chart with `matplotlib` to visualize rises, falls, and terrain changes across stations.
* **Report-ready exports:** Export the reduced level book and arithmetic check table directly to CSV or Excel for quick use in survey reports.
* **Reusable Python module:** Refactor the shared reduction, tolerance-check, and adjustment logic into a standalone `.py` script so new field books can be processed from the terminal without editing a notebook.

## Author

**Asachia Gabriel Ayorigo**  
BSc. Geomatic Engineering, Kwame Nkrumah University of Science & Technology
