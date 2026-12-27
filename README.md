# FDA Medical Device Recall Research (2013–2025)

### Exploratory Natural Language Processing of FDA Medical Device Recalls: Software-Related Trends and the Influence of Repeated Recall Descriptions

**Author:** Brooke Martin  
**Affiliation:** Biomedical Engineering, Arizona State University  
**Project Type:** Independent Undergraduate Research  
**Research Period:** December 2026

## Project Overview

This independent research project investigates historical medical device recall patterns, software-related terminology, and the applicability of unsupervised natural language processing to FDA medical device enforcement reports.

The study examines 36,321 recall records spanning 2013 through 2025, with particular emphasis on the influence of repeated recall descriptions and analytical unit selection.

## Research Objectives

- Investigate historical medical device recall trends.
- Examine software-related keyword prevalence.
- Identify recurring textual patterns through unsupervised machine learning.
- Evaluate the influence of repeated recall descriptions on clustering outcomes.
- Compare record-level and event-level analytical approaches.

## Methodology

- FDA openFDA API data retrieval
- Data cleaning and preprocessing
- Exploratory data analysis
- Keyword-based text analysis
- Unigram and bigram frequency analysis
- TF-IDF vectorization
- K-means clustering
- Silhouette score evaluation
- Text deduplication and comparative model analysis

## Key Findings

- Analyzed 36,321 medical device recall records.
- Identified 36,272 usable recall descriptions.
- Approximately 62.63% of usable descriptions represented repeated occurrences of existing text.
- Event-level software keyword prevalence increased from 6.48% in 2013 to 12.33% in 2025.
- Deduplication reduced the largest cluster's proportion from approximately 59.1% to 34.2%.
- The refined model identified a cluster with 99.38% software keyword prevalence.
- Both clustering models demonstrated weak overall cluster separation.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Scikit-learn, Requests, Joblib, Google Colaboratory, and the openFDA API.

## Repository Contents

- `manuscript/` — Research manuscript
- `notebooks/` — Computational research notebook
- `figures/` — Research visualizations
- `results/` — Analytical outputs
- `data/` — Dataset documentation and available research data
- `requirements.txt` — Python dependencies

Larger research files and supplementary materials will be archived through Zenodo.

## Reproducibility

The computational notebook documents the data retrieval, preprocessing, exploratory analysis, machine learning, and model comparison procedures.

Install the required Python libraries using:

`pip install -r requirements.txt`

The notebook was developed in Google Colaboratory. File-loading cells may require adjustment when running in a local Python environment.

## Limitations

This research is exploratory. Recall counts do not represent device failure rates, keyword matches are not validated software failure classifications, and clustering outcomes should not be interpreted as definitive engineering failure categories.

## Research Manuscript and Citation

The research manuscript is available in the manuscript directory.

**DOI:** To be added following Zenodo registration.

This work is independently conducted and has not undergone formal peer review.

## Data Source

U.S. Food and Drug Administration — openFDA Device Enforcement Reports

https://open.fda.gov/apis/device/enforcement/

## AI Assistance

ChatGPT was used to assist with research planning, code development, debugging, methodological discussion, and manuscript preparation. The author conducted the computational experiments and assumes responsibility for the research content.
