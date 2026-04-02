# NBA Performance Modeling

This project analyzes NBA game data (2016–present) using Python and SQL to predict team scoring and game outcomes.

## Overview
The goal of this project is to use historical NBA statistics to build a predictive model that estimates team performance based on recent game data.

## What I did
- Loaded and queried NBA data from a SQLite database
- Cleaned and processed raw game data using Pandas
- Selected relevant statistical features for modeling
- Built a Random Forest regression model to predict team points
- Evaluated model performance using MAE and R²
- Created functions to simulate matchups and predict game outcomes

## Example
The model can predict outcomes such as:

Portland Trail Blazers vs Los Angeles Lakers  
Golden State Warriors vs Boston Celtics  

## Tools
- Python
- Pandas
- NumPy
- SQLite
- Scikit-learn

## How to run
1. Open the notebook in Jupyter Notebook or Google Colab  
2. Make sure the NBA SQLite database is available  
3. Run all cells to train the model and generate predictions  

## Notes
- This project focuses on feature-based prediction using team statistics  
- Results depend on data quality and selected features  
