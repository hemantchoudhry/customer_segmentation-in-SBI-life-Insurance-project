# Credit Card Customer Segmentation with Unsupervised Learning

**Status:** Exploratory notebook project. This repository currently contains a credit-card customer dataset, a Jupyter notebook, and a clustered-data export.

## Important dataset clarification

Despite the repository's historical name and earlier description, the files in this repository are for **credit-card customer segmentation**, not verified SBI Life Insurance customer data. No affiliation with SBI Life or access to its customer records is claimed.

The dataset file is `credit_card_dataset.csv`. Verify and document its original public source, license, and permitted use before redistributing or relying on it in further work.

## Objective

Explore whether customers can be grouped by behavioural and account attributes using unsupervised learning, and examine whether the resulting groups are interpretable and useful for exploratory analysis.

## Current notebook

Open `Customer_Segmentation-final.ipynb` to inspect the existing workflow. The project has used standardisation, dimensionality reduction with PCA, and K-means clustering. Treat any cluster interpretation as exploratory rather than as validated customer personas or actionable financial recommendations.

## Suggested reproducibility workflow

1. Create a virtual environment and install the libraries used by the notebook.
2. Confirm dataset provenance, column definitions, missing values, and privacy/license terms.
3. Separate identifier columns from modelling features.
4. Apply preprocessing inside a documented pipeline.
5. Compare several cluster counts using silhouette score and Davies–Bouldin index, while recognising that internal metrics do not prove business usefulness.
6. Profile clusters using original-scale features and report uncertainty/limitations.
7. Record the random seed, package versions, and exact preprocessing choices.

## Key limitations to address

- Dataset source and license must be explicitly documented.
- Cluster labels are arbitrary and do not represent known customer types without external validation.
- PCA plots can help visualise structure but do not establish that clusters are meaningful.
- Recommendations should not be inferred from clusters without a defined product dataset, evaluation design, and validation.
- Avoid claims of deployment, real-time integration, or business impact unless implemented and measured.

## Research extensions

- Compare K-means with hierarchical clustering and DBSCAN using the same cleaned feature set.
- Evaluate stability across random seeds and bootstrap samples.
- Test sensitivity to scaling, outliers, and dimensionality reduction.
- Use cluster profiling and domain reasoning to explain failure cases.
- Add a concise experiment report with measured metrics and reproducible commands.

## Reproducibility

The current notebook is the primary entry point. A future revision should add a pinned `requirements.txt`, a clean script-based pipeline, and generated metric tables. No performance numbers are asserted in this README until they have been rerun and checked.

