# Daily Progress

## November 30, 2026

### Project Setup

- Reviewed the project instructions and student guide (assigned territories: New York and New Jersey, Section 12, Peer Group 12-F)
- Created GitHub repository Capstone_2
- Created Data_Labs folder and cloned repository to local machine
- Added the five CSV data files to the repository
- Updated the README with the project description and assigned territories
- Set up JupyterLite in the browser and uploaded the notebook and data files

### Data Loading and Cleaning

- Created ishtiaq_sales_analysis.ipynb with a project description at the top
- Loaded each CSV in its own cell and checked column names, non-null counts and data types with .info()
- Verified 335,129 sales records loaded successfully
- Loaded customer_list.csv with sep='|' because it is pipe-delimited
- Removed a hidden trailing space from the sms-opt-out column name
- Converted Transaction Date from text to datetime
- Created a separate rewards-only table, dropping missing RewardsIDs and converting them to integers
- Built a one-row-per-category lookup table so merging categories would not duplicate sales

### Git Fixes

- Fixed a duplicate notebook created by a browser download using git mv
- Formatted the title cell as a bulleted list

### Q1: Territory Overview

- Filtered stores to New York and New Jersey using isin()
- Identified territory managers: Miami Vue (New Jersey, 16 stores) and See Ellefson (New York, 12 stores)
- Listed store IDs and cities for both territories

### Q2: Monthly Revenue

- Merged sales with store details and verified 69,234 rows and \$9,506,222.96 in revenue
- Calculated monthly revenue for each territory with groupby and unstack
- Built a line chart of monthly revenue, New Jersey vs. New York
- Added yearly totals with percent change, plus best and worst months for each territory

## December 1, 2026

### Q2 Fixes

- Fixed dollar signs in markdown answers displaying as math formulas by putting each amount in bold

### Q3: Store Rankings

- Calculated total revenue, transactions, months with sales and average monthly revenue for each store
- Ranked stores within each territory using rank()
- Built a horizontal bar chart of total revenue by store, colored by territory
- Checked Paterson month by month and found sales in only 14 of 48 months

### Q4: Top Rewards Customers

- Merged rewards sales with the customer list on RewardsID = cust_id
- Identified the top 5 rewards customers in each territory
- Calculated the rewards program's share of revenue in each territory

### Q5: Category Performance

- Merged sales with products and the category lookup, and verified the row count and revenue did not change
- Built pivot tables of monthly transactions and monthly revenue by category for each territory
- Compared each category's share of transactions, share of revenue and average sale
- Calculated revenue growth by category from 2022 to 2025
- Built a grouped bar chart comparing share of transactions vs. share of revenue by category

### Q6: Recommendation

- Compared revenue per store between the two territories
- Analyzed the October 2025 spike against September 2025 by category
- Compared January to March sales with an average quarter for each category
- Wrote a five-point recommendation for the next quarter (January to March)

### Final Checks

- Ran Restart Kernel and Run All Cells to confirm the notebook runs cleanly from top to bottom
- Created daily progress log

## December 2, 2026

### Presentation

- Built a 13-slide PowerPoint presentation (ishtiaq_capstone2_presentation.pptx) organized by the six questions, plus data preparation, additional analysis and the recommendation
- Recreated the notebook's three charts as editable PowerPoint charts, and added a yearly revenue chart and a category growth chart
- Added a timed 10-minute script to the speaker notes
- Wrote a 10-minute video script that alternates between the slides and running the notebook live
- Wrote a 5-minute script for the live presentation, run mostly from the notebook

## December 3, 2026

### Documentation

- Rewrote the README with findings for each question, the additional analysis and the recommendation
- Added a link to the daily progress log and a placeholder for the video link in the README
- Moved Key Findings to the end of the daily progress log

### Key Findings


- The data covers four full years: January 1, 2022 to December 31, 2025.
- New Jersey earned \$5.18M and New York earned \$4.33M in in-store revenue, and New Jersey out-earned New York in 44 of 48 months.
- New York has 4 fewer stores but earns more per store (\$360,901 vs. \$323,463) and grew faster from 2022 to 2025 (+126% vs. +112%).
- The Newark, New York, Rochester and Trenton stores earn about twice the revenue of the other stores because they get about twice the transactions.
- Paterson had sales in only 14 of 48 months, which points to a closure or missing data.
- 2024 revenue is almost identical to 2023, and several months match to the cent, so some 2023 data may have been copied into 2024.
- October 2025 was the best month in both territories, with every category up 50% or more over September.
- Technology & Accessories is 21% of transactions but 71% of revenue; Stationery is 21% of transactions but only 2% of revenue.
- Textbooks grew only 16% (NJ) and 24% (NY) from 2022 to 2025 and are 24% below an average quarter in January to March.
- Rewards members account for only about 10% of in-store revenue.
- Technology & Accessories is 21% of transactions but 71% of revenue; Stationery is 21% of transactions but only 2% of revenue.
- Textbooks grew only 16% (NJ) and 24% (NY) from 2022 to 2025 and are 24% below an average quarter in January to March.
- Rewards members account for only about 10% of in-store revenue.
