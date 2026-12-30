# Fashion Recommendation System

A Content-Based Fashion Recommendation System built using AI and Machine Learning algorithms on the Amazon Review Data (2018) dataset.

## Overview

This project implements a fashion recommendation engine that suggests clothing and accessory products based on item attributes such as title, description, category, brand and features. It uses **Content-Based Filtering (CBF)** as the core approach, combining six different algorithms to generate accurate recommendations.

## Algorithms Used

| Algorithm | Purpose |
|-----------|---------|
| **TF-IDF + Cosine Similarity** | Finds similar products by comparing text features |
| **K-Nearest Neighbours (KNN)** | Neighbourhood-based item recommendations |
| **Naïve Bayes** | Product category prediction from descriptions |
| **Logistic Regression** | Purchase prediction (binary classification) |
| **Linear Regression (Ridge)** | Star rating prediction |
| **Hybrid Ensemble** | Weighted combination of all algorithm outputs |

## Dataset

- **Source:** [Amazon Review Data (2018)](https://nijianmo.github.io/amazon/index.html) by Jianmo Ni, UCSD
- **Category:** Clothing, Shoes and Jewelry
- **Contents:** Product metadata including title, description, category, brand, features, price, and related products

> **Note:** The dataset file (`meta_Clothing_Shoes_and_Jewelry.json.gz`) is not included in this repository due to its size (~1.5 GB). Download it from the link above.

## Project Structure

```
AI_Coursework_Dhiraj/
├── Fashion_Recommendation_System.ipynb    # Main Jupyter Notebook with all code
├── AI_Coursework_Report_Humanized_v3.docx # Final coursework report (DOCX)
├── 24059154_Dhiraj_Dhungana_AI_COURSEWORK1.pdf  # Coursework report (PDF)
├── system_flowchart.png                   # System flowchart diagram
├── activity_diagram.png                   # Activity diagram
├── state_transition_diagram.png           # State transition diagram
├── scholar_*.jpg                          # Research paper screenshots
└── README.md                             # This file
```

## How to Run

### Prerequisites

- Python 3.8+
- Jupyter Notebook (Anaconda recommended)
- Required libraries: `pandas`, `numpy`, `scikit-learn`, `nltk`

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/Drose1155/AI_Coursework.git
   cd AI_Coursework
   ```

2. Download the dataset from the link above and place it in the project folder.

3. Open the notebook:
   ```bash
   jupyter notebook Fashion_Recommendation_System.ipynb
   ```

4. Run all cells in order.

## Key Features

- **NLP Text Preprocessing** — tokenisation, stopword removal, lowercasing
- **TF-IDF Vectorisation** — converts product text into numerical feature vectors
- **Multiple Evaluation Metrics** — Accuracy, Precision, Recall, F1-Score, R², RMSE
- **Ensemble Approach** — combines outputs from all algorithms for better recommendations
- **Cold-Start Handling** — content-based approach works without user interaction history

## Module Information

- **Module:** CU6051NP — Artificial Intelligence
- **Institution:** Informatics College Pokhara (London Metropolitan University)
- **Semester:** Autumn 2026

## References

Key papers and resources used in this project:

- Ni, J. et al. (2019) *Justifying Recommendations using Distantly-Labeled Reviews* — EMNLP
- Pazzani, M. and Billsus, D. (2007) *Content-Based Recommendation Systems* — Springer
- Burke, R. (2002) *Hybrid Recommender Systems: Survey and Experiments* — User Modeling and User-Adapted Interaction
- Russell, S. and Norvig, P. (2021) *Artificial Intelligence: A Modern Approach* — 4th Edition, Pearson
- Dey, K. et al. (2016) *Performance Analysis of KNN and Modified KNN Algorithm*

## License

This project is submitted as part of academic coursework and is intended for educational purposes only.
