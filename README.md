OTT Subscription Churn Analysis & Customer Intelligence (Python • SQLite)

An end-to-end subscription analytics and customer intelligence project integrating multi-table relational data (Customer Demographics, Subscription Tiers, and Support Escalations) in SQLite and Python to identify churn drivers, quantify revenue leakage, and build a targeted retention roadmap.

📌 Project Overview & Business Challenge

In the competitive OTT streaming landscape, retaining existing subscribers is critical to protecting Monthly Recurring Revenue (MRR) and Customer Lifetime Value (CLTV). This project combines relational database querying with exploratory data analysis to answer three core business questions:
• Who is churning? Identifying high-risk cohorts across subscription plans (Basic, Standard, Premium), contract types (Monthly vs. Annual), and regions.
• Why are they leaving? Evaluating cancellation reasons and measuring the statistical impact of customer support escalations and CSAT scores on churn.
• When do they leave? Tracking monthly cancellation trends and customer tenure to pinpoint high-risk windows.

🛠️ Tech Stack & Architecture

• Language: Python 3.12
• Database & Querying: SQLite3 (PRAGMA schema inspection, SQL SELECT & GROUP BY aggregations)
• Data Wrangling & Analysis: Pandas, NumPy (multi-table LEFT JOIN merges, deduplication, ordered categorical encoding, pivot tables)
• Data Visualization: Matplotlib, Seaborn (time-series line charts, bar charts, correlation heatmaps, multi-dimensional catplot grids)

🗄️ Relational Database Schema (customer_churn.db)

Ingested and queried three relational tables from SQLite:
1. db_customer (21 records): customerid, name, country, state, gender, dob, interests, pincode
2. db_subscription (21 records): customerid, subscription_start_date, subscription_type, renewal_date, plan_type, contract_type, cancellation_date, cancellation_reason, monthly_charges, cltv, churn_score
3. db_support (9 ticket logs across 7 unique users): customerid, complaint_date, escalations, csat_score, col_1, comment

🔄 Data Cleaning & Feature Engineering Pipeline

• Schema & Text Standardization: Renamed name to customer_name, dropped sparse/empty columns (interests, pincode, col_1, comment), and standardized gender values (Men → Male, Women → Female).
• Contextual Missing-Value Imputation: Built a dynamic state → country lookup dictionary from valid rows to impute missing country values (Delhi → India, Kathmandu → Nepal, Telangana → India).
• Date Type Casting: Converted dob, subscription_start_date, renewal_date, cancellation_date, and complaint_date to datetime64.
• Many-to-One Join Deduplication: Calculated complaint_count per user and deduplicated db_support by retaining the latest ticket (sort_values('complaint_date').drop_duplicates('customerid', keep='last')) before merging all three tables cleanly (21 rows × 23 columns) without fan-out duplication.
• Engineered Features:
	• churn_flag: Binary target (1 if cancellation_date is present, else 0)
	• tenure_days: Active service duration calculated from subscription_start_date to cancellation_date (or current date for active subscribers)
	• churn_risk: Segmented users into low (<50), med (50–69), and high (≥70) risk tiers based on churn_score
	• Ordered categorical encoding (Basic < Standard < Premium, Monthly < Annual, low < med < high) for accurate correlation matrix analysis

📊 Key Business Insights & KPIs


Metric / Dimension	Key Finding	Business Implication
Overall Churn & Retention
	28.57% Churn Rate (6 of 21 users) | 71.43% Retention Rate	Healthy baseline retention, but concentrated risk pockets require targeted intervention.
Revenue & CLTV Impact
	$395.79 total monthly revenue ($18.85 ARPU), with $73.94/mo MRR at risk (~18.7% revenue loss) and $2,047 CLTV lost.	Retaining the 6 churned users preserves over $2K in lifetime value.
Contract Type Disparity
	Monthly contracts churn at 55.6% vs. 8.3% for Annual contracts (6.7x higher churn).	Monthly billing exposes the platform to rapid exit; annual lock-in dramatically stabilizes retention.
Subscription Plan Tier
	Basic plan churns at 60.0% (3/5 users), compared to 22.22% for Standard (2/9) and 14.29% for Premium (1/7).	Higher-tier subscribers show stronger product stickiness; Basic tier suffers from price/content sensitivity.
Support Escalation Correlation
	19.05% Escalation Rate (0.43 avg complaints/user) with a strong positive correlation (r = 0.77) between support escalations and churn.	Unresolved or escalated support tickets are the single strongest behavioral predictor of imminent cancellation.
Customer Tenure & Timing
	Average customer tenure is 1,452 days (~4 years); cancellations peaked in September 2024, with Karnataka showing the highest regional concentration.	Audit September 2024 product/pricing changes and investigate regional service issues in Karnataka.


💡 Actionable Recommendations

1. Launch Monthly-to-Annual Migration Campaigns: Offer discounted annual upgrade incentives (e.g., 2 months free) to Monthly Basic and Standard subscribers to reduce their 55.6% churn rate.
2. Implement an Escalation Early-Warning Workflow: Because support escalations correlate at r = 0.77 with churn, trigger mandatory proactive outreach (account credits, priority tech support, or content recommendations) whenever a ticket is escalated (escalations == 'Y').
3. Prioritize High-CLTV At-Risk Accounts: Rank high and med churn-risk users by CLTV to deploy personalized retention offers to high-value Premium and Standard subscribers first.
4. Audit Basic Plan Value & Regional Experience: Review September 2024 billing/content updates and investigate service quality complaints in Karnataka to address root cancellation drivers (Too expensive, Not enough content, Poor streaming quality).
