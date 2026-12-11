# synent- task 1-Data Cleaning and Preprocessing- Radha
Task 1: Data Cleaning & Preprocessing (Titanic Dataset)

Problem Statement
Raw real-world datasets often contain missing entries, duplicate records, inconsistent column names, and incorrect data types that can distort analysis. The objective of this project is to clean and preprocess the raw Titanic dataset so it is accurate, structured, and ready for downstream exploratory analysis or machine learning modeling.

Dataset Details <br>
  • Dataset: Titanic Dataset<br>
  • Description: Contains passenger demographic and travel details such as Passenger ID, Survival status, Ticket Class, Name, Sex, Age, Siblings/Spouses aboard, Parents/Children aboard, Ticket number, Fare, Cabin, and Port of Embarkation.

Approach
1. Inspection: Checked dataset shape, summary info, null counts, and data types.
2. Handling Missing Values: Imputed missing values in numerical columns (e.g., Age) using median/mean strategies, filled categorical nulls (e.g., Embarked) with the mode, and dropped or flagged columns with excessive missing data (e.g., Cabin).
3. Removing Duplicates: Identified and removed duplicate passenger rows to ensure data integrity.
4. Data Type Conversion: Converted columns (such as Age, Fare, and categorical flags) into their appropriate numerical or category data types.
5. Column Renaming: Standardized column names into clean, readable, and consistent formats for easier querying.

Results <br>
  • Successfully eliminated missing values and duplicate entries across the dataset.<br>
  • Standardized all data types and column headers.<br>
  • Exported a clean, structured dataset ready for statistical analysis and predictive modeling.
