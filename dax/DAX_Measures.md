# DAX — Model, Calculated Columns & Measures

Create a blank table called **`_Measures`** (Enter Data → one empty column → delete column after adding a measure) and put every measure there, using the **display folders** shown in each heading.

---

## 1. Data model (relationships)

| From (many) | To (one) | Notes |
|---|---|---|
| `fact_orders[OrderDate]` | `dim_date[Date]` | Mark `dim_date` as date table on `Date` |
| `fact_orders[CustomerID]` | `dim_customer[CustomerID]` | |
| `fact_orders[StoreID]` | `dim_store[StoreID]` | |
| `fact_orders[RiderID]` | `dim_rider[RiderID]` | |
| `fact_orders[CouponCode]` | `dim_coupon[CouponCode]` | |
| `fact_order_items[OrderID]` | `fact_orders[OrderID]` | Single direction (orders → items) |
| `fact_order_items[ProductID]` | `dim_product[ProductID]` | |
| `dim_store[City]` | `dim_city[City]` | |
| `fact_targets[City]` | `dim_city[City]` | |
| `fact_targets[MonthStart]` | `dim_date[Date]` | Targets are monthly |

`dim_rider[StoreID]` stays **unrelated** (stores are reached through `fact_orders`, which avoids an ambiguous path).
Hide all key columns and raw numeric columns in Report view; expose measures only.

**Sort-by-column:** `MonthName` → `MonthNo`, `YearMonth` → `YearMonthSort`, `DayName` → `DayOfWeekNo`, `PriceBand` → see calculated column below.

---

## 2. Calculated columns

```dax
// ---------- fact_orders ----------
Daypart =
VAR h = fact_orders[OrderHour]
RETURN SWITCH ( TRUE (),
    h >= 6 && h < 11, "Morning (6-11)",
    h >= 11 && h < 17, "Afternoon (11-17)",
    h >= 17 && h < 22, "Evening (17-22)",
    "Late Night (22-6)" )

Delivery Time Band =
VAR t = fact_orders[ActualDeliveryMin]
RETURN SWITCH ( TRUE (),
    ISBLANK ( t ), "Not delivered",
    t <= 10, "≤ 10 min",
    t <= 15, "10–15 min",
    t <= 20, "15–20 min",
    "> 20 min" )

Delay Min =
IF ( NOT ISBLANK ( fact_orders[ActualDeliveryMin] ),
     MAX ( fact_orders[ActualDeliveryMin] - fact_orders[PromisedETAMin], 0 ) )

Basket Size Band =
SWITCH ( TRUE (),
    fact_orders[TotalPayable] < 199, "Under ₹199",
    fact_orders[TotalPayable] < 499, "₹199–499",
    fact_orders[TotalPayable] < 999, "₹500–999",
    "₹1,000+" )

Months Since First Order =
VAR firstMonth = RELATED ( dim_customer[CohortMonth] )      // physical column in the CSV
VAR orderMonth = DATE ( YEAR ( fact_orders[OrderDate] ), MONTH ( fact_orders[OrderDate] ), 1 )
RETURN DATEDIFF ( firstMonth, orderMonth, MONTH )

// ---------- dim_customer ----------
// FirstOrderDate and CohortMonth already exist in dim_customer.csv — computing them here would create a
// circular dependency with fact_orders[Months Since First Order].
Last Order Date  = CALCULATE ( MAX ( fact_orders[OrderDate] ) )
Lifetime Orders  = CALCULATE ( COUNTROWS ( fact_orders ), fact_orders[OrderStatus] = "Delivered" )
Lifetime Value   = CALCULATE ( SUM ( fact_orders[NetItemValue] ), fact_orders[OrderStatus] = "Delivered" )
Recency Days     = DATEDIFF ( dim_customer[Last Order Date], MAX ( dim_date[Date] ), DAY )

```

**RFM scores** (1–5, quintiles; recency is reversed so recent customers score 5):

