# Skincare-D2C-Sales-Dashboard-
This project analyzes customer acquisition, sales performance, order fulfillment, and product demand for a skincare D2C brand. The dashboard enables business stakeholders to monitor revenue trends, understand customer concerns, evaluate channel efficiency, and track order lifecycle — all filtered by year and acquisition channel.

Year in focus: 2025


📌 Key Metrics (2025)

MetricValue💰 Revenue$947.10K🛒 Average Order Value (AOV)$1.20K📦 Items Sold996📉 YoY Growth-11.29%


Note: A -11.29% YoY decline in 2025 signals a need to investigate demand drivers, channel performance, and potential cancellation/return issues.




🗃️ Database Schema

Four relational tables were used:

customers       → customer_id, customer_name, city, state, gender, age_group,
                  acquisition_channel, signup_date

orders          → order_id, customer_id, order_date, order_status, payment_method,
                  sales_channel, gross_amount, discount_amount, shipping_fee,
                  final_amount, delivered_date

order_items     → order_id, product_id, quantity, unit_price

products        → product_id, category, concern, skin_type, key_ingredient, mrp, cost_price


🛢️ SQL Query

A two-CTE query joins all four tables to build a flat, analytics-ready dataset:

sqlWITH cte1 AS (
    SELECT
        oi.order_id,
        p.category,
        p.concern,
        p.skin_type,
        p.key_ingredient,
        oi.quantity,
        oi.unit_price,
        p.mrp,
        p.cost_price
    FROM order_items oi
    JOIN products p USING(product_id)
),
cte2 AS (
    SELECT
        o.order_id,
        c.customer_name,
        c.city,
        c.state,
        CONCAT(c.gender, ' ', c.age_group) AS gender_age,
        o.order_date,
        o.order_status,
        o.payment_method,
        o.sales_channel,
        c.acquisition_channel,
        o.gross_amount,
        o.discount_amount,
        o.shipping_fee,
        o.final_amount,
        o.delivered_date,
        c.signup_date
    FROM orders o
    JOIN customers c USING(customer_id)
)
SELECT
    cte2.*,
    cte1.category,
    cte1.concern,
    cte1.key_ingredient,
    cte1.skin_type,
    cte1.quantity,
    cte1.mrp
FROM cte2
JOIN cte1 USING(order_id);


📐 DAX Measures

dax-- Total Sales (all statuses)
Total Sales = SUM(Clean_Result[final_amount])

-- Revenue (Delivered orders only)
Revenue = CALCULATE([Total Sales], Clean_Result[order_status] = "Delivered")

-- Previous Year Revenue
Prev Year Sales = CALCULATE([Revenue], SAMEPERIODLASTYEAR(Dates[Date]))

-- Year-over-Year Growth
YoY Growth = DIVIDE([Revenue] - [Prev Year Sales], [Prev Year Sales])

-- Items Sold (Delivered orders only)
Items Sold = CALCULATE(SUM(Clean_Result[quantity]), Clean_Result[order_status] = "Delivered")


📈 Dashboard Visuals

1. KPI Cards

Four headline KPI cards display Revenue, AOV, Items Sold, and YoY Growth — filtered dynamically by year and acquisition channel slicers.


2. Most Popular Customer Concerns (Bar Chart)

ConcernCount☀️ Sun Protection130💧 Hydration121🧖 Exfoliation89🕰️ Anti-Ageing81🫧 Acne Control77


Insight: Sun Protection and Hydration dominate customer demand in 2025, together accounting for ~50% of all concern-driven purchases. This should guide product development and marketing messaging.




3. Total Sales by Category (Column Chart)

CategoryRevenueSerum$442.87KMoisturizer$156.9KSunscreen$142.68KCleanser$95.2KHair Care$83.91KBody Care$51.32KEye Care$48.16KToner$35.69KLip Care$29.08K


Insight: Serums alone contribute ~47% of total revenue, making it the flagship category. Sunscreen's strong performance aligns with the top customer concern of Sun Protection. Lip Care and Toner are underperforming categories worth revisiting.




