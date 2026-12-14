# Amazon Product Reviews: Pricing, Ratings & Category Analysis

An interactive bilingual (**English / Arabic**) Power BI report analyzing Amazon product pricing, discount depth, brand performance, category trends, and customer review behavior.

## Executive Summary & Headline KPIs

* **Total Validated Reviews:** 9,205
* **Average Rating:** 4.09 / 5
* **Analyzed Products:** 1,350
* **Average Discount:** 46.31%

## Data Architecture & Star Schema

The raw CSV (`Portfolio - Amazon.csv`, 16 columns) originally stored multiple comma-separated reviews, user IDs, and user names inside single product rows, along with pipe-delimited category strings and currency symbols (`₹`). 
I used Power Query to transform the data into a star schema.:

* **Fact Table (`Fact Review`):** Review-level records (`Product ID`, `User ID`, `Review ID`, `Discounted Price`, `Actual Price`, `Discount Percentage`, `Rating`, `Rating Count`).
* **Dimension Table (`Dim Product`):** Unique products (`Product Id`, `Product Name`, `Brand`, `Category`, `Sub Category`) with standardized brand names and category/sub-category splits.
* **Dimension Table (`Dim User`):** Unique reviewers (`User ID`, `User Name`) deduplicated after un-nesting.


### Key Power Query Cleaning & Integrity Steps

* **Data Types & Currency:** Removed rating errors, dropped unused text/link columns (`Product Link`, `Img Link`, `Review Content`, `Review Title`, `About Product`), stripped `₹`, and cast prices, discount percentages, ratings, and rating counts to proper types.
* **Category & Brand Extraction:** Split `Category` on `|` into `Category` and `Sub Category`; cleaned product names (`Text.Trim`, `Text.Clean`, extra spaces), extracted the leading token as `Brand`, stripped symbols (`™`, `®`, `,`), and mapped edge cases/noise to standardized brand names or `Unknown`.
* **Safe Un-Nesting (`List.Zip`):** Split `Review Id`, `User Id`, and `User Name` into lists and zipped them position-by-position before expanding rows—preventing Cartesian cross-join multiplication (such as 8 reviews turning into 64 combinations).
* **Integrity Validation:** Verified that `Review Id`, `User Id`, and `User Name` lists matched in count per row; 12 out of 1,465 products failed this check (likely due to stray commas inside names) and were excluded transparently, followed by deduplication on `Review ID` and `User ID`.

## Report Pages & Navigation

* **Start:** Bilingual landing screen (`EN` / `AR`) with hover tooltips and navigation controls.
* **About The Project:** Bilingual project narrative covering goal, challenge, cleaning steps, the `List.Zip` integrity fix, star-schema model, and outcomes.
* **DashBoard:** Executive view featuring KPI cards, *Review Count by Rating*, *Review Count by Category*, *Products by Discount Bucket*, *Avg Rating by Brand*, *Avg Price and Avg Rating (Product) by Category*, and *Rating Count (Product) by Rating*.
* **Data Insights-EN & Data Insights-AR:** Dedicated English and Arabic insight summaries interpreting pricing, discounting, category volume, and brand/rating patterns.

## Key Insights

* **Heavy Discounting Culture:** With an average discount of 46.31% and most products falling into the `50%+` discount bucket, markdowns are widespread—warranting checks on whether deep discounts lift demand or reflect inflated list prices.
* **Category Concentration vs. Price-Rating:** *Home&Kitchen*, *Electronics*, and *Computers&Accessories* account for most review activity, while higher prices do not automatically guarantee higher average ratings across categories.
* **Ratings & Brands:** Ratings cluster heavily around 4–4.5 stars, popular products generally maintain solid ratings, and brands such as *Logitech*, *SanDisk*, *Duracell*, *Classmate*, and *TP-Link* stand out on average rating.

## Repository Contents

* `*.pbix` — Power BI report file (model, DAX measures, bookmarks/navigation, and visuals).
* `/power-query` — M scripts for `Fact Review`, `Dim Product`, and `Dim User`.
* `/images` — Screenshots of the report pages (`Start`, `About The Project`, `DashBoard`, `Data Insights-EN`, `Data Insights-AR`).
* `/Business Recommendations & Actionable Suggestions`.

## Setup & Local Path Note

The Power Query scripts currently reference a local file path (`C:\Users\Hassa\Downloads\Portfolio - Amazon.csv`). To refresh the dataset on another machine, place the CSV locally, open **Transform Data** in Power BI Desktop, and update the `Source` step file path (or bind it to a Power BI parameter)[cite: 1].