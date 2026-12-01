# 🧮 DAX Measures Reference

All business logic in the dashboard lives in **24 DAX measures** stored in a dedicated measure table (`measuress`). This page explains what each measure means, how it's calculated in business terms, and where it appears.

← [Back to README](../README.md) · [Data Model](DATA_MODEL.md)

---

## Contents
- [Core Volume & Revenue](#1-core-volume--revenue)
- [Rates & Efficiency](#2-rates--efficiency)
- [Vehicle Analysis](#3-vehicle-analysis)
- [Revenue Risk & Leakage](#4-revenue-risk--leakage)
- [Customer Segmentation](#5-customer-segmentation)
- [Customer Cancellations](#6-customer-cancellations)
- [Helper Measures](#7-helper-measures)
- [Measure → Page Map](#-measure--page-map)

---

## 1. Core Volume & Revenue

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `Booking_Count` | Total booking requests made | Count of all bookings | ~150K |
| `Completed_Bookings` | Rides that finished successfully | Count of bookings where *Booking Status = Completed* | **93K** |
| `Lost_Bookings` | Requests that did not become a completed ride | Bookings that were cancelled (by customer or driver) or left incomplete | **57K** |
| `Booking_value` | Total revenue earned | Sum of *Booking Value* | **₹52M** |
| `Total_Distance` | Total kilometres travelled | Sum of ride distance | **2.51M km** |
| `Average_Distance` | Typical trip length | Average ride distance | **24.64 km** |
| `Customer_Count` | Number of customers in the current filter | Distinct count of *Customer ID* | 104K |

## 2. Rates & Efficiency

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `Completion Rate %` | Share of requests that became completed rides | `Completed_Bookings ÷ Booking_Count` | **62.21%** |
| `Avg Revenue per Booking` | Average earning per booking request | `Booking_value ÷ Booking_Count` | **₹348.51** |
| `Revenue per KM` | Earnings per kilometre travelled | `Booking_value ÷ Total_Distance` | **₹20.63** |
| `MoM Revenue %` | Month-over-month revenue growth | `(This month revenue − Previous month revenue) ÷ Previous month revenue` | 0.09 |

> 💡 **Why it matters:** Completion rate is the dashboard's most important health metric. Every percentage point of improvement turns lost requests into revenue.

## 3. Vehicle Analysis

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `Contri %` | Each vehicle type's share of total revenue | `Booking_value ÷ Booking_value for all vehicle types` | Auto = 24.84% |
| `Top Revenue Vehicle` | Vehicle type that earns the most (text) | Vehicle type with the highest `Booking_value` | **Auto** |
| `Top Vehicle Revenue Contribution %` | Revenue share of that top vehicle | `Contri %` of the top vehicle | **24.84%** |

## 4. Revenue Risk & Leakage

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `Lost Revenue` | Estimated revenue lost from rides that never completed | Value of lost bookings, estimated from their booking value or the average booking value | **₹19.80M** |
| `Lost Revenue %` | Lost revenue relative to total potential | `Lost Revenue ÷ (Booking_value + Lost Revenue)` | — |

## 5. Customer Segmentation

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `First_Time` | Customers who rode once | Customers with exactly 1 booking | **48K** |
| `Return_Time` | Customers who came back for a second ride | Customers with exactly 2 bookings | **6K** |
| `Regular_Customer` | Repeat, loyal customers | Customers with more than 2 bookings | **11K** |

> 💡 **Why it matters:** One-time riders far outnumber returning and regular riders combined, which shows a clear retention gap.

## 6. Customer Cancellations

| Measure | Business meaning | Calculation logic | Value |
|---|---|---|---:|
| `Customer Cancelled Count` | Rides cancelled by the customer | Count where *Booking Status = Cancelled by Customer* | **11K** |
| `Customer Cancellation Rate` | Share of bookings cancelled by customers | `Customer Cancelled Count ÷ Booking_Count` | **7%** |
| `Customer Cancelled Revenue Impact` | Revenue lost to customer cancellations | Customer-cancelled bookings × average booking value | **₹5.34M** |
| `Customer Revenue Risk %` | That loss as a share of revenue | `Customer Cancelled Revenue Impact ÷ Booking_value` | **10%** |
| `Top Customer Cancellation Reason` | Most common reason customers give (text) | Reason with the highest count | **Wrong Address** |

## 7. Helper Measures

| Measure | Purpose |
|---|---|
| `Bookings_Remove_Status_Filter` | Returns bookings with the *Booking Status* filter removed, so trend charts stay complete when a status (Completed / Cancelled / Incomplete) is selected |

---

## 🗺 Measure → Page Map

| Measure | Overview | Vehicle | Revenue | Customer | Location |
|---|:---:|:---:|:---:|:---:|:---:|
| Completed_Bookings / Lost_Bookings / Booking_value / Total_Distance / Average_Distance | ✅ | ✅ | ✅ | ✅ | ✅ |
| Booking_Count, Bookings_Remove_Status_Filter | ✅ | | | ✅ | ✅ |
| Completion Rate %, Contri %, Lost Revenue %, Top Revenue Vehicle, Top Vehicle Revenue Contribution % | | ✅ | | | |
| Avg Revenue per Booking, Revenue per KM, MoM Revenue %, Lost Revenue | | | ✅ | | |
| Customer_Count | | ✅ | | ✅ | |
| First_Time, Return_Time, Regular_Customer, Customer Cancellation Rate, Customer Cancelled Count, Customer Cancelled Revenue Impact, Customer Revenue Risk %, Top Customer Cancellation Reason | | | | ✅ | |

---

## 📤 Exporting the exact DAX formulas

The calculation logic above describes each measure in business terms. To publish the exact DAX code:

1. Open `Uber.pbix` in Power BI Desktop.
2. Go to **DAX query view** (the fourth icon on the left rail).
3. Run:
   ```dax
   EVALUATE
   SELECTCOLUMNS(
       INFO.VIEW.MEASURES(),
       "Measure", [Name],
       "Table", [Table],
       "DAX", [Expression]
   )
   ```
4. Copy the result grid and paste each expression into a `Formula` code block under the matching measure above.