4. Funnel by Channel (Acquisition → Sales Channel)

Slicer filters: Google Search | Instagram | Referral | Website Direct | YouTube

Channel-wise Breakdown (2025)

Acquisition ChannelWebsiteMobile AppMarketplaceTotalGoogle Search16810025293Instagram15012031301Referral683710115Website Direct655015130YouTube724416132Total52335197971

Sales Channel Share (Across All Acquisition Sources)

Sales ChannelOrdersShareWebsite52353.86%Mobile App35136.15%Marketplace979.99%

Acquisition Channel Insights


Instagram is the highest-volume acquisition channel (301 orders), marginally ahead of Google Search (293), but Instagram shows a notably higher Mobile App conversion (120 vs 100) — suggesting a younger, mobile-first audience
Google Search leads in Website orders (168), indicating intent-driven users who prefer the full web experience
Referral has the lowest volume (115) but a healthy Website-to-App ratio, suggesting referred users are high-intent
Website Direct & YouTube perform similarly in total volume (~130 each), with YouTube showing relatively strong Marketplace usage proportionally
Marketplace is consistently the weakest channel across all acquisition sources, never exceeding 31 orders from any single source



Insight: Instagram + Google Search together drive 61% of all orders. Mobile App is strongest from Instagram (39.9% of Instagram orders), which should inform where to invest in app-specific promotions and UI/UX improvements. Marketplace underperformance is consistent across all acquisition channels — suggesting a platform strategy problem rather than a traffic problem.




5. Funnel by Order Status

StatusOrdersRateDelivered786100% (base)Cancelled698.78%Returned6594.2%*In Transit5178.46%


*Returned % is relative to Cancelled count in the funnel step.




Insight: The cancellation rate of ~8.78% and return rate of ~65 orders are areas of concern. Together, undelivered or reversed orders represent a meaningful revenue leakage. Investigating return reasons (product quality, wrong item, delivery issues) could directly improve the YoY growth metric.




🔍 Key Business Insights (2025)


Revenue declining: -11.29% YoY growth is a red flag requiring immediate attention — likely driven by increased cancellations and returns eating into delivered revenue.
Serums are the growth engine: Nearly half of all revenue flows from Serums, aligning with the Hydration and Anti-Ageing concern trends.
Sun Protection is the #1 concern yet Sunscreen is #3 in sales: This gap between demand signal and actual sales may indicate stock availability, pricing, or discoverability issues.
Website dominates acquisition: Customers prefer the website over the mobile app and marketplace, suggesting the web experience is the primary conversion driver.
Marketplace underperforms: Only 27.64% of website order volume comes through marketplaces — an opportunity to expand reach or revisit marketplace strategy.
Returns and cancellations need investigation: 134 orders (cancelled + returned) out of 971 total is a ~13.8% reversal rate, directly impacting revenue and AOV.



🛠️ Tools Used

ToolPurposeMySQLData extraction and transformation via CTEsPower BIDashboard design, DAX measures, slicers, and funnel chartsPower QueryData cleaning and column formatting


📁 Repository Structure

skincare-d2c-dashboard/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   └── products.csv
│
├── sql/
│   └── extract_query.sql       # CTE-based extraction query
│
├── powerbi/
│   └── skincare_dashboard.pbix # Power BI project file
│
├── dashboard_preview.png       # Dashboard screenshot
└── README.md


🚀 How to Reproduce


Set up the database:

Import the four CSV files into MySQL as separate tables
Run sql/extract_query.sql to generate the flat Clean_Result dataset



Load into Power BI:

Connect Power BI to MySQL or import the query output as CSV
Apply Power Query transformations for date formatting



Add DAX Measures:

Create a Dates table using CALENDARAUTO() for time intelligence
Add all DAX measures listed above



Configure Slicers:

Year slicer: 2023, 2024, 2025, 2026
Channel slicer: Google Search, Instagram, Referral, Website Direct, YouTube
