## Documentation Note

These DAX measures are documented from the original project working file. Some measure and column references may require verification against the Power BI data model. The formulas are presented for project documentation purposes.

# DAX Measures – Walmart Customer Retention Analytics

This document contains the DAX measures and calculated columns used in the Power BI dashboard for customer churn, retention, repeat purchase behaviour, promotion analysis, store performance, and Customer Lifetime Value (CLV).

## 1. Data Modelling & Cleaning

```dax
Membership_Duration =
DATEDIFF(
    Customer_Demographics[Membership_Since],
    TODAY(),
    DAY
)
```

```dax
Membership_Years =
Customer_Demographics[Membership_Duration] / 365
```

```dax
Transaction_Year =
YEAR(Customer_Transactions[Transaction_Date])
```

```dax
Transaction_Month =
FORMAT(Customer_Transactions[Transaction_Date], "MMM")
```

```dax
Transaction_Month_Number =
MONTH(Customer_Transactions[Transaction_Date])
```

## 2. Customer Churn & Retention

```dax
Churn Rate (%) =
DIVIDE([Churned Customers], [Total Customers], 0)
```

```dax
Churned Customers =
CALCULATE(
    COUNTROWS(Churn_Labelled_Customers),
    Churn_Labelled_Customers[Churn_Flag] = 1
)
```

```dax
Total Customers =
DISTINCTCOUNT(Churn_Labelled_Customers[Customer_ID])
```

```dax
Repeat Customers =
CALCULATE(
    DISTINCTCOUNT(Customer_Transactions[Customer_ID]),
    FILTER(
        VALUES(Customer_Transactions[Customer_ID]),
        CALCULATE(COUNT(Customer_Transactions[Transaction_ID])) > 1
    )
)
```

```dax
Churn Status =
IF(
    Churn_Labelled_Customers[Churn_Flag] = 1,
    "Churned",
    "Active"
)
```

```dax
Funnel Value =
SWITCH(
    SELECTEDVALUE('Funnel Stages'[Stage]),
    "Total Customers", [Total Customers],
    "Repeat Customers", [Repeat Customers],
    "Churned Customers", [Churned Customers]
)
```

## 3. Repeat Purchase Analysis

```dax
Customer_Purchase_Summary =
SUMMARIZE(
    Customer_Transactions,
    Customer_Transactions[Customer_ID],
    "Purchase_Count",
    COUNT(Customer_Transactions[Customer_ID])
)
```

```dax
Customer_Segment =
SWITCH(
    TRUE(),
    [Purchase_Count] <= 3, "Low-Tier",
    [Purchase_Count] <= 8, "Mid-Tier",
    "High-Tier"
)
```

```dax
Avg_Purchase_Freq =
AVERAGE(Customer_Purchase_Summary[Purchase_Count])
```

```dax
Avg_Purchase_Frequency =
DIVIDE(
    COUNTROWS(Customer_Transactions),
    DISTINCTCOUNT(Customer_Transactions[Customer_ID]),
    0
)
```

```dax
Repeat Flag =
IF(
    Customer_Transactions[Transaction Count per Customer] > 1,
    "Repeat",
    "One-Time"
)
```

```dax
Transaction Count =
COUNT(Customer_Transactions[Transaction_ID])
```

```dax
Transaction Count per Customer =
CALCULATE(
    COUNT(Customer_Transactions[Transaction_ID]),
    ALLEXCEPT(
        Customer_Transactions,
        Customer_Transactions[Customer_ID]
    )
)
```

```dax
Age_Group =
SWITCH(
    TRUE(),
    Customer_Demographics[Age] <= 25, "18-25",
    Customer_Demographics[Age] <= 40, "26-40",
    Customer_Demographics[Age] <= 60, "41-60",
    "60+"
)
```

## 4. Promotion & Loyalty Analysis

```dax
Promo Transactions =
CALCULATE(
    COUNTROWS(Customer_Transactions),
    Customer_Transactions[Promotion_Applied] = "Yes"
)
```

```dax
Promo Transactions % =
DIVIDE([Promo Transactions], [Total Transactions])
```

```dax
Avg Purchase (Promo) =
CALCULATE(
    AVERAGE(Customer_Transactions[Amount]),
    Customer_Transactions[Promotion_Applied] = "Yes"
)
```

```dax
Avg Purchase (No Promo) =
CALCULATE(
    AVERAGE(Customer_Transactions[Amount]),
    Customer_Transactions[Promotion_Applied] = "No"
)
```

```dax
Total Points Earned =
SUM(Loyalty_Program[Points_Earned])
```

```dax
Total Points Redeemed =
SUM(Loyalty_Program[Points_Redeemed])
```

## 5. Store & Channel Performance

```dax
Avg Transaction =
AVERAGE(Customer_Transactions[Amount])
```

```dax
Total Transactions =
COUNTROWS(Customer_Transactions)
```

```dax
Total Spent =
SUM(Customer_Transactions[Amount])
```

```dax
Retention Rate =
DIVIDE(
    DISTINCTCOUNT(Customer_Transactions[Customer_ID]) - [Churned Customers],
    DISTINCTCOUNT(Customer_Transactions[Customer_ID])
)
```

## 6. Customer Lifetime Value (CLV)

```dax
CLV =
AVERAGEX(
    VALUES(Customer_Demographics[Customer_ID]),
    VAR Duration =
        CALCULATE(
            MAX(Customer_Demographics[Membership_Duration])
        )
    RETURN
        DIVIDE([Total Spent], Duration / 365, 0)
)
```

```dax
Avg CLV =
AVERAGEX(
    VALUES(Customer_Demographics[Customer_ID]),
    [CLV]
)
```

```dax
CLV Segment =
SWITCH(
    TRUE(),
    [CLV] > 800, "High Value",
    [CLV] > 400, "Medium Value",
    "Low Value"
)
```

```dax
CLV Segment (Low/High) =
IF(CLV_Value >= AvgCLV, "High CLV", "Low CLV")
```

```dax
Days Since Last Purchase =
DATEDIFF(LastPurchase, MaxDate, DAY)
```

```dax
Days Bucket =
SWITCH(
    TRUE(),
    Customer_Demographics[Days Since Last Purchase] <= 30, "0-30 Days",
    Customer_Demographics[Days Since Last Purchase] <= 90, "31-90 Days",
    Customer_Demographics[Days Since Last Purchase] <= 180, "91-180 Days",
    "180+ Days"
)
```

## 7. Dashboard Metrics & Slicers

The dashboard uses the following metrics across its pages:

- **Page 1:** Churn Rate, CLV, Average CLV, Repeat Customers, Retention Rate.
- **Page 2:** Promotion Transactions %, Average Purchase with and without promotions, Total Points Earned, Total Points Redeemed.
- **Page 3:** Average Transaction, Total Transactions, Total Spent, Retention Rate.
- **Page 4:** Churn Status, Repeat Flag, Customer Segment, High Value Flag, High Value Customers.

**Slicers:** Region, Channel, Income Group, Loyalty Tier, Age Group, and CLV Segment.

## Notes

- These formulas are documented from the project working document.
- Some expressions reference existing measures, calculated columns, or tables that must be available in the Power BI data model.
- The retention formula in the original document contains a possible typo in the measure name. This version uses `[Churned Customers]`; verify that this is the actual measure name in the Power BI model.
- The CLV segmentation and recency expressions also depend on model fields or measures such as `CLV_Value`, `AvgCLV`, `LastPurchase`, and `MaxDate`.