```dax
R Score =
VAR cur = dim_customer[Recency Days]
VAR n   = COUNTROWS ( dim_customer )
VAR pos = COUNTROWS ( FILTER ( dim_customer, dim_customer[Recency Days] <= cur ) )
RETURN 6 - MAX ( 1, ROUNDUP ( 5 * pos / n, 0 ) )        // recent = 5

F Score =
VAR cur = dim_customer[Lifetime Orders]
VAR n   = COUNTROWS ( dim_customer )
VAR pos = COUNTROWS ( FILTER ( dim_customer, dim_customer[Lifetime Orders] <= cur ) )
RETURN MAX ( 1, ROUNDUP ( 5 * pos / n, 0 ) )

M Score =
VAR cur = dim_customer[Lifetime Value]
VAR n   = COUNTROWS ( dim_customer )
VAR pos = COUNTROWS ( FILTER ( dim_customer, dim_customer[Lifetime Value] <= cur ) )
RETURN MAX ( 1, ROUNDUP ( 5 * pos / n, 0 ) )

RFM Segment =
VAR r = dim_customer[R Score]
VAR fm = ( dim_customer[F Score] + dim_customer[M Score] ) / 2
RETURN SWITCH ( TRUE (),
    r >= 4 && fm >= 4, "Champions",
    r >= 3 && fm >= 3, "Loyal Customers",
    r >= 4 && fm < 2,  "New Customers",
    r >= 3 && fm < 3,  "Potential Loyalists",
    r = 2 && fm >= 3,  "At Risk",
    r <= 2 && fm >= 4, "Can't Lose Them",
    r <= 2 && fm < 3,  "Hibernating",
    "Need Attention" )

Customer Type = IF ( dim_customer[Lifetime Orders] <= 1, "One-time", "Repeat" )

// ---------- dim_product ----------
Price Band Sort = SWITCH ( dim_product[PriceBand], "Under ₹50", 1, "₹50-149", 2, "₹150-299", 3, 4 )
Margin % (List) = DIVIDE ( dim_product[MRP] - dim_product[CostPrice], dim_product[MRP] )

// ---------- dim_rider ----------
Tenure Months = DATEDIFF ( dim_rider[JoinDate], DATE ( 2025, 12, 31 ), MONTH )
```

---

## 3. Measures

### 📁 01 Core Sales

```dax
Orders = COUNTROWS ( fact_orders )

Delivered Orders = CALCULATE ( [Orders], fact_orders[OrderStatus] = "Delivered" )
Cancelled Orders = CALCULATE ( [Orders], fact_orders[OrderStatus] = "Cancelled" )
Returned Orders  = CALCULATE ( [Orders], fact_orders[OrderStatus] = "Returned" )

GMV (MRP) = CALCULATE ( SUM ( fact_orders[GrossMRPValue] ), fact_orders[OrderStatus] = "Delivered" )

Net Sales = CALCULATE ( SUM ( fact_orders[NetItemValue] ), fact_orders[OrderStatus] = "Delivered" )

Fee Revenue =
CALCULATE (
    SUM ( fact_orders[DeliveryFee] ) + SUM ( fact_orders[HandlingFee] )
        + SUM ( fact_orders[SmallCartFee] ) + SUM ( fact_orders[RainSurgeFee] ),
    fact_orders[OrderStatus] = "Delivered" )

Total Revenue = [Net Sales] + [Fee Revenue]

COGS = CALCULATE ( SUM ( fact_orders[COGS] ), fact_orders[OrderStatus] = "Delivered" )

Gross Profit = [Net Sales] - [COGS]
Gross Margin % = DIVIDE ( [Gross Profit], [Net Sales] )
Contribution per Order = DIVIDE ( [Gross Profit] + [Fee Revenue], [Delivered Orders] )

AOV = DIVIDE ( [Total Revenue], [Delivered Orders] )
Items per Order = DIVIDE ( CALCULATE ( SUM ( fact_orders[ItemCount] ), fact_orders[OrderStatus] = "Delivered" ), [Delivered Orders] )
Units Sold = CALCULATE ( SUM ( fact_order_items[Quantity] ), fact_order_items[ItemStatus] = "Delivered" )

Product Discount = CALCULATE ( SUM ( fact_orders[ProductDiscount] ), fact_orders[OrderStatus] = "Delivered" )
Coupon Discount  = CALCULATE ( SUM ( fact_orders[CouponDiscount] ), fact_orders[OrderStatus] = "Delivered" )
Total Discount   = [Product Discount] + [Coupon Discount]
Discount % of GMV = DIVIDE ( [Total Discount], [GMV (MRP)] )

Revenue per Day = DIVIDE ( [Total Revenue], DISTINCTCOUNT ( fact_orders[OrderDate] ) )
Orders per Store per Day =
DIVIDE ( [Delivered Orders], DISTINCTCOUNT ( fact_orders[OrderDate] ) * DISTINCTCOUNT ( fact_orders[StoreID] ) )
```

### 📁 02 Time Intelligence

