🎮 GameZone Dataset – Data Cleaning Project
📌 Project Overview

This project focuses on data cleaning and quality assessment of a simulated real-world transaction dataset from GameZone, an online gaming platform.

Raw datasets often contain missing values, inconsistent formats, incorrect entries, and spelling variations that can lead to inaccurate analysis.
The goal of this project was to identify data quality issues and prepare the dataset for reliable analytics and business insights.

This project demonstrates practical data cleaning techniques used by data analysts in industry workflows.

📊 Dataset Description

The dataset includes information related to:

customer purchases

refund timestamps

product information

marketing channels

customer geographic data

account creation details

Key columns analyzed:

PURCHASE_TS

REFUND_TS

USD_price

Marketing_channel

Account_creation

Region

Country_code

Product_Name

🔍 Data Cleaning Workflow

The cleaning process followed a structured data quality pipeline:

1️⃣ Data Inspection

Reviewed column formats

Checked for missing values

Identified inconsistent entries

Analyzed categorical inconsistencies

2️⃣ Issue Identification

Detected several data quality issues including:

inconsistent date formats

missing values

blank categorical fields

incorrect region codes

inconsistent product spellings

3️⃣ Data Cleaning Implementation

Applied cleaning techniques including:

date format standardization

category normalization

missing value handling

product name standardization

🧹 Data Cleaning Log

| Column            | Issue                    | Magnitude | Category     | Resolution                           |
| ----------------- | ------------------------ | --------- | ------------ | ------------------------------------ |
| PURCHASE_TS       | Inconsistent date format | 10        | Solvable     | Standardized the date format         |
| PURCHASE_TS       | Missing dates            | 1         | Not solvable | Flagged for validation               |
| REFUND_TS         | Value error              | 1         | Not solvable | Retained original value              |
| USD_price         | Zero values              | 29        | Not solvable | Preserved as potential valid records |
| USD_price         | Blank values             | 5         | Not solvable | Retained for validation              |
| Marketing_channel | Blank values             | Multiple  | Solvable     | Replaced with **Unknown**            |
| Account_creation  | Blank values             | Multiple  | Solvable     | Standardized as **Unknown**          |
| Region            | Invalid value ("X.x")    | 2         | Not solvable | Flagged for review                   |
| Region            | Blank values             | 2         | Not solvable | Preserved                            |
| Country_code      | Missing values           | Multiple  | Not solvable | Retained due to lack of reference    |
| Product_Name      | Inconsistent spelling    | 61        | Solvable     | Standardized using product table     |


📈 Data Quality Improvements
Metric	Value
Total issues identified	111+
Solvable issues resolved	Date formats, product names, categories
Remaining issues	Flagged for business validation
Dataset readiness	Improved for analysis and visualization

🛠 Tools Used

Microsoft Excel

Data validation

Text standardization

Data quality assessment techniques

💡 Key Skills Demonstrated

This project demonstrates the following data analyst skills:

Data cleaning and preprocessing

Handling missing values

Data standardization

Data quality auditing

Dataset documentation

