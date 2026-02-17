# Project Overview
This project is a comprehensive **Excel Dashboard** designed to analyze the recruitment trends of the Class of 2023. Using a dataset of **215 candidates**, this tool transforms raw academic and employment records into actionable insights for the placement cell.

The dashboard provides a high-level view of placement rates, salary packages across specializations (Marketing, Finance, HR), and the impact of prior work experience on employability.

# Key Insights (Executive Summary)
*Based on the analysis of the `Student_Placement_Report 2023.xlsx` file:*

| KPI | Value |
| :--- | :--- |
| **Total Students** | 215 |
| **Placement Rate** | **68.84%** |
| **Avg. Employability Score** | 72.23 |
| **Avg. Salary (Mkt & Finance)** | ₹2,98,852 |
| **Avg. Salary (Mkt & HR)** | ₹2,70,377 |
| **Top Job Location** | Chennai |

# Excel Features & Skills Used
This project demonstrates the following Excel capabilities:

* **Data Cleaning:** Handling "Not Applicable" values and standardizing text formats for 215 records.
* **Pivot Tables:** Aggregating data to compare "Placed" vs. "Not Placed" students by gender and degree.
* **Advanced Formulas:** Usage of `IF`, `VLOOKUP`, and `AVERAGEIFS` to calculate salary bands and academic trend ratios.
* **Interactive Slicers:** Dynamic filtering by **Gender**, **Specialization**, and **Work Experience**.
* **Conditional Formatting:** Highlighting top salary packages and identifying students with low employability scores.
* **Visualization:**
    * *Bar Charts:* Comparison of specialization salaries.
    * *Donut Charts:* Placement status distribution.
    * *Trend Lines:* Academic performance from 10th grade to MBA.

# Project Structure
The Excel workbook consists of the following key sheets:

1.  **Candidate Records (Raw Data):** The master dataset containing Student IDs, Grades (10th, 12th, UG, PG), and Placement status.
2.  **Analysis (Pivot Tables):** The backend sheet where data aggregation and calculations are performed.
3.  **dashboard (Executive View):** The final interactive presentation layer containing the KPIs and charts.

##  Dataset Dictionary
Key columns used in the analysis include:

* **Academic Scores:** `Secondary_Education_Percentage`, `Higher_Secondary_Percentage`, `Degree_Percentage`.
* **Specialization:** `Postgraduate_Specialization` (Mkt&Fin vs. Mkt&HR).
* **Employability:** `E_Test_Score` and `Work_Experience`.
* **Outcome:** `Placement_Status`, `Salary`, and `Company_Name` (e.g., Google, HDFC Bank, Deloitte).

##  How to Use-
1.  Download the **`Student_Placement_Report 2023.xlsx`** file from this repository.
2.  Open the file in **Microsoft Excel**.
3.  Navigate to the **Dashboard** sheet.
4.  Use the **Slicers** on the left to filter the data (e.g., click "Male" to see male placement stats, or "Mkt&Fin" to see Finance salaries).

# Screenshot
<img width="1000" height="600" alt="Top 5 hiring locations" src="https://github.com/user-attachments/assets/dae27a45-d758-4d59-adcc-dd2694f2ded6" />
<img width="700" height="700" alt="Overall Placement Distribution" src="https://github.com/user-attachments/assets/2f8ac3e0-c1eb-419d-ada5-313121f242a3" />
<img width="1000" height="600" alt="Impact of prior work experience on placement" src="https://github.com/user-attachments/assets/114bae1e-6b0f-426d-b726-19d3373984a8" />
<img width="1000" height="600" alt="Average Annual Salary" src="https://github.com/user-attachments/assets/30486cbd-e77e-4ee7-a894-cc34374a0c22" />
<img width="1200" height="700" alt="Academic Scores Distributions" src="https://github.com/user-attachments/assets/0aef50f6-21e8-427a-9d04-863f042ed2a8" />

## Contributing
Suggestions for new visualizations or formula optimizations are welcome!
