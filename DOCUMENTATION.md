# P10 — Food-Delivery Sales Analysis: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer restaurants: I take their food-delivery order history and turn it into a Power BI dashboard and a short best-sellers report that says which dishes make the money, when orders peak, and where delivery is losing repeat customers.

This document explains the whole project in order. It covers the problem, the data, the model, the calculations, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The restaurant in this sample, "Lahore Food Co", is fictional. All 1,800 orders are SAMPLE data. I generated them with a script in this repo. No real restaurant and no real orders are involved. The model, the DAX measures, the dashboard design, and the report are the real product here. The numbers only prove that the method works.

A second honest note. There is no `.pbix` file in this repo. Power BI Desktop on Windows is needed to author a real `.pbix`, and faking one would be dishonest. Instead this repo ships everything a real build needs: a clean star-schema model, the DAX measures, and a step-by-step build guide. It also ships preview renders of the same data. Those renders were made with matplotlib and are labelled as renders. They are not Power BI screenshots. On a real order, the buyer gets the finished `.pbix` built in Power BI Desktop from this exact model, and the best-sellers report rebuilt from their own order export.

## 1. Overview

This project turns a restaurant's order history into two things.

The first is a Power BI dashboard design: KPI cards, a monthly trend, category and top-item views, orders by hour, and slicers by channel and area. The repo carries the model, the DAX, and the build guide for it, as explained above.

The second is a 2-page PDF best-sellers report that an owner can act on without opening Power BI. It carries a headline, a top-10 sellers table, a category table, a top-10 chart, a peak-hours and delivery read, and 5 actions in priority order.

The sample covers one quarter, 1 July to 30 September 2026. That is 92 days. There are 1,800 orders and 3,296 order lines. The menu has 24 items in 6 categories. Orders come from 6 Lahore areas and 3 channels: App, Website, and Phone.

The key design choice is the grain. The model holds one row per order line, not one row per order. That is what lets the dashboard answer item and category questions. But it creates one trap, and the whole project is built around not falling into it: the delivery fee and the delivery time belong to the order, and they are repeated on every line of that order. Any total over orders must count each order once, never sum over lines. Section 6 and section 7 explain how the schema, the DAX, and the checks all guard that point.

Every number in the PDF report is recomputed from the CSV by the build script. Nothing is typed into the report by hand. Even the names in the actions — the top sellers, the slowest area, the slowest category, the biggest and smallest channels — are computed from the data, so the same script stays true on a real client's export. A check in `src/checks.py` enforces that: it fails if sample names are hardcoded in the report script.

The tools are plain on purpose:

- Power BI Desktop with DAX for the finished dashboard on a real order. The measures are in `dax/measures.dax`.
- SQL star schema in SQLite for the model. The DDL is in `sql/schema.sql`.
- Python with pandas, matplotlib, and reportlab, pinned in `requirements.txt`, for the generator, the preview renders, and the PDF report.

There is no server and no paid service in this project.

## 2. Business problem

A restaurant owner knows the sales total. The total hides the story.

Which dishes actually earn? A cheap item can lead on orders and still bring in less money than a pricey dish ordered half as often. When do orders peak? Staffing riders evenly across the day wastes money in quiet hours and loses orders at the peak. Where is delivery slow? A slow area loses repeat customers quietly, and the owner blames the food.

So the owner guesses. The guess usually pushes the wrong dish, staffs the wrong hours, and spends on ads in the area where delivery already fails.

The business question behind this project is:

> "Which dishes actually make us money, when do orders peak, and where is delivery losing us repeat customers?"

That gave me four requirements for the build:

1. **Money and volume side by side.** Every dish view shows sales in PKR and order count together, because the two rankings are different decisions.
2. **Order-level facts counted once.** Delivery fees, delivery times, and order counts must never be inflated by the line grain. A wrong fee total destroys trust in every other number.
3. **Peak hours as a staffing answer.** Orders by hour, grouped into the lunch and dinner peaks, so the owner staffs the peak instead of the day.
4. **Actions in priority order.** A short list that says do this first, with the number behind each action. A dashboard with no order of action is decoration.

## 3. What it delivers

The deliverables are the report, the model, the measures, and the build guide. All of them are in this repo, apart from the local database file, which is rebuilt by script and not committed.

**The best-sellers report.** `outputs/best_sellers_report_SAMPLE.pdf` is 2 pages, A4, and it opens with a clear SAMPLE warning so it can never be passed off as a real client's results. In order, it carries:

