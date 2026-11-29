# TT-S7-Project-ConnectaTel
Tripleten Student Project - Statistical Analysis

# Customer Behavior & Plan Analysis — ConnectaTel

## 🎯 Project Objective
Evaluate usage behavior, actual service consumption patterns, and demographic profiles of **ConnectaTel** customers across Latin America (with records through **2024**) to detect data anomalies, segment the user base by activity level and age group, and propose commercial recommendations to optimize plan offerings and retention strategies.

---

## 📂 Datasets Used
The analysis integrates three relational datasets located under `/datasets/`:

* **`plans.csv`** *(2 rows × 8 columns)*: Active tariff catalog (`Basico` and `Premium`), including included messages (`messages_included`), mobile data (`gb_per_month`), call minutes (`minutes_included`), monthly base fee (`usd_monthly_pay`), and overage rates (`usd_per_gb`, `usd_per_message`, `usd_per_minute`).
* **`users_latam.csv`** *(4,000 rows × 8 columns)*: Customer demographics and subscription attributes (`user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date`).
* **`usage.csv`** *(40,000 rows × 6 columns)*: Transactional usage logs during 2024 (`id`, `user_id`, `type`, `date`, `duration` in minutes for calls, and `length` in characters for text messages).

---

## 🔍 Analysis Workflow Steps
1. **Data Loading & Initial Exploration (`Step 1`):** Inspect shapes, data types, and sample records across all three DataFrames in Python.
2. **Data Quality Assessment (`Step 2`):** Quantify missing values, identify sentinel values (`-999` in `age`, `"?"` in `city`), and audit temporal consistency across date columns (`reg_date` and `date`).
3. **Data Cleaning & Standardization (`Step 3`):** Impute invalid ages with the median (`47`), standardize missing values (`NA`), filter records outside the 2024 analysis window, and evaluate missingness patterns in `duration` and `length` by event type (`call` vs. `text`).
4. **User-Level Aggregation (`Step 4`):** Build the consolidated `user_profile` table by aggregating `usage` by `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) and performing a left join onto `users`.
5. **Distribution & Outlier Analysis (`Step 5`):** Compare proportional densities across plans (`Basico` vs. `Premium`) via normalized histograms, inspect extreme values with boxplots, and compute upper fences using the interquartile range (IQR) method.
6. **Customer Segmentation (`Step 6`):** Classify users by activity level (`Bajo uso`, `Uso medio`, `Alto uso`) and age cohort (`Joven`, `Adulto`, `Adulto Mayor`), paired with segment count visualizations.
7. **Executive Synthesis (`Step 7`):** Translate statistical findings into actionable business recommendations covering mid-tier plan design, proactive churn prevention, and mobile data telemetry.[cite: 1]

---

## 🚀 How to Run the Notebook

### Option 1: Google Colab (Recommended)
1. Open or download the notebook (`S7 Version-Estudiante-Project-ConnectaTel.ipynb`) from this repository.
2. Go to [Google Colab](https://colab.research.google.com/) and sign in with your Google account.
3. Select **File → Upload notebook** (or **File → Open notebook → GitHub** and enter this repository's URL).
4. Place the CSV files under `/datasets/` in the Colab runtime (or update file paths in `pd.read_csv()` to match your directory).
5. Run all cells sequentially via **Runtime → Run all** (`Ctrl + F9`).

### Option 2: Local Environment (Jupyter Notebook / JupyterLab)
1. Open a terminal and verify Python 3.9+ is installed.
2. Install required packages:
   ```bash
   pip install pandas seaborn matplotlib jupyter
