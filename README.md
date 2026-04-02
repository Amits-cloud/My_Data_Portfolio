# My_Data_Portfolio
Data Cleaning Project: World Layoffs Dataset
This project focuses on transforming a messy, raw dataset of global company layoffs into a standardized, analysis-ready format.

🔍 Key Technical Challenges Addressed:
Duplicate Removal: Implemented a CTE with ROW_NUMBER() partitioned over multiple columns to identify and delete redundant entries.

Standardization:

Fixed inconsistent industry naming (e.g., merging all 'Crypto' variants into one).

Cleaned trailing punctuation in country names using TRIM(TRAILING '.' FROM country).

Data Type Conversion: Converted the date column from a TEXT string to a proper DATE format to enable time-series analysis.

Handling Nulls: Used a JOIN on the table itself to populate missing industry data based on existing records for the same company.