- **Headline.** 1,800 orders brought in PKR 1,591,120 of food sales plus PKR 121,760 in delivery fees, PKR 1,712,880 total revenue. Average order value is PKR 884. Average delivery is 32.6 minutes, and 8.4% of orders took over 45 minutes. Average rating is 4.31 out of 5 from 1,268 rated orders.
- **Top 10 best sellers table.** Rank, item, category, quantity, orders, and sales. Chicken Karahi (half) leads on money at PKR 195,500 from 169 orders. Chicken Biryani is second on money at PKR 134,050 but first on reach, with 281 orders.
- **Sales by category table.** BBQ & Grill leads at PKR 389,280, 24.5% of food sales. Desserts trail at PKR 84,530, 5.3%.
- **Top-10 chart.** The same top 10 as a bar chart, also saved on its own in the previews folder.
- **Peak hours and delivery read.** Lunch 13:00–15:00 carries 30.6% of orders and dinner 19:00–22:00 carries 33.1%. The slowest area is Johar Town at 39.3 minutes average, against Gulberg at 26.8.
- **5 actions in priority order.** Menu order follows sales order; bundle the slow category as a cheap add-on; staff the two peaks first; fix Johar Town delivery before ads there; push the App channel and move Phone orders onto it. Each action carries its figure.
- **Method note.** How the numbers were computed, the delivery-fee rule, and the honest note that the charts are renders, not Power BI screenshots.

**The model.** `data/processed/` holds the star schema as three Power BI-ready CSVs: `fact_order_lines.csv` with 3,296 rows, `dim_item.csv` with 24 rows, and `dim_date.csv` with 92 rows. `sql/schema.sql` holds the same schema as DDL. `src/build_model.py` also builds the model as a local SQLite database, `data/model.db`, which is gitignored and rebuilt on demand.

**The DAX measures.** `dax/measures.dax` holds 10 copy-paste measures: Total Food Sales, Total Delivery Fees, Total Revenue, Orders, Average Order Value, Average Delivery Minutes, Slow Orders %, Food Sales Share %, Top Item Sales, and MoM Food Sales Growth %. The order-level measures take each order once, as section 7 explains.

**The build guide.** `dashboard/powerbi-build-guide.md` walks through import, relationships, measures, and the exact visual layout in about 15 minutes. It ends with the four card values the dashboard must show with no slicers active, so a wrong relationship is caught before anyone trusts a visual.

**Preview renders.** `dashboard/previews/` holds 4 charts of the same data: monthly trend, sales by category, top 10 items, and orders by hour. They show a buyer the dashboard's shape without Power BI.

**Insights.** `outputs/insights.md` states the 3 key findings and 3 recommendations in plain English, with the numbers behind them.

**Checks.** `src/checks.py` runs 26 checks over the CSV, the SQLite model, the PDF, and the report script. All 26 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not run the restaurant's ordering, ads, or rider fleet. It does not include a finished `.pbix` in the repo, for the honest reason stated at the top. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/orders_SAMPLE.csv`. It is in this repo. It holds 3,296 SAMPLE order lines for the fictional Lahore Food Co, covering 1,800 orders dated 1 July to 30 September 2026. All 92 days of the quarter carry orders.

I generated the file with `src/build_model.py`. The script uses random seed 10. Re-running it reproduces the identical CSV. Anyone can regenerate the data and get the same numbers I report here.

The generator is built to behave the way delivery orders usually behave, so the analysis has a realistic shape to find. The menu has 24 items in 6 categories — Biryani, BBQ & Grill, Fast Food, Desi Curries, Beverages, and Desserts — each with a realistic PKR price and a popularity weight. Chicken Biryani is the most popular item by weight; the pricey Chicken Karahi (half) at PKR 850 sits in the middle. Areas carry different order weights and different typical delivery times: Gulberg is fast at a 26-minute base, Johar Town slow at 38. Channels are weighted App 58, Website 27, Phone 15. Payment is weighted COD 55, Card 30, Wallet 15. Order hours follow a lunch and dinner peak pattern. Weekend days, Friday to Sunday, carry a 1.25 order weight. Each order has 1 to 4 lines, and each line a quantity of 1 to 3. Delivery time is drawn around the area base, with a floor of 18 minutes and an occasional slow outlier. About 70% of orders carry a rating of 1 to 5, weighted toward 5 and 4. The delivery fee is PKR 80 per order, free when the order's food reaches PKR 1,500.

