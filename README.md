# Credit Risk Prediction and Visualization

This project combines **Python** (for data preprocessing and modeling) with **Power BI** (for interactive dashboards) to analyze and predict credit risk using the **German Credit Dataset**.
The primary goal is to classify clients as **good** or **bad** credit risks based on personal and financial features.

##  Dataset Overview

- **Source**: [OpenML - German Credit Dataset](https://www.openml.org/data/get_csv/31/dataset_31_car.arff)
- **Records**: 1000 clients
- **Features**: 20 variables including age, employment, loan amount, personal status, and more.

## Project Workflow

### 1.  Data Cleaning (Python)
Performed preprocessing using:
- **Label Encoding** for categorical variables
- **StandardScaler** for numerical scaling
- **IQR method** to detect and remove outliers

![Data Import ](<img width="935" height="335" alt="first" src="https://github.com/user-attachments/assets/7dd6c005-6764-4ffc-98f7-b4265c82384a" />
)
![Data Cleaning](<img width="936" height="311" alt="cleaning" src="https://github.com/user-attachments/assets/2857df71-cbeb-4aa0-a5d3-c973bc774bc3" />
)

### 2. Exploratory Data Analysis (EDA)

Key visualizations include:
- Distribution plots (e.g., credit amount, age)
- Count plots for attributes like personal status and checking status vs credit risk

![EDA Visualizations](<img width="956" height="346" alt="visual" src="https://github.com/user-attachments/assets/20b2c177-dd46-472c-85ca-ba2a47fe94a7" />
)

### 3.  Machine Learning

Built a **Logistic Regression** classifier:
- Model training and testing
- Evaluated using accuracy, precision, and recall metrics

![Model Evaluation](<img width="935" height="342" alt="accuracy" src="https://github.com/user-attachments/assets/6b8af52c-f198-4a52-984f-9f1197481ab0" />
)


##  Power BI Dashboard

The dashboard provides dynamic insights using:
- KPIs: Total clients, average credit, % of bad credit risk
- Bar/column charts: Credit purpose, job status, personal status
- Filters (slicers): Job, gender, checking status
- DAX measures for custom summaries
- Smart Narratives and bookmarks for storytelling


![Power BI Dashboard](<img width="958" height="471" alt="dash" src="https://github.com/user-attachments/assets/68356cdd-a3ff-4fb3-b04f-564ca71fdb09" />
)


##  How to Run This Project

### Python (Jupyter Notebook or Google Colab)
1. Download the German Credit dataset from the [link above](https://www.openml.org/data/get_csv/31/dataset_31_car.arff).
2. Open and run `Credit Risk Python workflow.ipynb`.
3. Clean the dataset, perform EDA, and train the model.
4. Save the cleaned dataset as `.csv` for use in Power BI.

### Power BI
1. Open Power BI Desktop.
2. Import the cleaned CSV dataset.
3. Create visuals and KPIs using charts, filters, and calculated DAX fields.
4. Add smart narratives and bookmarks to enhance storytelling.

##  Author Notes

- Tools Used: `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `Power BI`
- Ideal for: Students, analysts, and beginners in data science and business intelligence

---


