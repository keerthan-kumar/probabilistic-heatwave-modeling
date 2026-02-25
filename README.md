# Probabilistic Heatwave Detection and Extreme Temperature Modeling

##  Overview

This project develops an end-to-end probabilistic framework to detect, model, and analyze extreme heatwave events using long-term climate time-series data. The approach combines Extreme Value Theory, Hidden Markov Models, and Bayesian hierarchical modeling to capture both the intensity and temporal persistence of heatwaves.

The objective is to move beyond traditional average-based analysis and instead focus on **rare extreme temperature events**, which are critical for climate risk assessment and early warning systems.

---

##  Dataset

### Source
- US Climate Data (USCRN & NCEP NARR)
- European heatwave datasets (Paris 2003, Moscow 2010)

### Time Range
- United States: **1979–2010**
- Focused months: **June–August (summer season)**

### Key Variable
- **TMAX** — Daily maximum temperature

### Data Processing
- Converted raw timestamps to datetime format
- Filtered summer months to isolate heatwave-prone periods
- Handled missing temperature values
- Generated exceedance features above extreme thresholds

The final dataset contains **30+ years of daily temperature observations**, enabling robust extreme-value analysis.

---

##  Methodology

The modeling pipeline consists of three major layers:

---

### 1️⃣ Heatwave Detection via Threshold Modeling

- Defined heatwave days using the **95th percentile** of daily maximum temperature.
- This percentile-based approach isolates the **top 5% extreme events**.
- Visualized temperature distribution to validate threshold selection.

**Why:** Standard statistical models fail to capture rare tail events.

---

### 2️⃣ Extreme Value Modeling (Generalized Pareto Distribution)

- Extracted temperature exceedances above the threshold.
- Fitted **Generalized Pareto Distribution (GPD)** using Maximum Likelihood Estimation.
- Estimated shape and scale parameters to model tail behavior.
- Compared empirical exceedances with theoretical GPD fit.

**Outcome:** Successfully characterized the severity distribution of extreme heat events.

---

### 3️⃣ Temporal Dynamics via Hidden Markov Model

- Modeled temperature regimes using a **2-state Gaussian Hidden Markov Model**:
  - State 0: Non-heatwave
  - State 1: Heatwave
- Estimated transition probabilities between states.
- Captured persistence and clustering behavior of heatwaves.

**Why:** Heatwaves exhibit strong temporal dependence rather than independent occurrences.

---

### 4️⃣ Bayesian Hierarchical Modeling

- Built a hierarchical Bayesian model using **PyMC**.
- Estimated:
  - Baseline heatwave intensity (α)
  - Temporal trend (β)
  - Random effects
  - Variance parameters
- Performed inference using **Metropolis-Hastings MCMC**.

**Diagnostics performed:**
- R-hat convergence check
- Highest Density Interval (HDI)
- Posterior distribution analysis

---

##  Results

- Identified a **statistically significant upward trend** in heatwave intensity across major U.S. cities.
- Verified that extreme temperature exceedances follow **Generalized Pareto tail behavior**.
- Detected strong **heatwave persistence** through Markov transition probabilities.
- Achieved strong Bayesian convergence with **R-hat < 1.01** across key parameters.
- Validated model fit using **Deviance Information Criterion (DIC)** and QQ diagnostics.

These findings demonstrate the effectiveness of probabilistic and state-dependent modeling for extreme climate events.

---

##  Tech Stack

**Languages**
- Python

**Libraries**
- NumPy  
- Pandas  
- SciPy  
- PyMC  
- ArviZ  
- hmmlearn  
- Matplotlib  

**Core Concepts**
- Extreme Value Theory (EVT)
- Bayesian Inference
- MCMC
- Hidden Markov Models
- Time-Series Analysis
- Probabilistic Modeling

---