I state the generator's shape openly for a reason. The sample is designed so a pricey dish can win on money while a cheap dish wins on orders, so two peaks carry most of the day, and so one area is clearly slow. The analysis then finds that pattern. On a real client's export, the pattern will be whatever their data says, and the same code will report it. The method is the product. The pattern in the sample is illustrative, not evidence about any real restaurant.

The CSV has 15 columns. The grain is one row per order line:

| Column | Meaning |
|---|---|
| `order_id` | Order key, `LFC-00001` to `LFC-01800`. Repeats across the lines of one order. |
| `order_date` | Order date, `YYYY-MM-DD`. |
| `order_hour`, `order_minute` | Time of the order. Peaks are built in. |
| `area` | Gulberg, DHA, Model Town, Johar Town, Cantt, or Township. |
| `channel` | App, Website, or Phone. |
| `payment_method` | COD, Card, or Wallet. |
| `item` | Menu item name. 24 distinct items. |
| `category` | The item's category. 6 distinct categories. |
| `quantity` | Units of this item on this line, 1 to 3. |
| `unit_price_pkr` | Menu price in PKR. |
| `line_total_pkr` | Quantity × unit price. Checked on every row. |
| `delivery_fee_pkr` | PKR 80 per order, PKR 0 when food is PKR 1,500 or more. Repeated on every line of the order. |
| `delivery_minutes` | Order-level delivery time. Repeated on every line of the order. |
| `rating` | 1 to 5 when the order was rated, blank otherwise. |

Totals across the sample, recomputed from the CSV: food sales PKR 1,591,120; delivery fees PKR 121,760 counted once per order; total revenue PKR 1,712,880; 4,196 units sold; 278 free-delivery orders, 15.4% of orders. Channels split App 1,041 orders, Website 488, Phone 271. Payment splits COD 1,006 orders, Card 529, Wallet 265.

One data fact needs stating plainly, because it is the trap this project is built around. Summing `delivery_fee_pkr` over all 3,296 lines gives PKR 198,240. That is 1.63 times the true PKR 121,760, because the fee repeats on every line. The same trap applies to delivery minutes and to any order count. Every measure, script, and check in this repo counts orders once. Section 7 shows how.

There are no customer names and no payment details in this data, by design. The data dictionary lives in `data/README.md`, and this section repeats it so the document stands alone.

For a real client, their order export replaces this CSV in the same columns. The schema, DAX, and layout already fit. Section 10 and section 12 explain honestly what has to change in the scripts for that reuse, because the generator script writes the sample rather than reading an export.

## 5. Architecture / pipeline

The pipeline has three small scripts. Each one does one job.

```text
src/build_model.py ──▶ data/raw/orders_SAMPLE.csv      (seed 10)
        │              data/model.db                    (local, gitignored)
        │              data/processed/*.csv             (Power BI-ready)
        │                       │
        │                       ▼
        │              dashboard/powerbi-build-guide.md + dax/measures.dax
        │                       │
        │                       ▼
        │              Power BI Desktop dashboard       (built on a real order)
        ▼
src/build_report.py ──▶ dashboard/previews/*.png        (4 renders)
        │               outputs/best_sellers_report_SAMPLE.pdf
        ▼
src/checks.py ──▶ 26 pass/fail checks on the CSV, the model,
                  the PDF, and the report script
```

**Step 1: generate and load.** `src/build_model.py` generates the SAMPLE orders, writes the raw CSV, creates the SQLite star schema from `sql/schema.sql`, loads the fact and dimension tables, and exports the three processed CSVs for Power BI. It prints the order count, line count, food sales, delivery fees, total revenue, date range, and average delivery. Seed 10 makes the output identical on every run.

**Step 2: build the report.** `src/build_report.py` reads the raw CSV and recomputes every figure the report needs: headline totals, monthly sales, category sales, the top 10 items, hourly orders, average delivery by area, and channel counts. It also computes the names the actions talk about. Then it draws the 4 preview renders with matplotlib and assembles the PDF with reportlab. It prints the order count, food sales, total revenue, and the output paths.

**Step 3: check.** `src/checks.py` recomputes the expected values from the CSV, confirms the SQLite model agrees with the CSV, confirms the PDF exists and is non-trivial, and confirms the report script hardcodes no sample names. It exits with a failure code if any check fails. Section 9 gives the details.

**The Power BI path** sits beside the scripts. The build guide imports the three processed CSVs, creates two relationships, pastes the 10 DAX measures, and lays out one dashboard page: 4 KPI cards, a monthly trend line, a category bar chart, a top-10 item bar chart, an orders-by-hour column chart, an item table, and slicers for channel, area, and month.

