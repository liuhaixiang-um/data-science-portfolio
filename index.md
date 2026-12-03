---
layout: page
title: Data Science Portfolio
---

MSc student at the University of Macau, building practical skills in data
analysis, reproducible research, and clear communication.

## About me

I am a graduate student at the University of Macau. My current focus is on
turning raw data into reproducible analyses and understandable stories: asking
a precise question, documenting the data and methods, and presenting findings
with visualizations that a non-specialist can read. I am currently completing
CISC7204, where this portfolio is part of my practice work.

## Technical skills

- **Programming:** Python (pandas, NumPy, scikit-learn, matplotlib)
- **Data work:** exploratory data analysis, data cleaning, descriptive
  statistics, feature comparison, cross-validation
- **Tools:** Git and GitHub, GitHub Pages, Jupyter/VS Code, Markdown, HTML
- **Practices:** reproducible environments (`requirements.txt`), documented
  workflows, version control, responsible data use

## Project showcase

### Predicting Hotel Booking Cancellation

**CISC7204 semester project, Class D Team 04**

**Research question:** How well can recorded booking characteristics predict
cancellations, and how well does a model trained with comparable fields
transfer to a different hotel dataset?

The team compared logistic regression, a decision tree and a random forest
using 36,275 bookings. We kept bookings with the same raw predictor values
together when splitting the data and selected the operating threshold before
evaluating the holdout. I coordinated the project and organised the archive,
including the notebook, data sources and checks used to reproduce the results.

![Holdout model comparison for F1, ROC-AUC and average precision](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/main/figures/02_holdout_model_comparison.png)

*Figure 1. Model scores on the fixed holdout of 7,254 bookings. The selected
random forest reached F1 0.792 and ROC-AUC 0.929.*

![Internal versus external performance of the reduced hotel cancellation model](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/main/figures/06_internal_vs_external.png)

*Figure 2. The same nine-feature model achieved ROC-AUC 0.795 on its internal
holdout and 0.676 on the external dataset of 119,390 bookings.*

**Limitation:** Both datasets are retrospective. Some predictors may only be
available after booking, and the external dataset counts no-shows as
cancellations. The transfer result shows why a hotel would need to test the
model on its own records before using its scores.

- **Project repository:** [Team 04 hotel cancellation project](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04)
- **Status:** Completed as a retrospective study

**Reproduce the results:** Open the [executed notebook](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/main/notebooks/01_project_rerun.ipynb) to review the saved figures and metrics. Follow the [setup and test-run guide](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04#5-setup) to install the pinned environment. From the repository root, run `python run_notebook.py` to replay the frozen results and `python verify_provenance.py` to check the data and result hashes.

### Iris Morphology: How Well Do Petal Measurements Separate Species?

**Research question:** How well do petal length and petal width separate
*Iris setosa*, *Iris versicolor*, and *Iris virginica*, and which measurements
are most discriminative?

**Visualization**

![Petal length vs. petal width by species](https://raw.githubusercontent.com/liuhaixiang-um/data-science-project/main/figures/petal_scatter.svg)

*Figure: Petal length vs. petal width, coloured by species.*

**What the visualization shows:** *Iris setosa* forms a completely isolated
cluster with short, narrow petals. *Iris versicolor* and *Iris virginica* lie
along a nearly linear band and are mostly separated, with a small overlap
around petal lengths of 4.5–5.0 cm. Petal length and petal width are strongly
correlated (r ≈ 0.96), and a depth-3 decision tree trained on these two
features reaches about 96% stratified 5-fold cross-validation accuracy. The
practical takeaway is that petal measurements carry most of the species signal
in this dataset, while sepal measurements are much less discriminative.

A second view of the same data shows the distribution of petal length by
species:

![Distribution of petal length by species](https://raw.githubusercontent.com/liuhaixiang-um/data-science-project/main/figures/petal_box.svg)

**Limitation:** the Iris dataset is small, balanced, and historical (150
flowers from one original collection), so this near-perfect separation is
evidence about this sample, not a general claim about all Iris populations.

- **Project repository:** [github.com/liuhaixiang-um/data-science-project](https://github.com/liuhaixiang-um/data-science-project)
- **Status:** Completed

## What is next

I plan to test the hotel model on records with verified booking-time fields
and compare operating thresholds using the costs of false alarms and missed
cancellations.
