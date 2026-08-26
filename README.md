Power BI Assignment 1 — Data Transformation & Data Modeling
Overview
This repository contains a Power BI Desktop file (.pbix) built as an assignment on data transformation (Power Query) and data modeling. It uses an orders/sales dataset (order-level transactions with category, sub-category, amount, order date, and a state/region field) alongside a sales-target dataset, and combines them into a small data model with a one-page summary report.
File
Power_BI_Assignment_1___Data_Transformation___Data_Modeling.pbix
Data Model
The model contains the following tables/queries, each representing a distinct transformation step or analytical view built in Power Query:
Table	Purpose
Order Data	Base/raw imported orders table
Order Details	Cleaned orders table with Category, Sub-Category, and Amount
Sales target	Target values by Category
Target by month	Sales target broken out by month (Order Date hierarchy)
Total Amount by Sub-Category	Aggregated total order amount per Sub-Category
Profit By Category	Profit rolled up by Category
Sales in Tamil Nadu	Orders/sales filtered to the Tamil Nadu region
Count of order ID	Row/order count summary
List of Orders	Flattened list of individual orders
Orders dates in Descending order	Orders sorted by date, most recent first
These tables illustrate common Power Query transformation techniques: filtering, grouping/aggregation, sorting, and derived summary tables, along with relationships wired together in the data model (visible in Power BI's Model view).
Report
The report has a single page ("Page 1") with four visuals:
Combo chart (line + stacked column) — Amount by Category, from Order Details
Pie chart — Target by Category, from Sales target
Line chart — Target by Month (using the Order Date hierarchy), from Target by month
Funnel chart — Total Amount by Sub-Category, from Total Amount by Sub-Category