```dax
Revenue PY = CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( dim_date[Date] ) )
Revenue YoY = [Total Revenue] - [Revenue PY]
Revenue YoY % = DIVIDE ( [Revenue YoY], [Revenue PY] )

Revenue MTD = TOTALMTD ( [Total Revenue], dim_date[Date] )
Revenue QTD = TOTALQTD ( [Total Revenue], dim_date[Date] )
Revenue YTD = TOTALYTD ( [Total Revenue], dim_date[Date] )
Revenue PY YTD = CALCULATE ( [Revenue YTD], SAMEPERIODLASTYEAR ( dim_date[Date] ) )
Revenue YTD Growth % = DIVIDE ( [Revenue YTD] - [Revenue PY YTD], [Revenue PY YTD] )

Revenue PM = CALCULATE ( [Total Revenue], DATEADD ( dim_date[Date], -1, MONTH ) )
Revenue MoM % = DIVIDE ( [Total Revenue] - [Revenue PM], [Revenue PM] )

Revenue 7D Rolling Avg =
AVERAGEX ( DATESINPERIOD ( dim_date[Date], MAX ( dim_date[Date] ), -7, DAY ), [Total Revenue] )

Revenue 30D Rolling =
CALCULATE ( [Total Revenue], DATESINPERIOD ( dim_date[Date], MAX ( dim_date[Date] ), -30, DAY ) )

Revenue Running Total =
CALCULATE ( [Total Revenue], FILTER ( ALLSELECTED ( dim_date[Date] ), dim_date[Date] <= MAX ( dim_date[Date] ) ) )

Orders PY = CALCULATE ( [Orders], SAMEPERIODLASTYEAR ( dim_date[Date] ) )
Orders YoY % = DIVIDE ( [Orders] - [Orders PY], [Orders PY] )
AOV PY = CALCULATE ( [AOV], SAMEPERIODLASTYEAR ( dim_date[Date] ) )
AOV YoY % = DIVIDE ( [AOV] - [AOV PY], [AOV PY] )

// Latest-period KPI cards that ignore slicer selection on dates
Last Data Date = CALCULATE ( MAX ( fact_orders[OrderDate] ), REMOVEFILTERS ( dim_date ) )
Revenue Latest Month =
VAR lastDate = [Last Data Date]
RETURN CALCULATE ( [Total Revenue], REMOVEFILTERS ( dim_date ),
    DATESBETWEEN ( dim_date[Date], EOMONTH ( lastDate, -1 ) + 1, lastDate ) )
```

### 📁 03 Targets

```dax
Revenue Target = SUM ( fact_targets[RevenueTarget] )
Orders Target  = SUM ( fact_targets[OrdersTarget] )
Target Achievement % = DIVIDE ( [Net Sales], [Revenue Target] )
Target Variance = [Net Sales] - [Revenue Target]
Orders Target Achievement % = DIVIDE ( [Delivered Orders], [Orders Target] )

Target Status Color =
SWITCH ( TRUE (),
    [Target Achievement %] >= 1, "#22A06B",
    [Target Achievement %] >= 0.95, "#F5A524",
    "#E5484D" )
```

### 📁 04 Customers

```dax
Active Customers = DISTINCTCOUNT ( fact_orders[CustomerID] )

New Customers = CALCULATE ( [Active Customers], fact_orders[IsFirstOrder] = 1 )
Returning Customers = [Active Customers] - [New Customers]
New Customer % = DIVIDE ( [New Customers], [Active Customers] )

Orders per Customer = DIVIDE ( [Delivered Orders], [Active Customers] )

Repeat Customer Rate =
VAR cust = VALUES ( fact_orders[CustomerID] )
VAR repeaters = FILTER ( cust, CALCULATE ( [Delivered Orders] ) >= 2 )
RETURN DIVIDE ( COUNTROWS ( repeaters ), COUNTROWS ( cust ) )

Avg Customer Lifetime Value = AVERAGEX ( VALUES ( dim_customer[CustomerID] ), CALCULATE ( SUM ( dim_customer[Lifetime Value] ) ) )

Revenue per Customer = DIVIDE ( [Net Sales], [Active Customers] )

// Cohort retention — matrix: rows = dim_customer[CohortMonth], columns = fact_orders[Months Since First Order]
Cohort Size =
CALCULATE ( [Active Customers], REMOVEFILTERS ( fact_orders[Months Since First Order] ),
            fact_orders[Months Since First Order] = 0 )

Cohort Retention % = DIVIDE ( [Active Customers], [Cohort Size] )

// Churn: customers with no order in the last 60 days of the selected period
Churned Customers (60d) =
VAR endDate = MAX ( dim_date[Date] )
RETURN COUNTROWS (
    FILTER ( VALUES ( fact_orders[CustomerID] ),
        CALCULATE ( MAX ( fact_orders[OrderDate] ), REMOVEFILTERS ( dim_date ) , dim_date[Date] <= endDate ) < endDate - 60 ) )

Churn Rate (60d) = DIVIDE ( [Churned Customers (60d)], [Active Customers] )

Top 20% Customer Revenue Share =
VAR n = ROUNDUP ( [Active Customers] * 0.2, 0 )
VAR topCust = TOPN ( n, VALUES ( fact_orders[CustomerID] ), [Net Sales], DESC )
RETURN DIVIDE ( CALCULATE ( [Net Sales], topCust ), [Net Sales] )
```

