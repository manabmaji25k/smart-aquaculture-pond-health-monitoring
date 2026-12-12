# Smart Aquaculture Pond Health Monitoring & Early Warning System

## Project Overview

This project uses IBM SPSS Modeler to analyze aquaculture pond water quality and identify potential fish stress conditions. It applies K-Means Clustering to group pond health patterns and a C5.0 Decision Tree to predict potential fish stress events.

## Problem Statement & Objectives

Changes in water temperature, dissolved oxygen, pH, ammonia, and other water quality parameters can affect fish health. Identifying potentially risky pond conditions through multiple parameters can be challenging.

**Objectives:**
1. Analyze important pond water quality parameters.
2. Identify pond health patterns using K-Means Clustering.
3. Predict potential fish stress events using the C5.0 Decision Tree.
4. Identify important factors associated with fish stress.
5. Support early identification of potentially risky pond conditions.

## Repository Structure

```text
smart-aquaculture-pond-health-monitoring/
│
├── data/
│   └── Smart_Aquaculture_Pond_Health_Dataset_15000.csv
│
├── docs/
│   ├── Problem_Statement.pdf
│   └── Step_by_Step_Process.pdf
│
├── stream/
│   └── Smart_Aquaculture_Model.str
│
├── output/
│   ├── Distribution_Graph.png
│   └── Confusion_Matrix.png
│
└── README.md
```

## Dataset Description

- Dataset size: 15,000 records
- Number of fields: 22
- Domain: Aquaculture and pond health monitoring
- Format: CSV

The dataset contains pond water quality measurements, fish behaviour indicators, feeding information, and a target field named `Stress_Event_Confirmed`.

**Note:** This is a synthetically generated academic dataset and does not represent actual commercial fish pond measurements.

## IBM SPSS Modeler Workflow

The project uses the following nodes:

1. Var. File – Dataset Import
2. Type – Field Configuration
3. Data Audit – Data Quality Analysis
4. Derive – Oxygen Risk
5. Derive – Ammonia Risk
6. Derive – Temperature Risk
7. Derive – Fish Stress Indicator
8. Type – Derived Field Configuration
9. K-Means – Pond Health Clustering
10. Aggregate – Cluster Analysis
11. C5.0 – Decision Tree Modelling
12. Analysis – Model Evaluation
13. Matrix – Confusion Matrix
14. Table – Predicted Results
15. Distribution – Predicted Stress Event Visualization

## Model Results & Findings

The K-Means model identified three pond health clusters with different water quality patterns.

The C5.0 Decision Tree model was used to predict potential fish stress events.

The confusion matrix showed 14,999 correct predictions and 1 incorrect prediction on the dataset used for evaluation.

**Evaluation Note:** These results were obtained using the same dataset used for model development. They should not be interpreted as independent test performance.

## How to Run This Project

1. Download or clone this repository.
2. Open IBM SPSS Modeler.
3. Load the `.str` stream file.
4. Update the dataset file path if required.
5. Run the required nodes to view the analysis and results.

## Limitations

- The dataset is synthetic.
- Model performance has not been independently validated on a separate test dataset.
- The project is an academic demonstration and not a validated real-world fish health monitoring system.

## Author

**Manab Maji**

BBA Student

Academic Project – IBM SPSS Modeler
