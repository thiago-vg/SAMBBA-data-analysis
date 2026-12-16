# Mass-dependent optical behavior of carbonaceous aerosols in Amazonian biomass-burning plumes

[![Issues](https://img.shields.io/github/issues/thiago-vg/SAMBBA-data-analysis)](https://github.com/thiago-vg/SAMBBA-data-analysis/issues)
[![Downloads](https://img.shields.io/github/downloads/thiago-vg/SAMBBA-data-analysis/total)](https://github.com/thiago-vg/SAMBBA-data-analysis/releases)

This repository contains the scripts developed for the manuscript:

> **Mass-dependent optical behavior of carbonaceous aerosols in Amazonian biomass-burning plumes**

*Manuscript in preparation.*

---

# Overview

This repository contains the workflow developed to process, analyze, and visualize observations collected during the **South American Biomass Burning Analysis (SAMBBA)** aircraft campaign.

The workflow combines airborne measurements of aerosol chemical composition, optical properties, and ancillary atmospheric variables to investigate the relationships between aerosol composition and the light scattering and absorption properties of biomass-burning aerosols.

The repository includes scripts for data downloading, preprocessing, quality assessment, statistical characterization, and machine-learning-based analysis. Multiple Linear Regression (MLR) and Random Forest (RF) approaches are used to investigate aerosol optical responses, identify the most influential predictors, and evaluate the concentration dependence of aerosol optical properties.

Additional analyses assess the robustness of the estimated optical responses through flight-level sensitivity tests, alternative weighting approaches, hyperparameter optimization, and comparisons between Partial Dependence Plots (PDPs) and Accumulated Local Effects (ALE).

---

# Repository structure

```text
.
├── README.md
├── data
│   └── Download_files_all_sambba_edited.ipynb
│
└── processing and output
    ├── flights_io_commented.py
    ├── flight_processing_commented.py
    │
    ├── Flight_plot_example.ipynb
    ├── Flight_track_plot.ipynb
    │
    ├── Raw_data_analysis.ipynb
    ├── Summary_stats_v2.ipynb
    │
    ├── RF_MLR_comparison.ipynb
    ├── RF_tunning.ipynb
    ├── RF_and_PDP_v3.ipynb
    ├── RF_and_PDP_weighting_sensitivity.ipynb
    ├── RF_and_PDP_LOFO.ipynb
    └── RF_and_PDP_reanalysis_ALE_and_sythetic_control.ipynb
```

---

# Prerequisites

These scripts were developed using the **Pangeo Notebook** Docker image.

- https://hub.docker.com/r/pangeo/pangeo-notebook
- https://www.pangeo.io/

Ensure Docker is installed before running the notebooks.

---

# Installation

1. Pull the Docker image:

```bash
docker pull pangeo/pangeo-notebook:latest
```

2. Run the container:

```bash
docker run -p 8888:8888 -v $(pwd):/home/jovyan/work --rm pangeo/pangeo-notebook
```

3. Clone the repository:

```bash
git clone https://github.com/thiago-vg/SAMBBA-data-analysis.git
cd SAMBBA-data-analysis
```

4. Open JupyterLab at `http://localhost:8888`.

---

# Scripts and workflow

The scripts are organized according to their main analytical purpose. The recommended execution sequence is described below.

## 1. Data download

**`data/Download_files_all_sambba_edited.ipynb`**

Downloads the SAMBBA airborne campaign datasets from the CEDA Archive and organizes the files into the directory structure required by the subsequent processing and analysis scripts.

## 2. Data preprocessing

**`processing and output/flights_io_commented.py`**

Identifies and matches the files corresponding to each research flight across the different instrument datasets.

**`processing and output/flight_processing_commented.py`**

Loads, quality-controls, and harmonizes measurements from the FAAM core dataset, AMS, SP2, nephelometer, and PCASP.

These Python modules provide the common data-processing functions imported by the analysis notebooks.

## 3. Exploratory analysis and flight visualization

**`Flight_plot_example.ipynb`**

Provides examples of flight-level data visualization, including vertical profiles and the temporal evolution of selected aerosol and atmospheric variables. These plots support the inspection of the harmonized SAMBBA observations.

**`Flight_track_plot.ipynb`**

Generates spatial representations of the aircraft flight tracks, providing geographical context for the airborne measurements and their distribution across the Amazon and Cerrado regions.

## 4. Raw-data quality assessment

**`Raw_data_analysis.ipynb`**

Investigates the quality, consistency, and observational coverage of the original SAMBBA measurements.

The analysis includes:

- Nephelometer operating conditions, including sample relative humidity, flow, temperature, and pressure.
- Synchronization and harmonization of measurements from the different onboard instruments.
- Evaluation of observational support across organic aerosol (OA) concentration ranges.
- AMS measurement uncertainty assessment and quality-control filtering.
- Evaluation of the impact of uncertainty-based filtering on high aerosol-loading observations.

This notebook provides the diagnostic assessment supporting the data-selection criteria adopted in the subsequent analyses.

## 5. Summary statistics

**`Summary_stats_v2.ipynb`**

Processes and harmonizes the SAMBBA flight measurements and calculates descriptive statistics for the aerosol physicochemical and optical properties.

The notebook combines observations from the selected research flights and generates summary tables containing sample counts, means, standard deviations, and concentration percentiles. It also characterizes the chemical composition of the sampled aerosol through the mass fractions of the measured chemical species.

The resulting statistics provide an overview of the observational dataset used in the subsequent statistical modelling.

## 6. MLR and Random Forest comparison

**`RF_MLR_comparison.ipynb`**

Compares Multiple Linear Regression (MLR) and Random Forest (RF) approaches for predicting aerosol scattering, absorption, and extinction.

The analysis includes:

- Model training and predictive performance evaluation.
- Comparison of R², RMSE, and mean bias error (MBE).
- Assessment of MLR regression coefficients and HC3 robust standard errors.
- Flight-level bootstrap analysis of MLR coefficient uncertainty.
- Leave-One-Flight-Out (LOFO) sensitivity analysis of MLR coefficients.
- Variance Inflation Factor (VIF) assessment of multicollinearity among chemical predictors.
- Comparison of predictive performance across different predictor configurations.

## 7. Random Forest hyperparameter tuning and LOFO validation

**`RF_tunning.ipynb`**

Investigates the impact of hyperparameter optimization on Random Forest predictive performance using nested flight-level cross-validation.

The analysis compares the baseline RF configuration (600 trees) with optimized models for three predictor configurations and three optical response variables: scattering, absorption, and extinction.

The analysis includes:

- Hyperparameter optimization using GridSearchCV.
- Inner three-fold grouped cross-validation (GroupKFold).
- Outer Leave-One-Flight-Out (LOFO) validation.
- Comparison of baseline and optimized RF predictive performance.
- Evaluation of R², RMSE, and MBE for individual held-out flights.
- Assessment of predictor-range coverage between training and testing observations.
- Analysis of flight-specific and aggregated performance differences.

This notebook evaluates whether hyperparameter optimization improves model performance and generalization across independent research flights.

## 8. Random Forest modelling and Partial Dependence analysis

**`RF_and_PDP_v3.ipynb`**

Investigates the relationships between aerosol chemical composition, contextual variables, and optical properties using Random Forest regression and Partial Dependence Plots (PDPs).

The analysis includes:

- RF model training using different combinations of aerosol chemical and contextual predictors.
- Predictive performance evaluation for scattering, absorption, and extinction.
- Feature importance analysis.
- Manual PDP calculations for selected aerosol predictors.
- Estimation of central (P5–P95) and upper-tail (P75–P95) PDP slopes.
- Flight-level bootstrap assessment of PDP slope uncertainty.
- Comparison of aerosol optical responses across predictor configurations.

## 9. PDP weighting sensitivity analysis

**`RF_and_PDP_weighting_sensitivity.ipynb`**

Investigates the sensitivity of RF-derived PDP slopes to alternative weighting approaches based on between-tree prediction variability.

Four regression approaches are compared:

- Ordinary Least Squares (OLS).
- Inverse-standard-deviation weighting.
- Inverse-variance weighting.
- Capped inverse-variance weighting.

The analysis evaluates the resulting slope estimates, fitting uncertainties, and weight distributions. Additional diagnostics quantify the effective number of PDP grid points contributing to the weighted regressions and assess the potential influence of highly weighted concentration intervals.

## 10. Flight-level sensitivity and LOFO validation

**`RF_and_PDP_LOFO.ipynb`**

Evaluates the robustness of RF-derived aerosol optical responses and model predictions to variability between individual research flights.

Two complementary approaches are implemented:

- **PDP-based LOFO sensitivity:** Evaluates changes in PDP curves and their corresponding slopes when individual research flights are excluded from the PDP reference dataset while keeping the original RF models fixed.
- **Predictive LOFO cross-validation:** Retrains RF models while excluding one entire research flight at a time, using the excluded flight as an independent test dataset.

The notebook also evaluates the incremental predictive contribution of carbon monoxide (CO) and investigates the stability of RF feature importance across the different held-out flights.

## 11. ALE–PDP comparison and synthetic control experiment

**`RF_and_PDP_reanalysis_ALE_and_sythetic_control.ipynb`**

Provides additional methodological analyses to investigate the interpretation and robustness of RF-derived aerosol optical responses.

Two complementary analyses are performed:

- **ALE–PDP comparison:** Compares Partial Dependence Plots (PDPs) and Accumulated Local Effects (ALE) for selected aerosol predictors and optical responses. Central and upper-tail slopes are estimated, and differences between the two approaches are quantified using slope comparisons, correlation, and error metrics.
- **Synthetic linear control experiment:** Generates synthetic aerosol optical responses with known linear predictor–response relationships and evaluates whether RF models and their PDP-derived slopes can recover the imposed relationships under different predictor configurations.

These analyses assess the influence of predictor correlations on marginal response interpretation and investigate potential limitations of RF-based PDP slope estimation.

---

# Data sources

The analyses use airborne observations collected during the **SAMBBA aircraft campaign (September 2012)**.

The original datasets are available through the **CEDA Archive**.

Additional ancillary datasets include:

- **MODIS (2012) MCD12C1 Land Cover Type product.**

  Available through [NASA Earthdata](https://www.earthdata.nasa.gov/data/catalog?keyword=MCD12C1).

---

# Workflow

The following diagram summarizes the main processing and analysis workflow implemented in the repository.

```mermaid
graph TD;

A["Download_files_all_sambba_edited.ipynb"] --> B["flights_io_commented.py"];

B --> C["flight_processing_commented.py"];

C --> D["Flight_plot_example.ipynb"];
C --> E["Flight_track_plot.ipynb"];

C --> F["Raw_data_analysis.ipynb"];
C --> G["Summary_stats_v2.ipynb"];

C --> H["RF_MLR_comparison.ipynb"];
C --> I["RF_tunning.ipynb"];
C --> J["RF_and_PDP_v3.ipynb"];

J --> K["RF_and_PDP_weighting_sensitivity.ipynb"];
J --> L["RF_and_PDP_LOFO.ipynb"];
J --> M["RF_and_PDP_reanalysis_ALE_and_sythetic_control.ipynb"];
```

---

# Citation

If you use these scripts in your research, please cite:

> **Mass-dependent optical behavior of carbonaceous aerosols in Amazonian biomass-burning plumes**

*Manuscript in preparation.*

Once the manuscript is published, the citation and DOI will be updated.

---

# Contact

Questions, suggestions, and contributions are welcome through [GitHub Issues](https://github.com/thiago-vg/SAMBBA-data-analysis/issues).
