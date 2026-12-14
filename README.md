# Adult-Income-Analytics

## 1. Dataset Selection

### Project Domain
Socioeconomic & Income Analytics

### Dataset Description
The project uses an Adult Income Dataset containing demographic, educational, employment, and financial records for income analysis. It supports the exploration of income distribution (`<=50K` vs. `>50K`), age demographics, education levels, working hours, and net capital trends across 48,790 records.

### Dataset Source
* **Dataset:** `Adult Income Dataset.xlsx` (Sheet: `adult`)
* **Format:** Excel (`.xlsx`)
* **Dataset Type:** Census / Demographic Income Data (48,790 records, 18 columns)

### Reason for Selection
The dataset was selected because of its relevance to socioeconomic and workforce income analytics and its suitability for practising data preprocessing, cleaning, transformation, and visualization. The raw dataset contained duplicate entries, placeholder missing values (`?`), inconsistent text formatting, and raw numerical fields requiring derived categorical features, providing opportunities to practise data-quality assessment and handling.

### Project Tools
* **Microsoft Excel** – Data cleaning, preprocessing, feature engineering, sorting/filtering, and PivotTable summarization
* **Power BI** – Data modelling, DAX calculations, and interactive dashboard development

---

## 2. Data Preprocessing Using Microsoft Excel

Data preprocessing is performed on the raw Adult dataset to improve data quality, maintain consistency, and prepare the data for further analysis in Power BI.

The following activities are carried out using Microsoft Excel:

### 2.1 Duplicate Removal
* Open the raw dataset in Microsoft Excel.
* Select the entire dataset (`A1:O48843`), including the column headers.
* Navigate to the **Data** tab and select **Remove Duplicates** from the **Data Tools** group.
* Select all columns to be considered when identifying duplicate records.
* Ensure that **My data has headers** is selected.
* Click **OK** to remove duplicate records.
* Review the confirmation message to identify how many duplicate values were removed and how many unique records remain (`48,790` unique records).

### 2.2 Missing Value Handling
* Used **Home → Find & Select → Replace** (`Ctrl + H`) and column filters to identify placeholder missing entries (`?`) across categorical columns (`workclass`, `occupation`, `native-country`).
* Replaced `?` entries with `"Unknown"` so missing categories remain explicit and clean for grouping.
* Verified via **Home → Find & Select → Go To Special → Blanks** that no unintended blank cells remained in the dataset.

### 2.3 Data Standardization
Inspected columns for inconsistent text entries, leading/trailing spaces, and inconsistent header formatting. Standardized categorical text values using Excel's `TRIM()` function and **Find & Replace** (`Ctrl + H`), and standardized all 18 column headers (`A1:R1`) to clean uppercase labels (`AGE`, `WORKCLASS`, `FINAL WEIGHT`, `EDUCATION`, `EDUCATION NUM`, `MARITAL STATUS`, `OCCUPATION`, `RELATIONSHIP`, `RACE`, `GENDER`, `CAPITAL GAIN`, `CAPITAL LOSS`, `HOURS PER WEEK`, `NATIVE COUNTRY`, `INCOME`, `NET CAPITAL`, `AGE GROUP`, `WORK TYPE`) using `UPPER()` followed by **Paste Special → Values**.

### 2.4 Creating Calculated Fields

