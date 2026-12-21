# Sales CRM Analytics: Where Do We Win and Lose Deals?

Final project, Business Analytics. I analyse the CRM of a B2B software sales team with SQL and give recommendations to the Head of Sales.

**📄 [Read the manager memo (PDF)](Manager_Memo.pdf)**   <!-- ← file name must match the PDF in this repository -->

## Business context
A B2B software company sells to companies in 11 industries across Europe through SDRs (lead qualification) and Account Executives (closing). The CRM holds 2,000 deals created between May 2024 and April 2025. The question for this project: **where does the sales team win, where does it lose, and what should the Head of Sales change?**

## Main findings
- **Every lost deal (735 of 735) is lost right after the Demo stage.** No lost deal ever reached Proposal; all 567 won deals did.
- **Lead source matters:** Customer Referral wins 64% of deals, Outbound by AEs 60%, Paid Ads only 28%, Outbound by SDRs 33%.
- **Deals with 3+ customer contacts win 56%** of the time, one contact only 38%.
- **KPIs:** win rate 43.5%, average deal €39.6K, sales cycle 56 days, quota attainment 93.5%, weighted open pipeline €8.2M.
- Full findings, recommendations and limits are in the memo.

## Database
SQLite database `sales_crm.db` with 8 related tables:

| Table | Rows | Meaning |
|---|---|---|
| accounts | 1,200 | customer companies (industry, country, segment) |
| contacts | 4,205 | people at the accounts |
| reps | 20 | SDRs and Account Executives with quota |
| deals | 2,000 | opportunities: stage, Won/Lost/Open, amount, discount, lead source |
| deal_contacts | 4,021 | which contacts take part in which deal |
| activities | 33,054 | emails, calls, meetings, demos |
| stage_history | 10,848 | when each deal entered / left each funnel stage |
| intent_signals | 1,072 | buyer-intent signals per account |

## Repository structure
- `data/` the 8 source CSV files
- `load_data.py` builds `sales_crm.db` from the CSV files
- `run_sql.py` runs a `.sql` file and prints the results
- `sql/01_schema.sql` table structure, keys, indexes
- `sql/02_data_quality.sql` checks for missing values, duplicates and logical errors
- `sql/03_business_questions.sql` 8 manager questions answered with SQL (JOINs, CTEs, window functions)
- `sql/04_kpis.sql` 5 KPIs with definitions
- `sql/05_summary_report.sql` summary report built with SQL
- `results/` saved output of every SQL file
- `Manager_Memo.pdf` the memo for the manager

## How to run the queries
Requirements: Python 3.8+ (no extra packages needed).

1. Build the database (optional, `sales_crm.db` is already included): 
   `python load_data.py`
2. Run any SQL file and see the result tables: 
   `python run_sql.py sql/03_business_questions.sql` 
   (also `sql/02_data_quality.sql`, `sql/04_kpis.sql`, `sql/05_summary_report.sql`)
3. For interactive work open `sales_crm.db` in [DB Browser for SQLite](https://sqlitebrowser.org) and use the *Execute SQL* tab.

## Business questions
1. How much revenue do we close each quarter and how fast do we grow?
2. Which lead sources give the best win rate, revenue and cycle time?
3. Do deals with more customer contacts close more often?
4. How is each AE doing against quota?
5. Where in the funnel do deals wait, and at which stage do we lose them?
6. How long is the sales cycle by segment, for won vs lost deals?
7. Which customer industries convert best?
8. Does prior buyer intent and sales engagement help us win?

## KPIs
Win rate, average deal size, average sales cycle, quota attainment, weighted open pipeline (definitions are in `sql/04_kpis.sql`).

## Data-quality notes
- No duplicate keys and no broken foreign keys. 698 open deals have no `close_date` (expected).
- 244 deals have `close_date = 2025-04-30`, the day of the CRM export, so April 2025 revenue is inflated. Growth is judged on full quarters only, and win rate without these deals is 41.7% (43.5% with them).
- 54 e-mail addresses are shared by several contacts and 1,482 activity rows repeat (same deal, contact, type and day). They were kept and listed as a limitation.
- The CRM flag `multithreaded` does not simply mean "more than one contact", so question 3 uses the real contact count from `deal_contacts`.
- Discounts exist only on won deals (they are recorded at closing), so they cannot be used to predict wins.

## Limitations
One year of history and no cost data, so profitability and acquisition cost were not measured. Relationships found in the data (contacts, intent, lead source) are associations, not proven causes.