### 📁 05 Products & Categories

```dax
Item Net Sales = CALCULATE ( SUM ( fact_order_items[LineNetValue] ), fact_order_items[ItemStatus] = "Delivered" )
Item COGS = CALCULATE ( SUM ( fact_order_items[LineCOGS] ), fact_order_items[ItemStatus] = "Delivered" )
Item Gross Margin % = DIVIDE ( [Item Net Sales] - [Item COGS], [Item Net Sales] )

Category Share % = DIVIDE ( [Item Net Sales], CALCULATE ( [Item Net Sales], REMOVEFILTERS ( dim_product ) ) )

Product Rank = RANKX ( ALLSELECTED ( dim_product[ProductName] ), [Item Net Sales], , DESC, Dense )

// Pareto — use on a combo chart (products sorted by revenue)
Pareto Cumulative % =
VAR cur = [Item Net Sales]
VAR tbl = ADDCOLUMNS ( ALLSELECTED ( dim_product[ProductName] ), "@rev", [Item Net Sales] )
RETURN DIVIDE ( SUMX ( FILTER ( tbl, [@rev] >= cur ), [@rev] ), SUMX ( tbl, [@rev] ) )

ABC Class =
SWITCH ( TRUE (), [Pareto Cumulative %] <= 0.7, "A", [Pareto Cumulative %] <= 0.9, "B", "C" )

Basket Penetration % =
DIVIDE ( CALCULATE ( DISTINCTCOUNT ( fact_order_items[OrderID] ), fact_order_items[ItemStatus] = "Delivered" ),
         CALCULATE ( [Delivered Orders], REMOVEFILTERS ( dim_product ) ) )

Out of Stock Lines = CALCULATE ( COUNTROWS ( fact_order_items ), fact_order_items[ItemStatus] = "Out of Stock - Refunded" )
Fill Rate % = 1 - DIVIDE ( [Out of Stock Lines], CALCULATE ( COUNTROWS ( fact_order_items ), fact_order_items[ItemStatus] <> "Cancelled" ) )
Private Label Share % = DIVIDE ( CALCULATE ( [Item Net Sales], dim_product[IsPrivateLabel] = 1 ), [Item Net Sales] )

// Market basket — create a disconnected copy:  'Product B' = SELECTCOLUMNS ( dim_product, "Category B", dim_product[Category], "SubCategory B", dim_product[SubCategory] )
Orders With Both =
VAR ordersA = CALCULATETABLE ( VALUES ( fact_order_items[OrderID] ), fact_order_items[ItemStatus] = "Delivered" )
VAR ordersB = CALCULATETABLE ( VALUES ( fact_order_items[OrderID] ), fact_order_items[ItemStatus] = "Delivered",
                REMOVEFILTERS ( dim_product ), TREATAS ( VALUES ( 'Product B'[SubCategory B] ), dim_product[SubCategory] ) )
RETURN IF ( SELECTEDVALUE ( dim_product[SubCategory] ) <> SELECTEDVALUE ( 'Product B'[SubCategory B] ),
            COUNTROWS ( INTERSECT ( ordersA, ordersB ) ) )

Basket Affinity % = DIVIDE ( [Orders With Both], CALCULATE ( DISTINCTCOUNT ( fact_order_items[OrderID] ), fact_order_items[ItemStatus] = "Delivered" ) )
```

### 📁 06 Delivery Operations

