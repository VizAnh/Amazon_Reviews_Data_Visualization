# Reproducibility Documentation: E-commerce LDA Project

## 1. Project Overview
- **Title:** Discovering and Interpreting Latent Topics in E-Commerce Customer Reviews Using Latent Dirichlet Allocation (LDA)
- **Author:** Nguyen Viet Anh (Student ID: 11247261)
- **Course:** Data Visualization - National Economics University
- **Objective:** Apply unsupervised topic modeling (LDA) to discover recurring themes in Amazon product reviews and analyze their distribution across five product categories.

## 2. Data Source
- **Dataset:** Amazon Reviews 2023
- **Provider:** McAuley Lab, University of California, San Diego (UCSD).
- **Access URL:** [https://amazon-reviews-2023.github.io/](https://amazon-reviews-2023.github.io/)
- **Hugging Face Repository:** [McAuley-Lab/Amazon-Reviews-2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023)
- **Data Subset Used:** 100,000 reviews (20,000 records from each of the 5 categories: Electronics, Home_and_Kitchen, Beauty_and_Personal_Care, Sports_and_Outdoors, Pet_Supplies).
- **Data Format:** JSONL (streamed directly from Hugging Face via URL in the code).

## 3. Repository Structure
```text
├── Amazon_Reviews_Code.ipynb          # Main Jupyter Notebook containing all data processing, EDA, and modeling.
├── README.md                          # This file.
├── main.tex                           # LaTeX source code for the IEEE research paper.
├── pie_chart.png                      # Figure 2.1: Rating Distribution (exported from Power BI).
├── bar_chart.png                      # Figure 4.1: Model Coherence Comparison.
├── Amazon_Reviews_Visualization.pbix  #File powerbi of the project
└── bars.png                           # Figure: Topic Prevalence bar chart.