#### a. Net Capital Calculation
1. Insert a new column named **`NET CAPITAL`** in Column `P` (next to `INCOME`).
2. Select cell `P2` under `NET CAPITAL`.
3. Enter the subtraction formula to compute net capital gain/loss per individual:
   ```excel
   =K2-L2

 * Press Enter and copy the formula down to row 48,791 (Ctrl + D).
 * Verify the calculated net capital values against CAPITAL GAIN (K) and CAPITAL LOSS (L).
b. Age Group Classification
 * Insert a new column named AGE GROUP in Column Q.
 * Select cell Q2 under AGE GROUP.
 * Enter the nested IF() formula to classify individuals into age groups:
   =IF(A2<30,"Young",IF(A2<=50,"Middle-Aged","Senior"))

 * Press Enter and apply the formula to all remaining records (Q2:Q48791) using Ctrl + D.
 * Verify the age group classifications against the original AGE column (A).
| Age Condition | Age Group |
|---|---|
| Below 30 (< 30) | Young |
| 30 to 50 (30 – 50) | Middle-Aged |
| Above 50 (> 50) | Senior |
c. Work Type Classification
 * Insert a new column named WORK TYPE in Column R.
 * Select cell R2 under WORK TYPE.
 * Enter the nested IF() formula to classify weekly working hours (HOURS PER WEEK in Column M):
   =IF(M2<40,"Part-Time",IF(M2=40,"Full-Time","Overtime"))

 * Press Enter and apply the formula to all remaining records (R2:R48791) using Ctrl + D.
 * Verify the generated work type categories against the original HOURS PER WEEK column (M).
| Hours Per Week Condition | Work Type |
|---|---|
| Below 40 (< 40) | Part-Time |
| Equal to 40 (= 40) | Full-Time |
| Above 40 (> 40) | Overtime |
2.5 Filtering and Sorting
 * Enabled filters across A1:R48791 via Data → Filter (Ctrl + Shift + L).
 * Filtered INCOME (Column O) to inspect <=50K and >50K subsets, then restored (Select All) so all 48,790 records remained visible.
 * Sorted the dataset by NET CAPITAL (Column P) from smallest to largest (-4356 upward) while verifying that all row attributes stayed aligned.
2.6 Pivot Table Summarization
 * Created a PivotTable on a separate summary worksheet (Pivot Summary) from adult!$A$1:$R$48791 via Insert → PivotTable.
 * Configured Rows: AGE GROUP, Columns: INCOME, and Values: Count of AGE, filtering out (blank) labels.
 * Verified that the Grand Total equaled 48,790 records (24,500 Middle-Aged, 9,807 Senior, 14,483 Young; 37,109 earning <=50K and 11,681 earning >50K).

Adult Income Analysis – Data Visualization Dashboard

1. Project Overview

This project focuses on analyzing the Adult Income Dataset using Microsoft Excel and Power BI. The main objective is to understand income patterns and identify the factors influencing individuals' income levels through interactive data visualization.

2. Project Objective

- To clean and preprocess the raw dataset using Excel.
- To analyze income distribution and patterns.
- To create an interactive dashboard using Power BI.
- To identify meaningful insights from the dataset through visualizations.

3. Tools and Technologies Used

- Microsoft Excel: Data cleaning and preprocessing.
- Microsoft Power BI: Data visualization and dashboard creation.
- GitHub: Project storage and documentation.

4. Data Preprocessing

The dataset was prepared using Microsoft Excel by performing the following operations:

- Removing duplicate records.
- Handling missing values.
- Standardizing data formats.
- Creating calculated fields where required.
- Filtering and sorting data.

5. Dashboard Visualizations

An interactive Power BI dashboard was developed with the following visualizations:

- KPI Cards: Total Records, High Income Count, High Income Percentage and Average Working Hours per Week.
- Education-wise Income Analysis: Compares income across different education levels.
- Age Group-wise Income Analysis: Analyzes income distribution among different age groups.
- Workclass-wise Income Analysis: Shows income patterns across different working classes.
- Income Distribution: Displays the distribution of individuals earning above and below $50K.
- Marital Status Distribution: Represents the distribution of individuals based on marital status.
- Gender-wise Income Comparison: Compares income levels between male and female individuals.
- Interactive Slicers: Gender, Workclass and Marital Status filters.

6. Key Insights

- A larger proportion of individuals earn $50K or below.
- Approximately 23.85% of individuals earn more than $50K.
- The Middle-Aged group has the highest number of records.
- Male records are higher than female records in the dataset.

7. Project Outcome

The project demonstrates how data preprocessing and visualization techniques can be used to transform raw data into meaningful information. The interactive dashboard helps users explore income patterns and understand relationships between different demographic and employment factors.

8. Conclusion

The Adult Income Analysis project provides a clear understanding of income distribution using Excel and Power BI. The dashboard presents important information through KPIs, charts and interactive filters, making data analysis easier and more effective.
<img width="1222" height="692" alt="IMAGE" src="https://github.com/user-attachments/assets/3a2d5c84-b00e-4a4c-88b4-0a7b728db00b" />

---


