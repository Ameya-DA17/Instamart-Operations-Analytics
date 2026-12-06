# 🛒 Instamart Operations & Growth Analytics — Power BI

An end-to-end **quick-commerce analytics** dashboard in Power BI, covering **30K orders, 33 dark stores and 8 cities (Jan 2024 – Dec 2025)**: sales growth, customer retention, product mix, 10-minute delivery SLA, rider performance, coupon ROI and customer experience. It has **9 interactive pages**, a 10-table star schema and 100+ DAX measures.

> **Data note:** the dataset is **simulated**. It was created to mirror how a 10-minute grocery delivery business works: dark stores, peak hours, festivals, monsoon delays, coupons and repeat customers. **It contains no real Swiggy / Instamart data.**

![Dashboard demo](assets/Instamart_Dashboard_Demo.gif)

▶️ [Full walkthrough video](assets/Instamart_Dashboard_Walkthrough.mp4) · 📥 [Download the .pbix](Instamart_Analytics.pbix)

**Tools & techniques:** Power BI Desktop · Power Query (parameterised folder path) · star-schema modelling · DAX (time intelligence, cohorts, RFM, Pareto, market-basket affinity, percentiles) · calculation group · what-if parameter · decomposition tree · synced slicers · page navigation · custom theme and page backgrounds

---

## 📊 Report pages

| Page | Business question | Highlights |
|---|---|---|
| Home | — | Landing page with navigation tiles |
| Executive Overview | How is the business doing vs last year and vs target? | 6 KPIs, revenue vs PY, net sales vs target by city, store scorecard |
| Sales & Growth | Where and when is growth coming from? | YTD / MTD / YoY, city growth waterfall, day × hour order heatmap, calculation-group matrix |
| Customer Analytics | Are customers coming back? | Cohort retention matrix, RFM segments, acquisition channels |
| Product & Category | Which products drive revenue and margin? | Pareto (80/20), decomposition tree, basket affinity matrix |
| Dark Store Operations | Are we delivering in 10 minutes? | P90 / median delivery time, time breakdown by step, weather impact, SLA heatmap |
| Delivery Partners | Which riders and vehicle types perform best? | Productivity vs punctuality scatter, tenure analysis, rider leaderboard |
| Promotions & Pricing | Do coupons pay off? | Coupon ROI, AOV uplift, **what-if discount simulator** |
| Customer Experience | What drives low ratings, cancellations and returns? | Rating vs delivery speed, on-time vs late ratings, rating vs target gauge |

Full visual-by-visual inventory: [`docs/Report_Pages.md`](docs/Report_Pages.md)

---

## 🗂️ Data model (star schema)

| Table | Rows | Grain |
|---|---|---|
| `fact_orders` | 30,120 | One row per order (status, payment, coupon, fees, delivery-time components, rating) |
| `fact_order_items` | 118,058 | One row per product line in an order |
| `fact_targets` | 179 | Monthly revenue & order targets per city |
| `dim_customer` | 6,004 | Customer profile, first-order cohort, acquisition channel, membership |
| `dim_product` | 191 | Product, brand, category, MRP, cost, private label |
| `dim_store` | 33 | Dark store, city, format, size, coordinates, launch date |
| `dim_rider` | 351 | Delivery partner, vehicle, employment type, join date |
| `dim_coupon` | 11 | Coupon code, campaign type, discount rule |
| `dim_city` | 8 | City, state, region, tier |
| `dim_date` | 731 | Calendar Jan 2024 – Dec 2025 with fiscal year, season, festivals, IPL season |

**Blank values are intentional:** delivery times are blank for cancelled orders (never delivered), and `CustomerRating` is blank when a customer didn't rate (~33% of orders).

**Key definitions**
- *Net Sales* = item value after product and coupon discounts (delivered orders) · *Total Revenue* = Net Sales + delivery, handling, small-cart and rain fees
- *Gross Margin* = (Net Sales − COGS) ÷ Net Sales · *On-time* = actual delivery minutes ≤ promised ETA
- *Fill rate* = share of ordered lines not refunded as out of stock

---

## 💡 Key insights

**Growth**
- **Revenue grew 40% year on year** — ₹71.5 L (2024) → ₹1.00 Cr (2025) — driven by order volume; AOV stayed flat at ~₹596.
- **Pune (+70%) and Kolkata (+68%) grew fastest**; Bengaluru remains the largest city (26% of revenue).
- **Festival days bring 1.7× normal orders** — Diwali 2025 was the busiest day of the two years (133 orders vs a 40/day average).
- **37% of orders come between 5 and 10 pm**, with a second morning peak at 7–10 am (24%).

**Customers**
- **67% of customers ordered more than once**, and the **top 20% of customers generate 64% of revenue**.
- **Cohort retention:** 38% of customers order again in their second month, 29% by month 3 and 21% by month 6.

**Operations**
- **Average delivery 12.3 min (P90: 17.7 min); 78% on time** against the promised ETA.
- **Rain is the biggest SLA risk:** on-time falls from 83% in clear weather to 60% in rain and **29% in heavy rain**; peak hours drop it from 88% to 66%.
- **Travel takes 6.6 of the 12.3 minutes**; picking (3.5 min) is the largest in-store step.
- **Late orders are rated 3.9★ vs 4.4★ for on-time orders** — delivery speed is the main driver of satisfaction.
- **Mini stores run out of stock most often** (4.3% of lines vs 2.7% at standard stores).

**Products & promotions**
- **94 of 191 products (49%) make up 80% of revenue** — a long tail worth reviewing.
- **Staples and dairy are high-volume but low-margin (~10%)**; fruits & vegetables (31%) and festive items (30%) carry the best margins.
- **Milk + vegetables** is the most common basket pair — the obvious combo/bundle opportunity.
- **30% of orders use a coupon**; coupon orders have a 7% higher AOV, and new-user coupons cost about **₹87 per acquired customer**.

## ✅ Recommendations
1. **Monsoon playbook:** add rain buffers to promised ETAs and pre-position riders in Mumbai (56% of its monsoon orders placed in rain) and Hyderabad (lowest monsoon on-time rate, 65%) from June to September.
2. **Peak-hour staffing:** extra pickers 6–9 pm, where on-time drops to 66%.
3. **Mini-store assortment:** use the fill-rate and Pareto pages to stock the top "A-class" items deeper.
4. **Win-back flows** for the "At Risk" RFM segment before month 3, when retention falls fastest.
5. **Bundle milk + vegetables + bread** to lift items per order in the morning.

---

## ▶️ How to open it

1. Download `Instamart_Analytics.pbix` and the `data/` folder.
2. Copy the CSVs to a folder, e.g. `C:\data\`.
3. Open the .pbix in Power BI Desktop ▸ **Transform data ▸ Edit parameters** ▸ set **DataFolder** to your folder path (ending with `\`) ▸ **Refresh**.

---

## 📁 Project structure

```
├── Instamart_Analytics.pbix      # final Power BI report
├── data/                         # 10 clean CSV tables (star schema)
├── dax/DAX_Measures.md           # relationships, calculated columns, 100+ measures, calculation group
├── docs/Report_Pages.md          # page-by-page visual inventory
├── theme/                        # Power BI theme (orange & dark palette)
├── assets/                       # demo GIF and walkthrough video
└── README.md
```

---

👤 **Ameya Vaidya** — Data Analyst · [LinkedIn](https://www.linkedin.com/in/vaidya-ameya) · [GitHub](https://github.com/Ameya-DA17)
