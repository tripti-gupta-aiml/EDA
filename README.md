# 🩺 Cirrhosis Data Analysis & Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on a Cirrhosis dataset using Python. The main objective is to explore patient data, understand patterns in clinical parameters, analyze disease stages, and visualize relationships between different variables.

The project uses data analysis and visualization techniques to understand the distribution of patient characteristics and clinical measurements.

## 🎯 Objectives

- Analyze the Cirrhosis dataset.
- Understand the structure and dimensions of the dataset.
- Identify missing values in different columns.
- Perform statistical analysis of numerical variables.
- Visualize patient status and gender distribution.
- Analyze age distribution among patients.
- Compare Bilirubin levels across patient statuses.
- Explore disease stage distribution.
- Understand correlations between numerical features.

## 📂 Dataset Information

The dataset contains **418 patient records and 20 columns**.

Some important features include:

| Feature | Description |
|---|---|
| ID | Patient identification |
| N_Days | Number of days |
| Status | Patient outcome (C, CL, D) |
| Drug | Treatment information |
| Age | Patient age |
| Sex | Gender |
| Ascites | Presence of ascites |
| Hepatomegaly | Liver enlargement |
| Spiders | Spider angiomas |
| Edema | Edema condition |
| Bilirubin | Bilirubin level |
| Cholesterol | Cholesterol level |
| Albumin | Albumin level |
| Copper | Copper level |
| Platelets | Platelet count |
| Prothrombin | Prothrombin measurement |
| Stage | Disease stage |

## 🛠️ Technologies Used

- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab / Jupyter Notebook**

## 🔍 Project Workflow

### 1. Data Loading
- Imported required Python libraries.
- Loaded the dataset using Pandas.
- Checked dataset shape, first few records and data types.

### 2. Data Cleaning & Inspection
- Checked missing values in each column.
- Examined data types.
- Generated a statistical summary using `describe()`.

### 3. Data Visualization

The following visualizations were created:

- **Patient Status Distribution:** Bar chart showing patient outcomes.
- **Gender Distribution:** Comparison of male and female patients.
- **Age Distribution:** Histogram representing patient age.
- **Bilirubin vs Patient Status:** Boxplot comparing Bilirubin levels across patient outcomes.
- **Disease Stage Distribution:** Bar chart showing the number of patients in different disease stages.
- **Correlation Heatmap:** Visual representation of relationships between numerical variables.

## 📊 Key Observations

- The dataset contains 418 rows and 20 columns.
- Missing values are present in several clinical and treatment-related columns.
- Female patients form the majority of the dataset.
- Patient outcomes include C (Censored), CL (Transplant) and D (Death).
- Disease stages 3 and 4 have the highest number of patient records.
- Bilirubin levels show variation across different patient statuses.
- The project uses a correlation heatmap to examine relationships between numerical features.

## 📈 Visualizations

The notebook includes:
- Patient Status and Gender Distribution
- Age Distribution Histogram
- Bilirubin Levels by Patient Status
- Number of Patients by Disease Stage
- Correlation Heatmap

## ▶️ How to Run This Project

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/Cirrhosis-EDA.git
   ```

2. Open the project folder.

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

4. Open the notebook using Jupyter Notebook or Google Colab.

5. Make sure the dataset file `cirrhosis.csv` is available in the correct directory.

6. Run all notebook cells to reproduce the analysis and visualizations.

## 📁 Project Structure

```text
Cirrhosis-EDA/
│
├── Cirrhosis_EDA.ipynb
├── cirrhosis.csv
└── README.md
```

## 🚀 Future Improvements

- Perform advanced data cleaning and missing-value treatment.
- Explore relationships between clinical parameters in greater depth.
- Apply machine learning techniques for further analysis.
- Develop interactive visualizations using Plotly.
- Build a dashboard for exploring patient data.

## 👩‍💻 Author

**Your Name**

GitHub: [Your GitHub Profile](https://github.com/your-username)

---

⭐ If you find this project interesting, feel free to explore the notebook and its visualizations.

**Disclaimer:** This project is intended for educational and data analysis purposes only. It is not a medical diagnostic tool.