One design point runs through the build. The report text is assembled from computed values, not typed around them. The headline, the tables, and the numbers and names inside the actions all come from variables the script calculated from the CSV. If the data changes, the report changes with it. The checks script guards this with its no-hardcoded-names check, because a typed-in top-seller name would be silently wrong on a real client's data.

## 6. Database design

The model is a small star schema. One fact table, two dimension tables. The DDL is in `sql/schema.sql` and loads into SQLite as-is. The type names are also valid in PostgreSQL.

**`fact_order_lines`** — one row per order line, 3,296 rows. Columns: `order_id`, `date_id`, `order_hour`, `area`, `channel`, `payment_method`, `item_id`, `quantity`, `unit_price_pkr`, `line_total_pkr`, `delivery_fee_pkr`, `delivery_minutes`, and `rating`. The `item_id` column references `dim_item`. The `date_id` column references `dim_date`. There is no separate line key; an order's lines are identified by the order id together with the item. Area, channel, and payment stay on the fact table as low-cardinality text, because they work directly as slicers and a dimension table for each would add joins without adding meaning.

**`dim_item`** — one row per menu item, 24 rows. Columns: `item_id` as primary key, `item`, `category`, and `unit_price_pkr`. The dimension is built from the menu list, not from the orders, so a menu item with zero sales would still appear in the model. In this sample every item sold, but the design does not depend on that.

**`dim_date`** — one row per date, 92 rows. Columns: `date_id` as primary key in `YYYY-MM-DD` form, `month` as `YYYY-MM` text, and `weekday` as the day name. The dimension is built from the dates present in the orders. In this sample that is all 92 days of the quarter with no gaps.

Relationships in Power BI are many-to-one with single cross-filter: fact to `dim_item` on `item_id`, and fact to `dim_date` on `date_id`. No relationship is needed for area, channel, or payment.

Two design facts need stating plainly.

First, the order-level facts live on the line-grain fact table. `delivery_fee_pkr`, `delivery_minutes`, and `rating` repeat on every line of an order. That is deliberate — it keeps one fact table and lets every visual slice by item, area, channel, and date at once — but it means order-level totals must deduplicate by `order_id`. The DAX measures do this, the Python scripts do this, and the checks prove the totals. The schema file and the DAX file both carry this warning in comments.

Second, some raw columns do not reach the fact table. `order_minute` is dropped, because the dashboard works at hour grain. The item name and category move to `dim_item`. The unit price is kept on both the fact and the dimension: on the dimension it is the menu price, on the fact it is the price actually charged on that line, which is what a real export would carry if prices changed mid-quarter. The rating is stored as text in the fact table, blank when unrated, matching the CSV.

The processed CSVs in `data/processed/` are straight exports of the three tables, so Power BI imports the model without touching SQLite. The SQLite file `data/model.db` is a local build artefact. It is gitignored, it is not in the repo, and `src/build_model.py` rebuilds it. The checks script needs it, which section 10 states in the run steps.

## 7. Transformation & analysis logic

This section lists every calculation, so the logic can be checked against the CSV.

### The money definitions

Food sales is the sum of `line_total_pkr` over all lines: PKR 1,591,120. That is a clean sum, because each line's total belongs to that line alone.

Delivery fees is the sum of the fee counted once per order: PKR 121,760. In Python this is the sum over one row per `order_id`. In DAX the measure iterates over the distinct order ids and takes the fee once from each:

```text
Total Delivery Fees =
SUMX(
    VALUES(fact_order_lines[order_id]),
    CALCULATE(MAX(fact_order_lines[delivery_fee_pkr]))
)
```

`MAX` is safe here because the fee is identical on every line of the same order. Total revenue is food sales plus delivery fees: PKR 1,712,880. Orders is the distinct count of `order_id`: 1,800. Average order value is food sales divided by orders: PKR 884. With the fee included it is PKR 952. The report and dashboard use the food-only figure and say so.

### Delivery and rating definitions

Average delivery minutes is the mean over orders, not over lines: 32.6 minutes. The DAX measure averages one value per distinct order id, the same deduplication pattern as the fee. Slow Orders % is the share of orders over 45 minutes: 151 of 1,800, which is 8.4%. Average rating is the mean over rated orders only: 4.31 from 1,268 rated orders. The 532 unrated orders are excluded, never counted as zero.

### Item, category, and channel logic

