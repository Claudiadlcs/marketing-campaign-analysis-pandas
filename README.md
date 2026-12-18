# 📊 Marketing Campaign Analysis with Python & Pandas

A data analysis project focused on evaluating the acquisition and retention performance of an online subscription service, diagnosing language-targeting anomalies, and validating the impact of email personalization through **A/B testing**.

---

## 🎯 Project Objectives
1. **Data Cleaning & Transformation (ETL):** Prepare the `marketing.csv` dataset (10,037 rows and 15 columns) for analysis.
2. **Global & Channel KPI Evaluation:** Measure conversion and retention rates at the unique user level (`user_id`).
3. **Anomaly Diagnosis:** Investigate sudden drops in conversion across channels and languages.
4. **A/B Testing:** Statistically evaluate whether personalization in *Email* improves the conversion rate compared to the control group.

---

## 🛠️ Tech Stack
* **Language:** Python 3
* **Data Analysis & Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`
* **Statistics:** `scipy`
* **Environment:** Jupyter Notebook / Google Colab

---

## 📈 Key Results

### 1. Global KPIs (per unique user)
* **Unique users:** 7,309
* **Subscribers:** 1,015
* **Overall conversion rate:** 13.89%
* **Overall retention rate:** 66.80%

### 2. Performance by Channel
| Channel | Conversion | Retention |
| :--- | :---: | :---: |
| **Email** | **29.11%** | **87.58%** |
| **Instagram** | 13.33% | 68.10% |
| **Facebook** | 12.57% | 68.78% |
| **Push** | 7.92% | 70.13% |
| **House Ads** | 7.51% | 58.05% |

> **Key Takeaway:** *Email* is the most efficient channel for both acquisition and retention, while *House Ads* shows the lowest performance across both metrics.

### 3. Anomaly Diagnosis in *House Ads*
Starting **January 11**, conversion rates in Spanish, German, and Arabic drop to near zero. By cross-referencing dates with the `is_correct_lang` variable, a configuration bug is identified where ads began displaying exclusively in English to users preferring other languages.

### 4. A/B Testing in *Email* (`personalization` vs `control`)
* **Control Group:** 28.15% conversion rate
* **Personalization Group:** 39.08% conversion rate
* **Lift (relative increase):** **+38.85%**
* **Statistical significance:** $p\text{-value} = 0.00645 < 0.05$ (statistically significant)

---

## 📂 Repository Structure
* `analisis_marketing.ipynb`: Full notebook containing the ETL pipeline, KPI calculations, visualizations, anomaly diagnosis, and hypothesis testing.
* `README.md`: Project documentation and executive summary.

---

## 🚀 How to Run
1. Clone this repository or open `analisis_marketing.ipynb` directly in **Google Colab**.
2. Make sure the `marketing.csv` dataset is loaded in the corresponding path.
3. Run the cells sequentially.
