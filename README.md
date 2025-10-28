# Scalable SMOTE Strategies for Imbalanced Big Data  
### Evaluating Local, Global, and Hybrid Approaches in PySpark

This repository presents scalable implementations of three Synthetic Minority Oversampling Techniques (SMOTE) designed for **imbalanced big data** processing using **Apache Spark (PySpark)**.  
The methods—**Global SMOTE**, **Local SMOTE**, and **Hybrid SMOTE**—are evaluated in terms of **classification performance** and **computational scalability**.

---

## Overview

Class imbalance is a major challenge in machine learning, particularly with large-scale datasets.  
Traditional oversampling methods such as SMOTE are often limited by memory and computational constraints.

This study introduces **distributed SMOTE implementations** that leverage PySpark’s parallelism to generate synthetic samples efficiently:

- **Global SMOTE:** Applies oversampling across the entire dataset globally.  
- **Local SMOTE:** Performs oversampling within localized data partitions.  
- **Hybrid SMOTE:** Combines the strengths of both local and global strategies to achieve balance and scalability.

---
