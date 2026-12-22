# SiO₂ Dry Etch Process Optimization — SPC & DoE Study

A **Python-based simulation of a semiconductor dry-etch process** using Statistical Process Control (SPC) and Design of Experiments (DoE) to study process behavior and identify optimized operating conditions.

> **Project type:** Simulation-based study. Results represent simulated process data, not measurements from a real semiconductor fabrication facility.

## Overview

This project models a silicon dioxide (SiO₂) Reactive Ion Etching (RIE) process with simulated measurement noise and an unknown underlying response model.

The study follows three stages:

1. **Baseline SPC:** Evaluate process stability and capability.
2. **DoE and RSM:** Investigate process factors, fit a response surface model, and identify optimized settings.
3. **Verification SPC:** Evaluate the simulated process at the selected settings.

**Reported result:** Cpk improved from **1.22 to 1.70** following simulated process optimization.

## Process Description

| Parameter | Value |
|---|---|
| Process | SiO₂ dry etching using RIE |
| Response variable | Etch rate (nm/min) |
| Lower specification limit (LSL) | 85 nm/min |
| Upper specification limit (USL) | 125 nm/min |
| Capability target | Cpk ≥ 1.33 |
| Control chart | Individuals and Moving Range (I-MR) |

### Process Factors

| Factor | Symbol | Unit | Study range |
|---|---|---|---|
| Bias Power | x₁ | W | 12.8–50.0 |
| Chamber Pressure | x₂ | mTorr | 15.9–23.3 |
| RF Power | x₃ | W | 430.9–500.0 |
| CHF₃ Flow | x₄ | sccm | 135.6–172.0 |

The factor ranges define the operating window used in this simulation.

## Methodology

### 1. Baseline Statistical Process Control

The initial simulated operating conditions were:

- Bias Power: 35 W
- Chamber Pressure: 18 mTorr
- RF Power: 450 W
- CHF₃ Flow: 150 sccm

The baseline I-MR control chart was used to assess process stability, while process capability indices were used to evaluate performance against the specification limits.

**Baseline results**

| Metric | Value |
|---|---:|
| Mean etch rate | 90.5 nm/min |
| Cp | 4.07 |
| Cpk | 1.22 |
| Pp | 3.65 |
| Ppk | 1.09 |

The simulated baseline process was reported as statistically in control but not capable of meeting the selected Cpk target.

### 2. Design of Experiments and Response Surface Modeling

A face-centered Central Composite Design (CCD, α = 1) was used to study four process factors.

| Experimental stage | Runs | Purpose |
|---|---:|---|
| Full factorial and center points | 20 | Evaluate first-order effects and curvature |
| Axial points | 8 | Support second-order response modeling |
| **Total** | **28** | **Central Composite Design** |

The analysis used Response Surface Methodology (RSM) to investigate factor effects, interactions, and curvature. Non-significant terms were considered for removal during model refinement.

The reported analysis identified Bias Power, RF Power, and CHF₃ Flow as important factors in the fitted response model.

### 3. Selected Operating Conditions

The following settings were reported as the selected operating conditions from the optimization analysis.

| Factor | Selected setting |
|---|---:|
| Bias Power | 29.4 W |
| Chamber Pressure | 19.6 mTorr |
| RF Power | 482.8 W |
| CHF₃ Flow | 156.7 sccm |
| **Predicted etch rate** | **102.34 nm/min** |

The selected settings were evaluated in a subsequent simulated verification stage.

### 4. Verification and Capability Analysis

The verification stage monitored 15 simulated batches at the selected operating conditions.

| Metric | Baseline | Optimized |
|---|---:|---:|
| Mean etch rate | 90.5 nm/min | 98.9 nm/min |
| Cp | 4.07 | 2.45 |
| **Cpk** | **1.22** | **1.70** |
| Pp | 3.65 | 2.28 |
| Ppk | 1.09 | 1.59 |

The reported mean etch rate moved closer to the specification center of 105 nm/min. The reported Cpk increased by 0.48, from 1.22 to 1.70.

These values describe the simulation and should be validated against the generated data and analysis outputs before being interpreted as verified statistical results.

## Visualizations

The following plots can be included if the corresponding files are present in the repository.

### Baseline I-MR Control Chart

![Baseline I-MR Control Chart](plots/spc_phase1.png)

### Response Surface

![Response Surface: RF Power vs CHF₃ Flow](plots/rsm_heatmap.png)

### Verification I-MR Control Chart

![Verification I-MR Control Chart](plots/spc_phase2.png)

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Process simulation and data generation |
| NumPy | Numerical computation |
| pandas | Data handling |
| R and the `rsm` package | Experimental design and response surface analysis |
| Excel | Control charts and process capability analysis |

### Statistical Methods

- Statistical Process Control (SPC)
- Individuals and Moving Range (I-MR) control charts
- Process capability and performance indices: Cp, Cpk, Pp, Ppk
- Central Composite Design (CCD)
- Response Surface Methodology (RSM)
- Curvature and lack-of-fit testing
- Second-order model fitting
- Model refinement and process optimization

## Repository Contents

| File | Description |
|---|---|
| `process_sim.py` | Python process simulation |
| `DoE.csv` | Experimental design data |
| `DoE_skript` | DoE and response surface analysis script |
| `Control-Charts.xlsx` | Control charts and capability calculations |
| `contour-plot.png` | Response surface or contour visualization |
| `README.md` | Project documentation |

## Running the Simulation

### Requirements

- Python 3
- NumPy
- pandas
- Matplotlib
- SciPy
- openpyxl

Install the dependencies:

```bash
python -m pip install numpy pandas matplotlib scipy openpyxl
```

Run the simulation from the project directory:

```bash
python process_sim.py
```

**Note:** The R-based DoE analysis requires R and the appropriate packages, including `rsm`, if you intend to reproduce that analysis separately.

## Learning Objectives

This project explores how statistical methods can support semiconductor process engineering by:

- Evaluating process stability and capability.
- Studying the influence of multiple process parameters.
- Using experimental designs to investigate interactions and curvature.
- Modeling process responses and selecting candidate operating conditions.
- Comparing baseline and optimized simulated process performance.

## Limitations

This is a **software simulation**, not a physical RIE experiment. The reported optimum and capability improvements depend on the simulated response model, generated noise, experimental design, and statistical calculations. They do not establish improvements in a real semiconductor fabrication process.

The reported numerical results should be independently reproduced and checked before being treated as validated findings.