```dax
Avg Delivery Time (min) = CALCULATE ( AVERAGE ( fact_orders[ActualDeliveryMin] ), fact_orders[OrderStatus] <> "Cancelled" )
Median Delivery Time (min) = CALCULATE ( MEDIAN ( fact_orders[ActualDeliveryMin] ), fact_orders[OrderStatus] <> "Cancelled" )
P90 Delivery Time (min) = CALCULATE ( PERCENTILE.INC ( fact_orders[ActualDeliveryMin], 0.9 ), fact_orders[OrderStatus] <> "Cancelled" )
Avg Promised ETA (min) = AVERAGE ( fact_orders[PromisedETAMin] )

On-Time Delivery % = CALCULATE ( AVERAGE ( fact_orders[IsOnTime] ), fact_orders[OrderStatus] <> "Cancelled" )
Late Orders = CALCULATE ( [Orders], fact_orders[IsOnTime] = 0 )
Avg Delay When Late (min) = CALCULATE ( AVERAGE ( fact_orders[Delay Min] ), fact_orders[IsOnTime] = 0 )
Orders ≤ 10 min % = DIVIDE ( CALCULATE ( [Orders], fact_orders[ActualDeliveryMin] <= 10 ), [Delivered Orders] + [Returned Orders] )

Avg Picking Time = AVERAGE ( fact_orders[PickingTimeMin] )
Avg Packing Time = AVERAGE ( fact_orders[PackingTimeMin] )
Avg Rider Wait Time = AVERAGE ( fact_orders[RiderWaitTimeMin] )
Avg Travel Time = AVERAGE ( fact_orders[TravelTimeMin] )
Avg Distance (km) = AVERAGE ( fact_orders[DistanceKm] )

Cancellation Rate % = DIVIDE ( [Cancelled Orders], [Orders] )
Return Rate % = DIVIDE ( [Returned Orders], [Delivered Orders] + [Returned Orders] )

Peak Hour Order Share % = DIVIDE ( CALCULATE ( [Orders], fact_orders[IsPeakHour] = 1 ), [Orders] )
Rain Order Share % = DIVIDE ( CALCULATE ( [Orders], fact_orders[Weather] <> "Clear" ), [Orders] )

SLA Color =
SWITCH ( TRUE (), [On-Time Delivery %] >= 0.9, "#22A06B", [On-Time Delivery %] >= 0.8, "#F5A524", "#E5484D" )
```

### 📁 07 Riders

```dax
Active Riders = DISTINCTCOUNT ( fact_orders[RiderID] )
Orders per Rider = DIVIDE ( [Delivered Orders], [Active Riders] )
Rider On-Time % = [On-Time Delivery %]
Rider Avg Rating = [Avg Rating]

Rider Rank (On-Time) =
RANKX ( ALLSELECTED ( dim_rider[RiderID] ), [On-Time Delivery %] * 1000 + [Orders per Rider] / 1000, , DESC, Dense )
```

### 📁 08 Promotions

```dax
Coupon Orders = CALCULATE ( [Delivered Orders], fact_orders[CouponCode] <> "NO COUPON" )
Coupon Usage % = DIVIDE ( [Coupon Orders], [Delivered Orders] )
AOV with Coupon    = CALCULATE ( [AOV], fact_orders[CouponCode] <> "NO COUPON" )
AOV without Coupon = CALCULATE ( [AOV], fact_orders[CouponCode] = "NO COUPON" )
AOV Uplift % = DIVIDE ( [AOV with Coupon] - [AOV without Coupon], [AOV without Coupon] )

Coupon ROI =
DIVIDE ( CALCULATE ( [Gross Profit], fact_orders[CouponCode] <> "NO COUPON" ) - [Coupon Discount], [Coupon Discount] )

Customer Acquisition Cost (Coupon) =
DIVIDE ( CALCULATE ( [Coupon Discount], dim_coupon[CampaignType] = "New User" ),
         CALCULATE ( [New Customers], dim_coupon[CampaignType] = "New User" ) )

// What-if: Modeling ▸ New parameter ▸ "Discount Cut %" 0–50 step 5  → creates 'Discount Cut %'[Discount Cut % Value]
Simulated Gross Profit =
[Gross Profit] + [Product Discount] * SELECTEDVALUE ( 'Discount Cut %'[Discount Cut % Value], 0 ) / 100
```

### 📁 09 Customer Experience

