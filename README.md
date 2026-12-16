# CareerScope – Job Market Intelligence Analytics

**An end-to-end data analytics project on 23,201 Indian technology job postings.**
Business understanding → data quality assessment → data cleaning → exploratory analysis → SQL Server → Power BI → business insights.

![Status](https://img.shields.io/badge/status-in%20progress-orange)
![Stages](https://img.shields.io/badge/stages%20complete-4%20of%2010-blue)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy%20%7C%20Matplotlib-3776AB)

---

## 📌 Business Problem

Students, fresh graduates and training institutes often don't know what the technology job market actually asks for: which roles are in demand, which skills matter, which cities hire, what experience is expected and what salaries are offered.

**CareerScope** turns raw job-posting data into evidence-based answers to those questions, and documents every step so the results can be trusted.

**Key questions**
- Which roles and skills are most in demand?
- Which cities offer the most opportunities, and how many are open to freshers?
- How do salaries vary by role, experience and location?
- How common are remote and hybrid jobs?

---

## 🚦 Project Status

| # | Stage | Status | Deliverables |
|---|---|---|---|
| 1 | Business Understanding | ✅ Complete | Business Understanding document |
| 2 | Dataset Understanding | ✅ Complete | Report |
| 3 | Data Quality Assessment | ✅ Complete | Notebook, 4-sheet Excel issue register, 15-page report |
| 4 | Data Cleaning & Preprocessing | ✅ Complete | Notebook, cleaned dataset + 2 bridge tables, 11-page report |
| 5 | Exploratory Data Analysis | 🔄 Next | |
| 6 | SQL Server Database | ⏳ Planned | |
| 7 | Power BI Dashboards | ⏳ Planned | |
| 8 | Business Insights | ⏳ Planned | |
| 9 | GitHub Portfolio | 🔄 Ongoing | This repository |
| 10 | Final Presentation | ⏳ Planned | |

---

## 🗂️ Dataset

| Attribute | Value |
|---|---|
| Name | [Indian Tech Job Market 2026 \| 23K+ Records](https://www.kaggle.com/datasets/shree0910/india-tech-job-market-2026-23k-records) (Kaggle, uploaded by shree0910) |
| File | `indian_tech_jobs_2026.csv` |
| Records / columns | 23,201 / 32 |
| Source | Job postings scraped from Naukri.com across 10 cities and 6 role categories |
| Collection date | 10 June 2025 (value of `scraped_at` in the data) |
| License | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

> **Note:** although the file name contains "2026", the data was collected on 10 June 2025. All findings describe this dataset, not the entire Indian job market.

The original and cleaned data files are in [`Dataset/`](Dataset/). See [`Dataset/README.md`](Dataset/README.md) for attribution and the list of changes.

---

## 🛠️ Tools & Technologies

| Area | Tools |
|---|---|
| Analysis & cleaning | Python, Pandas, NumPy |
| Visualisation | Matplotlib |
| Environment | Jupyter Notebook |
| Documentation | Microsoft Excel, Word / PDF |
| Database *(planned)* | Microsoft SQL Server, SSMS |
| Dashboards *(planned)* | Power BI, DAX |
| Version control | Git, GitHub |

---

## 🔍 Stage 3 – Data Quality Assessment

I assessed the raw data across seven quality dimensions (completeness, uniqueness, validity, consistency, accuracy, timeliness and outliers) **before changing anything**.

**20 issues documented:** 3 Critical · 4 High · 7 Medium · 6 Low. Each one has affected-record counts, row-level evidence (traceable by `job_id`) and a proposed cleaning decision.

**Most important findings**
- **Hidden missing values:** only one column had true nulls. Missing data was disguised as text such as `"Not Disclosed"`; 88% of salaries were undisclosed.
- **Undisclosed salaries stored as 0:** a simple average gave **1.83 LPA** instead of **15.32 LPA**.
- **Senior jobs labelled "Fresher":** experience ranges such as `"10-15 Yrs"` had been stored as 0–0.
- **"Unpaid" internships stored as 10–18 LPA salaries.**
- **Duplicate postings:** the same job was collected once for each city search.

![Average salary: wrong vs correct calculation]("C:\Users\patha\OneDrive\Desktop\CareerScope_Data_Analyst_Project\Images\Stage_3\fig2_salary_mean.png")

---

## 🧹 Stage 4 – Data Cleaning

**Principles:** the original file is never modified · investigate every pattern before fixing · null instead of zero for unknown values · correct only when the source text supports it · flag every change · recalculate dependent columns · the notebook reruns end to end.

**Before vs after (same 21,123 unique jobs)**

| Measure | Before | After |
|---|---|---|
| Rows | 23,201 (incl. 2,078 duplicate copies) | **21,123 unique jobs** |
| Salary values stored as 0 | 18,701 | **0** |
| Jobs with a salary | 2,482 disclosed (with hidden errors) | **2,121 usable, verified** |
| Average salary midpoint (jobs with salary) | 14.87 LPA | **15.52 LPA** |
| Median salary midpoint | 14.0 LPA | **14.0 LPA** |
| Jobs labelled "Fresher" | 2,044 | **1,595** |
| Lead/Architect roles (9+ yrs) | 1,055 | **1,728** |
| Different city values | 198 | **40** |

**Highlights**
- **Root cause found:** any experience text containing `"0-1"` (e.g. `"10-15 Yrs"`) had been stored as 0–0. All 1,161 affected values were recovered from the original text.
- **Salary audit:** every salary format was re-checked against the original text. Fake placeholders (e.g. `"50,000 PA"` for 8–12 year roles) were nulled and flagged; mixed rupee/lakh ranges were recalculated; internship stipends were moved to their own column.
- **Duplicates:** resolved to one row per job, with all cities and role categories preserved in bridge tables.
- **Anonymous employers** ("Leading Client", "Top MNC" …) grouped as `Undisclosed Employer` so they don't distort company rankings.

![Experience tier before and after cleaning](Images/Stage_4/s4_experience_tier_before_after.png)
![Salary status after cleaning](Images/Stage_4/s4_salary_status.png)

**Output files**

| File | Rows | Description |
|---|---|---|
| `CareerScope_Cleaned_Dataset.csv` | 21,123 | One row per unique job (32 original + 14 new columns) |
| `CareerScope_Job_Cities.csv` | 23,200 | Every city each job is listed in |
| `CareerScope_Job_Roles.csv` | 21,489 | Every role category each job appeared under |

---

## 📁 Repository Structure

```
CareerScope-Job-Market-Intelligence/
│
├── README.md
├── LICENSE                                  # MIT – code
├── Dataset/
│   ├── README.md                            # source, attribution, changes, data license
│   ├── Raw/
│   │   └── indian_tech_jobs_2026.csv
│   └── Cleaned/
│       ├── CareerScope_Cleaned_Dataset.csv
│       ├── CareerScope_Job_Cities.csv
│       └── CareerScope_Job_Roles.csv
├── Notebooks/
│   ├── Stage_3_Data_Quality_Assessment.ipynb
│   └── Stage_4_Data_Cleaning.ipynb
├── Documentation/
│   ├── Stage_1_Business_Understanding.pdf
│   ├── Stage_2_Dataset_Understanding.pdf
│   ├── Stage_3_Data_Quality_Assessment.pdf
│   ├── Stage_3_Data_Quality_Issue_Register.xlsx
│   └── Stage_4_Data_Cleaning_Report.pdf
└── Images/
    ├── Stage_3/                             # charts from the data quality assessment
    └── Stage_4/                             # charts from the data cleaning stage
```

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Afridh9014/CareerScope-Job-Market-Intelligence.git
   cd CareerScope-Job-Market-Intelligence
   ```
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. Open the notebooks in `Notebooks/` in order (Stage 3 → Stage 4) and run **Kernel → Restart & Run All**.
   The notebooks read the raw file from `../Dataset/Raw/` and the Stage 4 notebook writes the cleaned files to `../Dataset/Cleaned/`.

---

## ⚠️ Limitations

- Single source (Naukri.com) and single collection date (10 June 2025).
- Only 10.0% of jobs have a usable salary, so salary results describe a small subset.
- Skills lists were capped at 8 per posting by the scraper.
- Posting age is capped at 21 days for most jobs.
- `is_senior` reflects job-title keywords, not experience.

---

## 🔭 Next Steps

- **Stage 5:** exploratory data analysis – skills demand, city opportunities, salary by role and experience, fresher-friendly jobs.
- **Stage 6:** relational database design and business SQL queries in SQL Server.
- **Stage 7:** interactive Power BI dashboards.

---

## 📄 License

- **Code** (notebooks): [MIT License](LICENSE).
- **Data** (original and cleaned): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The original dataset is by shree0910 on Kaggle; the cleaned files are an adaptation and are shared under the same license. Details in [`Dataset/README.md`](Dataset/README.md).

---

## 👤 Author

**Pathan Afridh Khan** – aspiring Data Analyst
🔗 LinkedIn:[Pathan Afridh Khan](https://www.linkedin.com/in/afridh-khan-pathan-365835342/)  ·  GitHub: [Afridh9014](https://github.com/Afridh9014)
