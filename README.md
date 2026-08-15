# BingePlay Streaming Analytics 🎬📊

A comprehensive SQL-based analytics project for **BingePlay**, a fictional Indian OTT streaming platform. This project answers 12 real-world business questions ranging from foundational revenue tracking to advanced behavioral intelligence, simulating the day-to-day work of a product data analyst.

## 📌 Project Overview
BingePlay launched with three subscription tiers, a catalog of 100 shows, and roughly 3,000 users. This repository contains the MySQL queries built to analyze user behavior, subscription trends, and content performance over a 6-month period. 

The queries are structured into three tiers of complexity, focusing heavily on readability, accurate `NULL` handling, and correct scoping of window functions.

## 🛠️ Tech Stack
* **Database:** MySQL
* **Tools:** MySQL Workbench, Jupyter Notebook (SQLAlchemy + PyMySQL)
* **Core Concepts Applied:** 
  * Advanced Joins & Subqueries
  * Window Functions (`LAG`, `ROW_NUMBER`, `OVER`)
  * Gaps-and-Islands Problem Solving (Consecutive Engagement)
  * Anti-Joins / Existence Checks (`NOT EXISTS`, `IS NULL` traps)
  * Multi-level Aggregation

## 🗄️ Database Schema
The analysis is performed across 5 interconnected tables:
1. `users` (3,000 rows): Demographics and signup details.
2. `subscriptions` (4,497 rows): User subscription history, plan types, and statuses.
3. `shows` (100 rows): Catalog details including IMDB ratings and language.
4. `watch_sessions` (100,351 rows): Daily viewing logs per user and show.
5. `ratings` (5,000 rows): User ratings for specific shows.

## 🚀 Key Analytical Solutions
This project solves complex product questions, including:
* **Churn Signal Detection:** Identifying users whose monthly watch minutes dropped by 50% or more month-over-month using `LAG()` functions.
* **Consecutive-Week Engagement:** Detecting highly engaged users who watched content in 4+ consecutive weeks (solving the classic gaps-and-islands problem).
* **Binge Day Detection:** Grouping logic to isolate days where a single user watched the exact same show 5+ times.
* **Over-Paying User Identification:** Using anti-existence checks to find Premium/Family tier users who exclusively consume Basic-tier content, making them prime targets for downgrade retention offers.

## 💻 Setup & Execution
1. Clone this repository.
2. Run the `shopkart_setup.sql` and `bingeplay_setup.sql` scripts in MySQL Workbench to initialize the schema and populate the mock data.
3. Execute the SQL queries provided in the `queries/` folder or run the integrated Jupyter Notebook to view the pandas output.

## 👨‍💻 Author
**Dhruv** 
*Built as part of The Unlox Academy DA/DS Track Minor Project.*
