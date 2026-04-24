# Scalable SMOTE Strategies for Imbalanced Big Data  
### Evaluating Local, Global, and Hybrid Approaches in PySpark

This repository presents scalable implementations of three Synthetic Minority Oversampling Techniques (SMOTE) designed for **imbalanced big data** processing using **Apache Spark (PySpark)**.  
The methods—**Global SMOTE**, **Local SMOTE**, and **Hybrid SMOTE**—are evaluated in terms of **classification performance** and **computational scalability**.

---

## Overview

Class imbalance is a major challenge in machine learning, particularly with large-scale datasets.  
Traditional oversampling methods such as SMOTE are often limited by memory and computational constraints.

This study introduces **distributed SMOTE implementations** that leverage PySpark’s parallelism to generate synthetic samples efficiently:

- **Global SMOTE:** Generates synthetic samples based on the entire minority class distribution  
- **Local SMOTE:** Uses clustering and local interpolation to preserve structural information 
- **Hybrid SMOTE:** Integrates both global and local techniques for a balance between accuracy and scalability

---

## Results

- Experiments were conducted across varying data sizes and partition configurations:

- Each method shows distinct strengths depending on scale and configuration

- Hybrid SMOTE consistently demonstrates the best balance between classification metrics and runtime efficiency

- All methods maintain computational efficiency through distributed processing

## Key Insights

- Scalable oversampling is feasible in distributed environments without sacrificing model quality

- The choice of strategy depends on dataset size, partition structure, and latency requirements

- Hybrid SMOTE provides the most robust and generalizable solution for real-world deployments
