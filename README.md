# Data 602 SP25 Team 5 – Crime and Economic Analysis Project

Prepared for **DATA 602 – Intro to Data Analysis and Machine Learning**  
Instructor: **Mr. Masoud Soroush**

## Project Summary

This project studies the relationship between **crime patterns in Washington, D.C. during 2024** and a set of **economic, demographic, and housing-related indicators**. The notebook combines data cleaning, imputation, exploratory analysis, geospatial visualization, feature engineering, and machine learning to better understand how neighborhood-level conditions relate to crime trends.

The workflow in the notebook includes:

- cleaning and standardizing raw crime data
- handling missing values and join keys
- exploratory data analysis and visualization
- merging crime records with economic and demographic context
- geospatial mapping using census tract and point geometry data
- feature engineering for housing value, housing age, and cost burden variables
- classification modeling using baseline and advanced models
- class balancing with SMOTE
- model evaluation using accuracy, ROC-AUC, confusion matrices, and classification reports

## Main Libraries Used

- geopandas
- imbalanced-learn
- matplotlib
- numpy
- pandas
- seaborn
- shapely
- scikit-learn
- torch
- tqdm
- xgboost

## Suggested GitHub Repository Structure

```text
Data602-Crime-Econ-Analysis/
├── Data602_SP25_Team5_Crime_Econ_Analysis_Final V3.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── images/
│   └── figures/
└── outputs/
```

## Files You Should Upload to GitHub

### Must upload
- `Data602_SP25_Team5_Crime_Econ_Analysis_Final V3.ipynb`
- `README.md`
- `requirements.txt`
- `.gitignore`

### Data files referenced in the notebook
- `ACS_5-Year_Demographic_Characteristics_DC_Census_Tract.shp`
- `CPIAUCSL.csv`
- `Crime_Incidents_2024_CLEANED.csv`
- `Crime_Incidents_in_2024.csv`
- `cleaned_crime.csv`
- `dp_02.csv`
- `dp_03.csv`
- `dp_04.csv`
- `team5_enriched_dataset.csv`

If you upload the shapefile, also upload its companion files such as `.dbf`, `.shx`, `.prj`, and `.cpg`.

## Setup Instructions

### Create a virtual environment

#### Windows PowerShell
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

#### Windows CMD
```cmd
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

#### macOS / Linux
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Running the Project

1. Clone the repository
2. Create and activate a virtual environment
3. Install dependencies
4. Open the notebook in Jupyter, JupyterLab, or VS Code
5. Run all cells from top to bottom

## Project Highlights

- data cleaning and preprocessing
- exploratory data analysis
- geospatial analysis
- feature engineering
- machine learning with multiple models
- model evaluation and comparison

## Acknowledgment

This project was completed for **DATA 602 – Intro to Data Analysis and Machine Learning** under **Mr. Masoud Soroush**.