Item sales is the sum of line totals per item. Item orders is the distinct order count per item, so an order with the same item on two lines still counts once for that item. The top 10 by sales:

| # | Item | Qty | Orders | Sales (PKR) |
|---|---|---|---|---|
| 1 | Chicken Karahi (half) | 230 | 169 | 195,500 |
| 2 | Chicken Biryani | 383 | 281 | 134,050 |
| 3 | Zinger Burger | 285 | 225 | 128,250 |
| 4 | Seekh Kabab (4 pc) | 239 | 182 | 114,720 |
| 5 | Chicken Tikka | 255 | 189 | 107,100 |
| 6 | Beef Burger | 199 | 155 | 103,480 |
| 7 | Malai Boti | 174 | 128 | 95,700 |
| 8 | Beef Biryani | 212 | 166 | 95,400 |
| 9 | Nihari | 140 | 109 | 91,000 |
| 10 | Chicken Shawarma | 249 | 184 | 74,700 |

The top 10 together bring in about 71.6% of food sales, which is why menu order matters more than menu length.

Category sales is the sum of line totals per category: BBQ & Grill PKR 389,280 (24.5%), Desi Curries PKR 350,620 (22.0%), Fast Food PKR 346,930 (21.8%), Biryani PKR 309,610 (19.5%), Beverages PKR 110,150 (6.9%), Desserts PKR 84,530 (5.3%). The Food Sales Share % measure divides a category's sales by sales across all items, so shares stay correct under slicers.

Monthly food sales: July PKR 505,470 from 567 orders, August PKR 569,970 from 651 orders, September PKR 515,680 from 582 orders. August is the best month of the quarter. The MoM Food Sales Growth % measure compares a month with the previous month using `PREVIOUSMONTH`. That measure needs `dim_date[date_id]` typed as a real Date in Power BI. The build guide warns about this: if the column stays text, that one measure errors while everything else works.

Channel counts are distinct orders per channel: App 1,041 (57.8%), Website 488, Phone 271. App food sales are PKR 910,340. Payment counts are COD 1,006 orders (55.9%), Card 529, Wallet 265.

### Peak-hour and area logic

Orders by hour counts distinct orders per `order_hour`. The lunch peak, hours 13 to 15, holds 550 orders, 30.6%. The dinner peak, hours 19 to 22, holds 595 orders, 33.1%. Together the two peaks are 63.6% of orders in 7 hours of the day. The single busiest hour is 15:00 with 196 orders. The report's staffing action comes straight from these counts.

Average delivery by area is the mean over orders in each area: Johar Town 39.3 minutes, Township 36.2, DHA 35.4, Model Town 31.2, Cantt 30.4, Gulberg 26.8. The gap between slowest and fastest is 12.5 minutes from the same kitchen, which is why the report calls it a rider-allocation problem, not a cooking problem.

### The remaining measures

Top Item Sales returns the sales of the single best-selling item in the current filter context, using `TOPN` over the item names. It answers "what is the top dish worth right now, under these slicers" without a visual sort.

### What I deliberately did not do

I did not add profit or margin analysis. The data has prices but no ingredient or rider costs, so a margin figure would be invented. "Karahi is the profit engine" in the findings means top seller by money, and the findings file ties it to the PKR figure. True margin belongs to a real order where the client shares cost data. I also did not add customer-level repeat analysis, because the sample carries no customer identity, by design.

## 8. Outputs

The project produces these outputs. All are in this repo except the local database, which is rebuilt by script.

**`outputs/best_sellers_report_SAMPLE.pdf`** — the deliverable. Two pages, A4, 54,720 bytes in the repo copy. It carries the SAMPLE warning, the headline, the top-10 table, the category table, the top-10 chart, the peak-hours and delivery read, the 5 actions, and the method note. I confirmed the page count from the file itself, and a clean rebuild reproduced the same size.

**`dashboard/previews/monthly-trend.png`** — monthly food sales bar chart, 1200 × 510 pixels. July, August, and September, with August the tallest bar.

**`dashboard/previews/sales-by-category.png`** — food sales by category, horizontal bars, 1200 × 510 pixels.

**`dashboard/previews/top-10-items.png`** — top 10 items by sales, horizontal bars, 1200 × 600 pixels. This is the chart embedded in the PDF.

**`dashboard/previews/orders-by-hour.png`** — orders by hour of day, 1200 × 510 pixels. The lunch and dinner peaks are visible at a glance.

