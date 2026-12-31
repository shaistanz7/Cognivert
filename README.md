# Cognivert

### Investigating Graph-Enhanced Knowledge Tracing for Student Performance Prediction

## Overview

Cognivert is an AI/ML research project that investigates whether modelling relationships between learning concepts using a knowledge graph can improve the prediction of students' future responses.

The project compares traditional and deep learning approaches to knowledge tracing with a graph-aware approach.

## Research Question

Does explicitly modelling relationships between knowledge components improve prediction of students' future responses?


## Planned Research Approach

Cognivert will investigate three approaches to knowledge tracing:

1. **Bayesian Knowledge Tracing (BKT):** A probabilistic model that estimates a student's mastery of individual knowledge components.

2. **Deep Knowledge Tracing (DKT):** A deep learning approach that uses students' interaction histories to predict future responses.

3. **Graph-Aware Knowledge Tracing:** An approach that incorporates relationships between knowledge components using a knowledge graph.

## Dataset

The project will initially use the ASSISTments educational dataset, which contains student interactions with mathematics questions.

## Evaluation

The models will be evaluated using:

- Area Under the ROC Curve (AUC)
- Log Loss

Student-level separation between training and testing data will be used to reduce data leakage.

## Scope and Limitations

### In Scope
- Exploring and preprocessing educational interaction data.
- Implementing BKT and DKT baseline models.
- Building a graph-aware knowledge tracing approach.
- Comparing model performance using AUC and Log Loss.
- Investigating whether knowledge graph relationships improve prediction.

### Limitations
- The initial dataset focuses on mathematics education.
- Results may not generalize to other subjects or learning environments.
- Graph-based modelling may not necessarily outperform the baseline models.
- The project evaluates predictive performance, not actual improvement in student learning.