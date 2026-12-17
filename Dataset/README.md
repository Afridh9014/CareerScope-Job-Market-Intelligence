# Dataset

## Source and attribution

**"Indian Tech Job Market 2026 | 23K+ Records"** by **shree0910**, published on Kaggle:
https://www.kaggle.com/datasets/shree0910/india-tech-job-market-2026-23k-records

Licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**:
https://creativecommons.org/licenses/by-sa/4.0/

The licensor does not endorse this project. The data was originally scraped from Naukri.com; Naukri.com is not affiliated with this project.

## Files

| Folder | File | Rows × columns | Description |
|---|---|---|---|
| `Raw/` | `indian_tech_jobs_2026.csv` | 23,201 × 32 | Original file, unchanged |
| `Cleaned/` | `CareerScope_Cleaned_Dataset.csv` | 21,123 × 46 | One row per unique job posting |
| `Cleaned/` | `CareerScope_Job_Cities.csv` | 23,200 × 2 | Every city each job is listed in (`job_id`, `normalized_city`) |
| `Cleaned/` | `CareerScope_Job_Roles.csv` | 21,489 × 2 | Every role category each job appeared under (`job_id`, `role_category`) |

## Changes made to the original data

The files in `Cleaned/` are an **adaptation** of the original dataset, created by `Notebooks/Stage_4_Data_Cleaning.ipynb`. The main changes:

- **Duplicates:** 2,078 repeated copies of the same job URL removed (one row kept per job, lowest `job_id`); all cities and role categories kept in the two bridge tables.
- **Salary:** undisclosed salaries changed from 0 to empty; unpaid internships, monthly stipends, placeholder values (e.g. "50,000 PA") and one unrealistic value set to empty and flagged; mixed rupee/lakh ranges and one crore range recalculated from `salary_raw`; minimum set to empty where the source stated 0; midpoint recalculated.
- **Experience:** ranges containing "0-1" (e.g. "10-15 Yrs") recalculated from `experience_raw`; single values given max = min; walk-in interview dates and "Not Disclosed" set to empty; internships set to 0–0; `experience_tier` and `is_fresher_friendly` recalculated.
- **Text fields:** placeholder text ("Not Available", "...") replaced with empty values; `skills_count` empty where skills are unavailable; `days_since_posted` empty where the posting date is unavailable.
- **New columns (14):** `is_internship`, `is_unpaid`, `salary_placeholder`, `salary_min_unstated`, `stipend_monthly_inr`, `salary_fixed_from_text`, `salary_status`, `experience_fixed_from_text`, `is_walkin`, `walkin_window`, `normalized_city`, `company_clean`, `company_group`, `role_category_conflict`.

All original columns are kept. Full details and the reasons for each decision are in `Documentation/Stage_4_Data_Cleaning_Report.pdf`.

## License of the cleaned files

In line with the ShareAlike condition, the cleaned files in `Cleaned/` are shared under the same license: **CC BY-SA 4.0**.