**`data/processed/fact_order_lines.csv`, `dim_item.csv`, `dim_date.csv`** — the star schema as Power BI-ready CSVs: 3,296, 24, and 92 rows. These are the import files for the dashboard build.

**`dax/measures.dax`** — the 10 DAX measures, copy-paste ready, with the grain warning in comments.

**`dashboard/powerbi-build-guide.md`** — the 15-minute dashboard build: import, relationships, measures, visual layout, and the card values to verify.

**`outputs/insights.md`** — the 3 findings and 3 recommendations in plain English, with the numbers behind them.

**`data/raw/orders_SAMPLE.csv`** — the 3,296 SAMPLE order lines everything is built from. It is an input, but I list it here because it is also the proof trail: every number in the report and dashboard traces back to this file.

**`data/model.db`** — the SQLite star schema, built locally by `src/build_model.py`. It is gitignored and not in the repo. A fresh clone rebuilds it in step 3 of section 10, and the checks need it present.

There is no Excel output in this project. The dashboard and the PDF report are the deliverables.

## 9. Data-quality checks

`src/checks.py` holds 26 checks. I ran it on the sample and all 26 pass. The expected values were computed from the generated CSV, not typed from the report. If the data changes, the checks fail loudly instead of silently disagreeing with the PDF or the dashboard.

The checks fall into four groups.

**Shape and headline numbers from the CSV (8 checks):**

1. 1,800 orders.
2. 3,296 order lines.
3. 92 dates, 2026-07-01 to 2026-09-30.
4. 24 menu items, 6 categories.
5. Food sales PKR 1,591,120.
6. Delivery fees PKR 121,760, counted once per order.
7. Total revenue PKR 1,712,880.
8. Monthly food sales July 505,470 / August 569,970 / September 515,680.

**Rules the data must obey (5 checks):**

9. Every `line_total` equals quantity × unit price.
10. Delivery fee rule: PKR 0 exactly when the order's food is PKR 1,500 or more, else PKR 80.
11. Free-delivery orders are 278.
12. No nulls in key columns, and ratings are 1 to 5 or blank.
13. Delivery minutes are at least 18, the generator floor.

**Findings recomputed from the CSV (7 checks):**

14. Top seller is Chicken Karahi (half) at PKR 195,500.
15. Top category is BBQ & Grill at PKR 389,280.
16. Channels: App 1,041 / Website 488 / Phone 271.
17. Lunch 13–15 is 550 orders, dinner 19–22 is 595 orders.
18. Average delivery 32.6 minutes, 151 orders over 45 minutes.
19. Johar Town slowest at 39.3 minutes, Gulberg fastest at 26.8.
20. Average rating 4.31 from 1,268 rated orders.

**Model, output, and script honesty (6 checks):**

21. `fact_order_lines` has 3,296 rows in SQLite.
22. Fact total equals CSV food sales, PKR 1,591,120.
23. `dim_item` has 24 rows and `dim_date` has 92 rows.
24. No orphan fact rows against `dim_item`.
25. The best-sellers PDF exists and is over 20,000 bytes, so it is a real report and not an empty shell.
26. `src/build_report.py` hardcodes no sample names. The top sellers, slowest area, slowest category, and channels in the actions must reach the PDF through computed values, never through typed-in names.

Beyond the script, I verified a few things by hand for this document. The category sales sum back to total food sales. The top-10 table matches a fresh grouping of the CSV. The fee summed over lines, PKR 198,240, is 1.63 times the true fee total, which matches the build guide's warning. The PDF has 2 pages. I also rebuilt the whole project from a clean copy without the database — generate, build, check — and all 26 checks passed there too, with the raw CSV reproduced identically.