```dax
Avg Rating = AVERAGE ( fact_orders[CustomerRating] )
Ratings Given = COUNT ( fact_orders[CustomerRating] )
Rating Response % = DIVIDE ( [Ratings Given], [Delivered Orders] + [Returned Orders] )
CSAT % (4-5★) = DIVIDE ( CALCULATE ( [Ratings Given], fact_orders[CustomerRating] >= 4 ), [Ratings Given] )
Low Ratings (1-2★) = CALCULATE ( [Ratings Given], fact_orders[CustomerRating] <= 2 )

NPS-style Score =
VAR promoters = CALCULATE ( [Ratings Given], fact_orders[CustomerRating] = 5 )
VAR detractors = CALCULATE ( [Ratings Given], fact_orders[CustomerRating] <= 3 )
RETURN DIVIDE ( promoters - detractors, [Ratings Given] ) * 100

Rating On-Time = CALCULATE ( [Avg Rating], fact_orders[IsOnTime] = 1 )
Rating Late    = CALCULATE ( [Avg Rating], fact_orders[IsOnTime] = 0 )
```

### 📁 10 Dynamic Titles & UX

```dax
Selected Period Label =
VAR mn = MIN ( dim_date[Date] ) VAR mx = MAX ( dim_date[Date] )
RETURN FORMAT ( mn, "dd mmm yyyy" ) & " – " & FORMAT ( mx, "dd mmm yyyy" )

Title Revenue Trend =
"Revenue trend · " & IF ( ISFILTERED ( dim_city[City] ), CONCATENATEX ( VALUES ( dim_city[City] ), dim_city[City], ", " ), "All cities" )

KPI Arrow Revenue =
VAR g = [Revenue YoY %]
RETURN IF ( ISBLANK ( g ), "", IF ( g >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( g ), "0.0%" ) & " vs PY" )

KPI Arrow Color = IF ( [Revenue YoY %] >= 0, "#22A06B", "#E5484D" )

Smart Insight Text =
VAR topCity = TOPN ( 1, VALUES ( dim_city[City] ), [Total Revenue] )
VAR topCat  = TOPN ( 1, VALUES ( dim_product[Category] ), [Item Net Sales] )
RETURN
"Revenue is " & FORMAT ( [Total Revenue], "₹#,##0" ) & " (" & [KPI Arrow Revenue] & "). "
 & MAXX ( topCity, dim_city[City] ) & " is the top city and "
 & MAXX ( topCat, dim_product[Category] ) & " the top category. On-time delivery is "
 & FORMAT ( [On-Time Delivery %], "0.0%" ) & " with an average rating of " & FORMAT ( [Avg Rating], "0.00" ) & "★."

// SVG data-bar for tables/matrices (set column Data category = Image URL)
SVG Target Bar =
VAR pct = MIN ( [Target Achievement %], 1.3 )
VAR w = INT ( pct / 1.3 * 100 )
VAR col = [Target Status Color]
RETURN "data:image/svg+xml;utf8," &
"<svg xmlns='http://www.w3.org/2000/svg' width='120' height='16'>" &
"<rect x='0' y='4' width='100' height='8' rx='4' fill='%23F1F1F1'/>" &
"<rect x='0' y='4' width='" & w & "' height='8' rx='4' fill='" & SUBSTITUTE ( col, "#", "%23" ) & "'/>" &
"<line x1='77' y1='0' x2='77' y2='16' stroke='%231C1C28' stroke-width='2'/></svg>"
```

---

## 4. Calculation group — Time Intelligence

Model view ▸ **Calculation group** (or Tabular Editor). Name: `Time Calc`, column: `Period`.

| Item | Expression |
|---|---|
| Current | `SELECTEDMEASURE ()` |
| PY | `CALCULATE ( SELECTEDMEASURE (), SAMEPERIODLASTYEAR ( dim_date[Date] ) )` |
| YoY | `SELECTEDMEASURE () - CALCULATE ( SELECTEDMEASURE (), SAMEPERIODLASTYEAR ( dim_date[Date] ) )` |
| YoY % | `VAR py = CALCULATE ( SELECTEDMEASURE (), SAMEPERIODLASTYEAR ( dim_date[Date] ) ) RETURN DIVIDE ( SELECTEDMEASURE () - py, py )` — format string: `"0.0%"` |
| MTD | `TOTALMTD ( SELECTEDMEASURE (), dim_date[Date] )` |
| QTD | `TOTALQTD ( SELECTEDMEASURE (), dim_date[Date] )` |
| YTD | `TOTALYTD ( SELECTEDMEASURE (), dim_date[Date] )` |

Use on the **Sales & Growth** page as a column slicer / matrix column so one visual shows Revenue, Orders and AOV across all periods.

---

