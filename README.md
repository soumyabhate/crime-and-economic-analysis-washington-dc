# 📊 Washington D.C. Crime & Economic Analysis 🏙️

> *A data-driven machine learning project analyzing crime patterns in Washington D.C. using socioeconomic and housing indicators.*

---

## 📌 Project Status
**Framework:** Complete ✅  
**Course:** DATA 602 – Intro to Data Analysis and Machine Learning  
**Instructor:** Dr. Masoud Soroush  

---

## 👥 Team Meambers
- Soumya Bhate <ms77930@umbc.edu>
- Likith Soma Rama Reddy <wt18250@umbc.edu>
- William Gu <wgu2@umbc.edu>
- Rithesh Donthoju <mu11097@umbc.edu>
- Jason Miller <jmille16@umbc.edu>

---

## ✨ Overview

This project explores **crime patterns in Washington D.C. (2024)** and investigates how they relate to **economic, demographic, and housing characteristics** across neighborhoods.

The goal is to:
- uncover meaningful patterns in crime data  
- understand the role of socioeconomic factors  
- build predictive machine learning models  

This project combines **data analysis, geospatial visualization, and machine learning** to generate insights that can support urban planning and policy decisions.

---

## 🚀 Key Features

### 📊 Data Cleaning & Integration
- Processed raw crime datasets and census-based socioeconomic data  
- Handled missing values and inconsistencies  
- Merged multiple datasets into a unified analytical dataset  

### 🧠 Feature Engineering
- Created **housing value categories (Low / Medium / High)**  
- Engineered **housing age and cost burden features**  
- Developed meaningful variables for modeling  

### 📈 Exploratory Data Analysis (EDA)
- Crime distribution across categories  
- Temporal trends (monthly / seasonal patterns)  
- Geographic crime concentration  
- Violent vs non-violent crime comparisons  

### 🗺️ Geospatial Analysis
- Mapped crime incidents using **GeoPandas**  
- Integrated census tract-level data  
- Visualized spatial crime clusters  

### 🤖 Machine Learning Models
- Logistic Regression  
- Random Forest  
- XGBoost  
- Neural Networks (PyTorch)  

### ⚖️ Class Imbalance Handling
- Applied **SMOTE (imbalanced-learn)**  
- Improved model performance on minority classes  

### 📉 Model Evaluation
- Accuracy  
- ROC-AUC  
- Confusion Matrix  
- Classification Report  

---

## 📁 Project Structure

```text
Data602-Crime-Econ-Analysis/
├── Data602_SP25_Team5_Crime_Econ_Analysis_Final V3.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
    ├── raw/
    └── processed
```

---

## 📂 Dataset Files

The project uses multiple datasets, including:

- Crime data (Washington D.C. 2024)  
- Economic indicators (Census data)  
- Housing data  
- CPI (inflation indicators)  

⚠️ If uploading to GitHub:
- Include sample datasets if files are large  
- For shapefiles, include:
  .shp, .dbf, .shx, .prj, .cpg  

---

## 🛠️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone <your-repo-link>
cd Data602-Crime-Econ-Analysis
```

### 2️⃣ Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Project
```bash
jupyter notebook
```

---

## 🧪 Technologies Used

- Python  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- GeoPandas & Shapely  
- Scikit-learn  
- XGBoost  
- Imbalanced-learn (SMOTE)  
- PyTorch  
- tqdm  

---

## 🔍 Key Insights (Example)

- Crime patterns vary significantly across neighborhoods  
- Socioeconomic indicators influence crime distribution  
- Housing-related features improve predictive modeling  
- Class imbalance is a critical challenge in crime prediction  

---

## 🐛 Challenges & Solutions

| Challenge | Solution |
|----------|--------|
| Missing data | Imputation & cleaning strategies |
| Class imbalance | SMOTE |
| Data merging issues | Standardized join keys |
| Geospatial complexity | GeoPandas integration |
| Model overfitting | Cross-validation & tuning |

---

## 📊 Sample Output

- Crime distribution plots  
- Heatmaps & geospatial maps  
- model evaluation metrics  
- feature importance analysis  

---

## 🙏 Acknowledgements

- **Dr. Masoud Soroush**  
  For guidance and support throughout DATA 602  

- **UMBC**  
  For providing the academic environment  

- Open-source community  
  (scikit-learn, GeoPandas, XGBoost, etc.)


---

## 🌱 Final Note

> This project demonstrates how **data science and machine learning** can be applied to real-world urban problems, combining technical rigor with meaningful societal insights.