What the checks do not cover, I should state. They pin the SAMPLE's expected values. On a real client's export they will fail by design until the expected numbers are updated. The orphan check joins the fact table to `dim_item` only; it does not also join to `dim_date`, even though its name mentions both. The checks confirm the PDF exists and is non-trivial; they do not read its text. And they need `data/model.db` present, so on a fresh clone the model must be built before the checks run.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p10-food-delivery-sales-analysis` then `cd p10-food-delivery-sales-analysis`.
2. Install the pinned dependencies: `pip install -r requirements.txt` (pandas 2.1.4, matplotlib 3.8.4, reportlab 5.0.1).
3. Build the model: `python3 src/build_model.py`. Seed 10 regenerates the identical raw CSV, builds the local SQLite model at `data/model.db`, and rewrites the three processed CSVs. This step is required on a fresh clone, because the database is not committed and the checks read it.
4. Build the report and run the checks: `python3 src/build_report.py` then `python3 src/checks.py`. Expect "26 passed, 0 failed", and open `outputs/best_sellers_report_SAMPLE.pdf` for the headline: 1,800 orders, PKR 1,712,880 total revenue.
5. For the dashboard, open `dashboard/powerbi-build-guide.md` and follow it in Power BI Desktop: import the three processed CSVs, create the two relationships, paste the DAX measures, and confirm the cards read PKR 1,712,880 total revenue, PKR 1,591,120 food sales, 1,800 orders, and PKR 884 average order value.

For a real restaurant, the honest reuse path is this. The report script reads `data/raw/orders_SAMPLE.csv`, so a client export in the same 15 columns can take that file's place and the report rebuilds from it, names included. The model script is different: `src/build_model.py` generates the sample and overwrites the raw CSV, so it must not be run over a client's file. On a real order I adapt the loader half of that script to read the client's export instead of generating, update the menu and area lists, update the expected values in `src/checks.py`, and then rebuild. Until the checks' expected values are updated, they will fail on client data by design; that failure is the reminder to update them, not a sign the report is wrong.

## 11. Results

These results describe the SAMPLE data. They show what the analysis surfaces. They are not claims about any real restaurant, and the generator was shaped so these patterns could appear, as section 4 states openly.

**Karahi earns, Biryani reaches.** Chicken Karahi (half) is the top seller by money: PKR 195,500 from 169 orders and 230 units. Chicken Biryani leads on reach: 281 orders and 383 units, but PKR 134,050. One dish earns the menu's top slot, the other earns the "most ordered" badge. An owner ranking by orders alone would push the wrong dish first. That is action 1, and it is first for a reason.

**BBQ carries the menu.** BBQ & Grill is the top category at PKR 389,280, 24.5% of food sales, with three of the top 7 items. Desserts bring in only PKR 84,530, 5.3%, which is why the report bundles a PKR 150 dessert add-on into combos instead of discounting a main dish. The top 10 items together are about 71.6% of food sales. Menu order is worth more than menu length.

**Two peaks carry two-thirds of the business.** Lunch 13:00–15:00 is 550 orders, 30.6%. Dinner 19:00–22:00 is 595 orders, 33.1%. Together they are 63.6% of orders in 7 hours. August is the best month at PKR 569,970 food sales and 651 orders, against July's PKR 505,470 and 567 orders. Rider and kitchen staffing is a peak-hours problem, not an all-day problem. A shortfall at the peak costs far more than a shortfall mid-morning.

**Delivery is the weak link, and it is geographic.** Average delivery is 32.6 minutes, but 151 orders, 8.4%, took over 45 minutes. Johar Town averages 39.3 minutes against Gulberg's 26.8, a 12.5-minute gap from the same kitchen. The average rating of 4.31 from 1,268 rated orders says the food itself is not the problem. Fix rider allocation in Johar Town before spending on ads there. A slow delivery in the area being promoted is the fastest way to lose a repeat order.

**The App is already the business.** App orders are 1,041 of 1,800, 57.8%, with PKR 910,340 of food sales. Phone is the smallest channel at 271 orders. Moving phone orders onto the App cuts manual order-taking and puts the full menu in front of the customer. COD is still the majority payment at 1,006 orders, 55.9%, so cash handling stays a daily operational fact.

**The analysis held up.** All 26 checks pass. A clean rebuild reproduces the CSV, the model, the renders, and the 2-page PDF. Every figure traces to the CSV, and the order-level totals are proven once-per-order, not summed over lines.

If this were a real client's analysis, my reading would be: menu order follows sales order, staff the two peaks, fix the slowest area's riders before marketing there, and push the App. The next question would be true margin per dish, which needs cost data this export does not carry. I would not pretend sales alone answer it.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** Lahore Food Co is fictional. The 1,800 orders are generated, seed 10, with popularity weights, peak hours, area delivery bases, and weekend uplift built into the generator. The findings show the method working. They are not evidence about any real restaurant or about food delivery in general.
- **No `.pbix` in the repo.** Power BI Desktop on Windows is required to author the finished dashboard. The repo ships the model, the DAX, the build guide, and labelled matplotlib renders instead. A buyer on a real order gets the `.pbix` built from this exact model.
- **The database is not committed.** `data/model.db` is gitignored and rebuilt by `src/build_model.py`. On a fresh clone, the checks fail until the model is built, because they read the SQLite tables. The processed CSVs are committed, so the dashboard path works without the database.
- **The generator overwrites the raw CSV.** `src/build_model.py` writes the sample; it does not read a client export. Running it over a client's file would replace their data with the sample. Real reuse adapts the loader half of the script, as section 10 states. The report script is the safe half: it only reads the CSV.
- **The delivery-fee rule is the sample's rule.** PKR 80 per order, free at PKR 1,500 of food. A real restaurant's fee rule will differ, and the checks pin this rule. It must be updated with the client's rule before the checks mean anything on their data.
- **Ratings are partial.** Only 1,268 of 1,800 orders, about 70%, carry a rating. The 4.31 average is over rated orders only. Unrated orders may not be a random sample of all orders, so the rating is a guide, not a verdict.
- **Three months, no seasonality claim.** August is the best month of this quarter. Nothing here proves a yearly pattern, and the MoM measure needs `dim_date[date_id]` typed as Date in Power BI or it errors.
- **The date dimension only holds order dates.** `dim_date` is built from dates present in the orders. In this sample that is all 92 days with no gaps. On real data with a closed day, the dimension would skip that date, and time-intelligence measures would need a full calendar table instead.
- **No costs, no customers.** There is no ingredient cost, rider cost, or customer identity in the data. Margin per dish and repeat-customer analysis are not claimed. "Profit engine" in the findings means top seller by money, tied to its PKR figure.
- **Checks pin the sample.** The expected values in `src/checks.py` are the sample's numbers. They must be updated before the checks mean anything on client data. The orphan check covers `dim_item` only, not `dim_date`.
- **Duplicate item lines can occur.** The generator picks an order's items with replacement, so the same item can appear on two lines of one order. That happens on 114 lines in the sample. Item order counts use distinct orders, so the counts stay correct, but a real POS export would usually merge those lines.

None of these limits break the core promise. The owner gets a dashboard design and a short report that answer which dishes earn, when to staff, and where delivery fails, in numbers, with the actions in order. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below is in this repo on GitHub, apart from `data/model.db`, which is a local build artefact and is marked as such. I checked the repo contents directly before writing this list.

```text
p10-food-delivery-sales-analysis/
├── README.md                    Project summary, findings,
│                                and verified KPIs
├── DOCUMENTATION.md             This document
├── PACKAGE-NOTE.md              Service tiers and what is not included
├── LICENSE                      Licence file
├── requirements.txt             pandas, matplotlib, reportlab, pinned
├── .gitignore                   Python rules; local databases excluded
├── dashboard/
│   ├── powerbi-build-guide.md   Import, relationships, measures,
│   │                            visuals, card checks (~15 min)
│   └── previews/
│       ├── monthly-trend.png    Monthly food sales render
│       ├── sales-by-category.png  Category sales render
│       ├── top-10-items.png     Top 10 items render (in the PDF)
│       └── orders-by-hour.png   Orders by hour render
├── data/
│   ├── README.md                Data dictionary and rules
│   ├── model.db                 SQLite star schema (local only,
│   │                            rebuilt by script, not in repo)
│   ├── raw/
│   │   └── orders_SAMPLE.csv    3,296 SAMPLE order lines,
│   │                            1 Jul–30 Sep 2026
│   └── processed/
│       ├── fact_order_lines.csv 3,296 fact rows, Power BI-ready
│       ├── dim_item.csv         24 menu items
│       └── dim_date.csv         92 dates
├── dax/
│   └── measures.dax             10 DAX measures, copy-paste ready
├── outputs/
│   ├── best_sellers_report_SAMPLE.pdf
│   │                            The deliverable: 2-page report
│   └── insights.md              3 findings, 3 recommendations
└── src/
    ├── build_model.py           Seeded generator + star-schema
    │                            loader (seed 10)
    ├── build_report.py          Recomputes every figure, builds
    │                            the renders and the PDF
    └── checks.py                26 checks over data, model,
                                 PDF, and report script
```

How the files connect, in one line each:

- `build_model.py` writes the raw CSV, the local database, and the processed CSVs. Nothing else writes data.
- `build_report.py` reads the raw CSV and writes the 4 renders and the PDF. It is the only file that creates the deliverable.
- `checks.py` reads the CSV, the database, the PDF, and the report script. It writes nothing.
- The build guide plus `measures.dax` plus the processed CSVs produce the Power BI dashboard in Power BI Desktop.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One order history in, a dashboard design and a short report out, order-level facts counted once throughout, and a checks script keeping every number honest.
