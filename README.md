# HCAHPS-Patient-Analysis
Multi-year analysis of HCAHPS patient experience survey data (2015–2023) to drive hospital accreditation models, assist state health administrations, and inform evidence-based healthcare policy.
National Healthcare Quality Commission: 
Patient Experience & Quality Analytics Welcome to the official repository of the Patient Experience and Quality Analytics department under the National Healthcare Quality Commission.This project centers around processing, analyzing, and extracting actionable insights from the Hospital Consumer Assessment of Healthcare Providers and Systems (HCAHPS) survey data collected over a nine-year period from 2015 to 2023. By understanding patient perspectives on post-discharge care, this repository provides data-driven support for hospital accreditation, state health administration tracking, and macro-level healthcare policy formulation.

 Project Overview
The National Healthcare Quality Commission ensures that hospitals across the United States maintain rigorous standards of patient care. The HCAHPS survey serves as a primary tool for evaluating healthcare quality from the patient's perspective. This repository houses the data pipelines, analytical frameworks, and visualization tools designed to transform nine years of raw survey responses into strategic intelligence.

Key Objectives
Hospital Accreditation Support: Build quantitative baselines and benchmarking tools to assist in evaluating hospital performance for accreditation purposes.State Health Administration Assistance: Provide localized dashboards and reports to help state-level healthcare administrators identify regional care gaps and trends.Policy Formulation: Develop predictive models and trend analyses to guide federal and state authorities in drafting effective healthcare quality guidelines.

Dataset Specifications 
Data Source:
Official HCAHPS survey results (administered to patients post-discharge).Temporal Scope: 9 Years of historical records spanning from 2015 to 2023.
Core Metrics Evaluated:
Communication with nurses and doctors Responsiveness of hospital staff Cleanliness and quietness of the hospital environment Discharge information and care transitions Overall hospital rating and willingness to recommend

├── data/                  # Standardized and processed data layers (omitting PII)
├── notebooks/             # Exploratory Data Analysis (EDA) by fiscal year loops
├── src/
│   ├── ingestion/         # Scripts for automated survey data aggregation
│   ├── processing/        # Data cleaning, normalization, and quality validation
│   └── analytics/         # Accreditation scoring algorithms and trend forecasting
├── dashboards/            # Configuration files for state administration UI tools
├── docs/                  # Methodological whitepapers and policy drafting insights
└── README.md              # Project documentation and setup guide
