# ISM2411 Capstone Project — Small-Business Loan Portfolio

## Dataset Overview
- **Source:** `capstone_finance.csv` (5,000 initial rows, 11 columns)
- **Cleaned Output:** `data/capstone_finance_clean.csv` (4,947 clean rows)
- **Domain:** Small-business loan performance across Florida industries and regions

---

## Data Cleaning Decisions
1. **Column Standardization:** Converted all column headers to `snake_case` (stripped whitespace, lowercased, and replaced spaces with underscores).
2. **Duplicates:** Checked and removed exact duplicate rows using `.drop_duplicates()`.
3. **Currency Formatting:** Stripped `$` and `,` characters from `loan_amount` and `profit` and converted both columns to numeric (`float`).
4. **Negative Values:** Retained negative values in `profit` because they represent genuine financial losses on defaulted loans (`loan_status == "Default"`), which is essential for evaluating portfolio risk.
5. **Invalid Dates:** Parsed `application_date` using `pd.to_datetime(..., errors="coerce")`, converting 101 malformed or `"TBD"` entries into `NaT` while preserving the rows so valid loan performance data was not discarded.
6. **Category Typos:** Standardized `industry` and `region` capitalization/spacing and corrected two recurring spelling errors in `industry`:
   - `"Resturants"` $\rightarrow$ `"Restaurants"` (41 rows)
   - `"Constrction"` $\rightarrow$ `"Construction"` (23 rows)
7. **Missing Values:**
   - `region` (128 missing): Imputed with `"Unknown"` to retain regional loan records without dropping rows.
   - `credit_score` (91 missing): Imputed using the column median (`689.0`) to avoid skewing the distribution.
8. **Impossible Values:** Inspected summary statistics (`min`/`max`) and filtered out rows where `employees == 9999`, an unrealistic placeholder outlier for small businesses.

---

## Key Findings
- **Top-Performing Sectors (Which Loans Pay Off):**
  - **Technology** generated the highest total profit at **$1,965,365.72** across 609 loans (average profit of **$3,227.20** per loan) and maintained the lowest default rate at **5.25%**.
  - **Professional Services** ranked second in total profit (**$1,709,291.29** across 708 loans, averaging **$2,414.25**) with a **5.23%** default rate and the highest paid-off share (**16.53%**).
  - **Healthcare** also performed strongly, generating **$1,391,059.59** in total profit (**$2,410.85** average) with the lowest overall default rate at **5.03%**.
- **Highest-Risk Sectors (Which Loans Blow Up):**
  - **Restaurants** was by far the worst-performing sector, recording a massive net loss of **-$4,605,903.11** across 688 loans (averaging **-$6,694.63** per loan) driven by a **19.77%** default rate—nearly four times higher than Healthcare or Technology.
  - **Construction** (**-$825,439.73** total loss, **13.61%** default rate), **Retail** (**-$749,589.78** total loss, **11.90%** default rate), and **Agriculture** (**-$263,915.92** total loss, **10.71%** default rate) also ended in net losses due to double-digit default rates.