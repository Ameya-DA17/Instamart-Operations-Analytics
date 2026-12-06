# Report pages — visual inventory

Generated from the final report file. Every page shares the same left filter panel (Month, City, Dark store, Category, Platform — synced across pages), a page navigator, a "Data up to" card and a Reset-filters button.

## Home
Landing page with navigation tiles to all 8 analysis pages.

## Executive Overview

**KPIs:** Total Revenue · Delivered Orders · AOV · Active Customers · Gross Margin % · On-Time Delivery %

| Visual | Type | Fields |
|---|---|---|
| Revenue vs last year by month | Column + line combo | MonthStart, Total Revenue, Revenue PY |
| Net sales vs target by city | Clustered bar | City, Net Sales, Revenue Target |
| Revenue by time of day | Clustered column | Daypart, Total Revenue |
| Sales mix by category | Donut | Category, Item Net Sales |
| Dark store scorecard | Table | Store, Revenue, YoY %, On-Time %, Rating |

## Sales & Growth

**KPIs:** Revenue YTD · Revenue PY YTD · YTD Growth % · Revenue MTD · Orders YoY % · Revenue per Day

| Visual | Type | Fields |
|---|---|---|
| Monthly revenue: 2025 vs 2024 | Line | MonthShort, Total Revenue, Revenue PY |
| Which cities drove growth (revenue change vs 2024) | Waterfall | City, Revenue YoY |
| Order heatmap: day of week x hour | Matrix | OrderHour, DayShort, Orders |
| Time intelligence (calculation group) | Matrix | Period, Quarter, MonthName, Total Revenue |

## Customer Analytics

**KPIs:** Active Customers · Revenue per Customer · Repeat Rate · Orders per Customer · Avg Lifetime Value · Top 20% Rev Share

| Visual | Type | Fields |
|---|---|---|
| Cohort retention: % of customers ordering again, by months since first order | Matrix | Months Since First Order, CohortMonth, Cohort Retention % |
| RFM customer segments | Treemap | RFM Segment, Active Customers |
| New vs returning customers | Stacked column | MonthStart, New Customers, Returning Customers |
| New customers by acquisition channel | Clustered bar | AcquisitionChannel, New Customers |
| Segment value: frequency vs spend | Scatter / bubble | RFM Segment, Active Customers, Orders per Customer, Revenue per Customer |

## Product & Category

**KPIs:** Item Net Sales · Units Sold · Margin (pre-coupon) · Fill Rate % · Private Label Share % · Items per Order

| Visual | Type | Fields |
|---|---|---|
| Pareto: sub-categories by sales with cumulative % | Column + line combo | SubCategory, Item Net Sales, Pareto Cumulative % |
| Sales decomposition tree | Decomposition tree (AI) | Item Net Sales, Category, SubCategory, Brand, City, StoreFormat |
| Basket affinity: % of orders with row category that also contain column category | Matrix | Category B, Category, Basket Affinity % |
| Share vs margin by category | Scatter / bubble | Category, Units Sold, Category Share %, Item Gross Margin % |
| Top products | Table | Product, Net Sales |

## Dark Store Operations

**KPIs:** Avg Delivery (min) · Median Delivery (min) · P90 Delivery (min) · On-Time Delivery % · Within 10 Min % · Cancellation Rate %

| Visual | Type | Fields |
|---|---|---|
| Where the minutes go (by store format) | Stacked bar | StoreFormat, Avg Picking Time, Avg Packing Time, Avg Rider Wait Time, Avg Travel Time |
| Weather impact on SLA | Column + line combo | Weather, On-Time Delivery %, Avg Delivery Time (min) |
| Delivery time distribution | Clustered column | Delivery Time Band, Orders |
| On-time % heatmap: day x hour | Matrix | OrderHour, DayShort, On-Time Delivery % |
| On-time trend (monsoon dips) | Line | MonthStart, On-Time Delivery % |
| Store SLA leaderboard | Table | StoreName, On-Time Delivery %, Avg Delivery Time (min), Fill Rate % |

## Delivery Partners

**KPIs:** Active Riders · Orders per Rider · On-Time Delivery % · Avg Travel Time · Avg Distance (km) · Avg Rating

| Visual | Type | Fields |
|---|---|---|
| Rider productivity vs punctuality | Scatter / bubble | RiderID, VehicleType, Delivered Orders, On-Time Delivery % |
| On-time % by vehicle | Clustered bar | VehicleType, On-Time Delivery % |
| On-time % by rider tenure | Clustered column | Tenure Band, On-Time Delivery % |
| Rider leaderboard | Table | RiderID, StoreName, VehicleType, EmploymentType, Delivered Orders, On-Time Delivery %, Avg Rating, Rider Rank (On-Time) |
| Orders by employment type | Donut | EmploymentType, Delivered Orders |

## Promotions & Pricing

**KPIs:** Coupon Usage % · Coupon Discount · Discount % of GMV · AOV Uplift % · Coupon ROI · CAC (Coupon)

| Visual | Type | Fields |
|---|---|---|
| Coupon performance | Matrix | CampaignType, CouponCode, Coupon Orders, Coupon Discount, AOV, Gross Profit, Coupon ROI |
| — | Slicer | What-if: cut product discounts by (%) |
| — | KPI card | Gross Profit |
| — | KPI card | Simulated Gross Profit |
| Gross profit impact by city | Clustered column | City, Gross Profit, Simulated Gross Profit |
| AOV with vs without coupon | Clustered column | City, AOV with Coupon, AOV without Coupon |
| Discount spend by campaign | Donut | CampaignType, Coupon Discount |
| Orders by basket size | Clustered column | Basket Size Band, Orders |

## Customer Experience

**KPIs:** Avg Rating · CSAT % (4-5 star) · NPS-style Score · Rating Response % · Cancellation Rate % · Return Rate %

| Visual | Type | Fields |
|---|---|---|
| Rating distribution | Clustered bar | Rating Label, Orders |
| Ratings fall as delivery slows | Column + line combo | Delivery Time Band, Orders, Avg Rating |
| Cancellation & return reasons | Stacked bar | CancelReturnReason, OrderStatus, Orders |
| Avg rating: on-time vs late orders | Line | MonthStart, Rating On-Time, Rating Late |
| Avg rating vs 4.3 target | Gauge | Rating Target, Avg Rating |
