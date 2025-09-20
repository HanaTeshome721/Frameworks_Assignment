# 📊 CORD-19 Data Explorer

This project analyzes the **CORD-19 metadata.csv** dataset and builds a simple **Streamlit web app** for interactive exploration.

## Features
- Data cleaning and preparation (missing values, dates, word counts)
- Analysis of publication trends, top journals, and frequent words
- Visualizations: bar charts, word cloud
- Streamlit app with filters and interactive charts

## Setup
```bash
git clone <your-repo-url>
cd Frameworks_Assignment
pip install -r requirements.txt
Run Jupyter Notebook

jupyter notebook notebooks/CORD19_analysis.ipynb
Run Streamlit App

streamlit run app.py
Dataset
Download from CORD-19 on Kaggle, and place metadata.csv inside data/.

