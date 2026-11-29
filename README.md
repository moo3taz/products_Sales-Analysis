# 📊 End-to-End Retail Sales & Profitability Analysis (2024–2025)

An end-to-end **Power BI** Business Intelligence project analyzing retail sales performance, profitability, operational efficiency, and branch target attainment across **9 branches in Egypt** (2024–2025).

---

## 🎯 Project Objectives
- Transform messy, multi-sheet raw retail data into a clean, reliable **Star Schema** data model.
- Build dynamic **DAX** measures with proper filter context to evaluate revenue, profitability, YoY growth, target variance, and order fulfillment.
- Uncover actionable business insights regarding category profitability leaks, branch performance, and customer purchasing behavior.

---

## 🗂️ Dataset Overview
The raw dataset (`Sales_Data_Raw.xlsx`) consists of **6 operational tables** (~5,000 sales line items):
- **`Sales` (Fact Table):** Order IDs, dates (`OrderDate`, `ShipDate`), customer/product/employee/branch keys, quantities, unit prices, discounts, payment methods, channels, and order statuses.
- **`Targets` (Fact Table):** Monthly sales targets per branch across 2024 and 2025.
- **`Customers` (Dimension):** Customer demographics, city, segment, and signup dates.
- **`Products` (Dimension):** Product names, categories, subcategories, brands, and unit costs.
- **`Employees` (Dimension):** Sales representatives, roles, hire dates, and assigned branches.
- **`Branches` (Dimension):** Branch names, cities, regions, and store managers.

---

## 🧹 Data Cleaning & Transformation (Power Query)
Before modeling, extensive data quality issues were identified and resolved in **Power Query**:
1. **Deduplication:** Removed 30 duplicate order rows in `Sales` and 8 duplicate `CustomerID` records in `Customers`.
2. **Date Validation:** Fixed invalid future year typos (`2042` corrected to `2025`) in `OrderDate` by cross-referencing `ShipDate`.
3. **Numeric & Currency Standardization:**
   - Stripped text currency labels (`"EGP"`, commas) from `UnitPrice` and converted to proper decimal types.
   - Normalized mixed discount representations (`15%`, `15`, `0.15`) into a uniform decimal scale (`0.00`–`1.00`).
   - Handled negative (`-1`) and extreme outlier (`999`) quantities.
4. **Text & Categorical Standardization:** Unified inconsistent naming conventions across cities (`Alex` → `Alexandria`), channels (`In Store` / `instore` → `In-Store`), and order statuses (`complete` → `Completed`).
5. **Missing Value Imputation:** Imputed missing `Gender` records using name-based classification and standardized `null` categorical values.

---

## 🧱 Data Modeling (Star Schema)
- Designed a **Star Schema** linking the `Sales` fact table to `Customers`, `Products`, `Employees`, `Branches`, and a dedicated **`DimDate`** calendar table (marked as Date Table).
- Connected monthly branch `Targets` to `Branches` and `DimDate` (via month-start date keys) to enable seamless time-intelligence and target vs. actual comparisons.

---

## 📐 Key DAX Measures

### 1. Core Sales & Profitability *(Filtered for `OrderStatus = "Completed"`)*
```dax
Net Sales = 
CALCULATE(
    SUMX(
        Sales,
        Sales[Quantity] * Sales[UnitPrice] * (1 - Sales[DiscountPct])
    ),
    Sales[OrderStatus] = "Completed"
)

Total Cost = 
CALCULATE(
    SUMX(
        Sales,
        Sales[Quantity] * RELATED(Products[UnitCost])
    ),
    Sales[OrderStatus] = "Completed"
)

Profit = [Net Sales] - [Total Cost]

Profit Margin % = DIVIDE([Profit], [Net Sales])
```

### 2. Orders, Customers & Pricing
```dax
Orders = 
CALCULATE(
    DISTINCTCOUNT(Sales[OrderID]),
    Sales[OrderStatus] = "Completed"
)

Units Sold = 
CALCULATE(
    SUM(Sales[Quantity]),
    Sales[OrderStatus] = "Completed"
)

Average Order Value = DIVIDE([Net Sales], [Orders])

Avg Selling Price = DIVIDE([Net Sales], [Units Sold])

Unique Customers = 
CALCULATE(
    DISTINCTCOUNT(Sales[CustomerID]),
    Sales[OrderStatus] = "Completed",
    NOT(ISBLANK(Sales[CustomerID])),
    Sales[CustomerID] <> "Unknown"
)
```

### 3. Time Intelligence & Target Attainment
```dax
Net Sales PY = 
CALCULATE(
    [Net Sales],
    SAMEPERIODLASTYEAR(DimDate[Date])
)

YoY Growth % = DIVIDE([Net Sales] - [Net Sales PY], [Net Sales PY])

Target = SUM(Targets[Target])

Target Achievement % = DIVIDE([Net Sales], [Target])

Sales vs Target = [Net Sales] - [Target]
```

### 4. Operational KPIs
```dax
Cancellation Rate = 
DIVIDE(
    CALCULATE(DISTINCTCOUNT(Sales[OrderID]), Sales[OrderStatus] = "Cancelled"),
    DISTINCTCOUNT(Sales[OrderID])
)

Return Rate = 
DIVIDE(
    CALCULATE(DISTINCTCOUNT(Sales[OrderID]), Sales[OrderStatus] = "Returned"),
    DISTINCTCOUNT(Sales[OrderID])
)

Avg Delivery Days = 
AVERAGEX(
    FILTER(
        Sales,
        NOT(ISBLANK(Sales[ShipDate])) && NOT(ISBLANK(Sales[OrderDate]))
    ),
    DATEDIFF(Sales[OrderDate], Sales[ShipDate], DAY)
)
```

---

## 📈 Key Business Insights
- **Strong Revenue & Profit Expansion:** Net Sales increased by **+15.57%** YoY from **37.12M EGP** (2024) to **42.91M EGP** (2025), while Net Profit jumped **+53.48%** (from **3.96M EGP** to **6.07M EGP**) as overall Profit Margin improved by **+3.50 percentage points** (`10.66%` → `14.16%`).
- **Category Profitability Leak:** **Mobiles** (`31.44M EGP`) and **Laptops** (`28.02M EGP`) generated over 74% of total revenue, while **Home Appliances** achieved the highest positive margin (`15.69%`). Conversely, **Accessories** recorded a cumulative loss of **-705.9K EGP** (`-47.7%` margin), indicating aggressive discounting or unit cost mispricing.
- **Branch Target Execution:** Cumulative target attainment reached **98.52%** across both years, led by **Aswan (`B09`)** at **100.73%**.

---

## 🛠️ Tools & Technologies
- **Power BI Desktop** (Data Modeling, DAX, Interactive Visualizations)
- **Power Query (M)** (ETL, Data Cleaning & Normalization)
- **Microsoft Excel** (Data Exploration & Lookup Mapping)

---

## 🚀 How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If refreshing data sources, update the file path parameter in **Power Query** to point to your local copy of `Sales_Data_Raw.xlsx`.
