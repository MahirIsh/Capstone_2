# Capstone 2: EmporiUm Sales Territory Analysis

**Author:** Mahir Ishtiaq  
Year Up United Data Analyst Training Academy, Python Capstone

## About this project
EmporiUm is a student bookstore chain that sells textbooks, tech gear, art supplies and other products in store and online. For this project I play a junior data analyst. A marketing manager asked me to compare in-store sales in my two assigned sales territories and recommend where to focus marketing next quarter.

**My assigned territories: New York and New Jersey**

The analysis uses Python (pandas, NumPy and Matplotlib) in a Jupyter Notebook to load, clean, merge and analyze four years of in-store transaction data (January 2022 to December 2025).

## Video demo
[Watch the 10-minute walkthrough](https://1drv.ms/p/c/50f06bd31489f7c4/IQC0jkNLbetXRpf4ZecOpYZ6AVP_RdglC4-a5wR6ZboyLH4?e=liLAJ5)

## Files
| File | Description |
|---|---|
| `ishtiaq_sales_analysis.ipynb` | Main notebook with the full analysis, written answers and charts |
| `ishtiaq_capstone2_presentation.pptx` | 13-slide presentation used in the video and live presentation |
| `daily_progress.md` | Daily progress log |
| `StoreSales.csv` | One row per in-store transaction |
| `StoreDetail.csv` | Store locations, states, territory managers and regions |
| `Products.csv` | Product list with category and subcategory IDs |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Rewards member list (pipe-delimited) |

## How to run
Open the notebook in Jupyter or JupyterLite, with the five CSV files in the same folder, then choose **Kernel > Restart Kernel and Run All Cells**.

## Data preparation
- Loaded each CSV in its own cell and checked it with `.info()`
- Loaded `customer_list.csv` with `sep="|"` and removed a hidden trailing space from a column name
- Converted `Transaction Date` from text to datetime
- Kept every sale, and made a separate rewards-only copy (about 90% of sales have no RewardsID)
- Built a one-row-per-category lookup, because `CategoryID` repeats once per subcategory and a direct merge would copy every sale about 8 times
- After every merge, confirmed the New York and New Jersey data still had **69,234 rows** and **\$9,506,222.96** in revenue

## Findings

### Q1. Territory overview
| Territory | Territory manager | Stores | Store IDs | Region (director) |
|---|---|---|---|---|
| New Jersey | Miami Vue | 16 | 824 to 839 | Northeast (Michael Jarvis) |
| New York | See Ellefson | 12 | 840 to 851 | East (Ana Jilani) |

- **New Jersey stores:** Atlantic City, Bayonne, Cape May, Clifton, East Orange, Hackensack, Hoboken, Jersey City, Montclair, Morristown, New Brunswick, Newark, Passaic, Paterson, Trenton, Vineland
- **New York stores:** Albany, Brooklyn, Buffalo, Elmira, Ithaca, New York City, Oswego, Plattsburgh, Poestenkill, Queens, Rochester, Syracuse

### Q2. Monthly in-store revenue
- New Jersey earned **\$5,175,406** and New York earned **\$4,330,817** from January 2022 to December 2025. New Jersey out-earned New York in **44 of 48 months**.
- Both territories more than doubled from 2022 to 2025: New Jersey grew **112%** and New York grew **126%**.
- **October 2025** was the best month in both territories (New Jersey **\$250,830**, New York **\$185,242**).

| Year | New Jersey | New York |
|---|---|---|
| 2022 | \$879,447 | \$687,382 |
| 2023 | \$1,212,663 (+37.9%) | \$1,044,157 (+51.9%) |
| 2024 | \$1,215,290 (+0.2%) | \$1,046,676 (+0.2%) |
| 2025 | \$1,868,005 (+53.7%) | \$1,552,602 (+48.3%) |

- **Data note:** 2024 is almost identical to 2023, and some months match to the cent (December 2024 matches January 2023 in both states). Some 2023 data may have been copied into 2024.

### Q3. Store rankings
- Four flagship stores earn about **double** a typical store because they get about twice as many transactions: **Newark, NJ (\$623,164)**, **New York City, NY (\$621,565)**, **Rochester, NY (\$607,148)** and **Trenton, NJ (\$597,566)**.
- **New Jersey top 3:** Newark, Trenton, Hoboken. **New York top 3:** New York City, Rochester, Poestenkill.
- **Paterson, NJ** ranks last (**\$67,113**) but had sales in only **14 of 48 months**, which points to a closure or missing data. Leaving Paterson out, the weakest stores are Montclair, NJ (**\$261,593**) and Queens, NY (**\$288,553**).

### Q4. Top rewards customers
I matched `RewardsID` in the sales data to `cust_id` in the customer list.

| Rank | New Jersey | Total spent | New York | Total spent |
|---|---|---|---|---|
| 1 | Ben Linus | \$4,811 | Julian Bashir | \$6,039 |
| 2 | Kim Wexler | \$4,216 | Jason Morgan | \$3,919 |
| 3 | Nicky Nichols | \$4,164 | Mellie Grant | \$3,806 |
| 4 | Bart | \$3,863 | Peggy Olson | \$3,504 |
| 5 | Lieutenant Duffy | \$3,859 | Gonzo | \$3,441 |

- Rewards members bring in only **10.9%** of New Jersey revenue and **10.1%** of New York revenue. All 521 members shopped in both states, but the two top-5 lists don't overlap.

### Q5. Category performance
- **Technology & Accessories** is about **21% of transactions but about 70% of revenue** in both states, with an average sale of about **\$468**.
- **Stationery and Supplies** has the most transactions in both states (about 21%) but only about **2% of revenue**, with an average sale of about **\$10**.
- **Textbooks** are the second-biggest revenue category (about 18%), but grew only **16% (NJ)** and **24% (NY)** from 2022 to 2025. Every other category more than doubled, and **Art Supplies** grew fastest (+215% NJ, +251% NY).
- **Opportunities:** restart textbook growth, and turn frequent low-value visits (stationery, apparel, art supplies) into bigger purchases.

### Q6. Recommendation for next quarter (January to March)
1. **Spring-semester textbook campaign (top priority).** Textbooks are high value (about **\$173** per sale) but nearly flat, and they drop 24% in January to March. Launch in January as classes start.
2. **"Student bundles" that pair everyday items with tech.** Bundle textbooks, stationery and apparel with chargers and headphones to raise the value of frequent small visits.
3. **Repeat what worked in October 2025.** Find the chain-wide driver of the spike and run it again in the slowest quarter of the year.
4. **Give New York extra attention.** New York earns more per store and is growing faster. In New Jersey, confirm Paterson's status before spending money there.
5. **Grow the rewards program.** Members drive only about 10% of revenue, and more sign-ups give marketing better data for targeting.

## Additional analysis
- **Revenue per store:** New York **\$360,901** vs. New Jersey **\$323,463** over 4 years, so New York earns about 12% more per store with 4 fewer stores.
- **October 2025 spike:** revenue rose 51% to 99% over September in every category in both states, so the cause was chain-wide (likely a promotion or event).
- **January to March:** the slowest quarter overall. Textbook revenue is 24% below an average quarter, while Technology & Accessories holds steady.

## Charts
1. **Line chart:** monthly in-store revenue, New Jersey vs. New York (trend over time)
2. **Horizontal bar chart:** total revenue by store, sorted and colored by state (comparing 28 stores)
3. **Grouped horizontal bar chart:** each category's share of transactions vs. share of revenue

## Next steps
- Confirm with the data team whether 2024 data was copied from 2023
- Confirm whether the Paterson store is closed or missing data
- Find out what drove the October 2025 spike
- Track January to March results against these recommendations

## Tools
Python, pandas, NumPy, Matplotlib, Jupyter (JupyterLite), Git and GitHub
