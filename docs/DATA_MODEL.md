# 🧱 Data Model & Data Dictionary

How the data behind the Uber dashboard is structured, and what each field means.

← [Back to README](../README.md) · [DAX Measures](DAX_MEASURES.md)

---

## Model Overview

The model follows a **star-schema** style: one central fact table of bookings, surrounded by supporting tables for dates, vehicle images and report interactivity.

```mermaid
erDiagram
    CALENDER ||--o{ UBER : "Date"
    IMG ||--o{ UBER : "Vehicle Type"
    UBER ||--o{ CANCEL_RIDES : "booking / reason"

    UBER {
        text Booking_ID
        date Date
        text Booking_Status
        text Customer_ID
        text Vehicle_Type
        text Pickup_Location
        text Drop_Location
        number Booking_Value
        number Ride_Distance
        text Payment_Method
        number Customer_Rating
        number Driver_Ratings
        text Time_Slot
    }
    CALENDER {
        date Date
        text month
        text Weekday
    }
    IMG {
        text Vehicle_Type
        text IMG_url
    }
```

| Table | Type | Role |
|---|---|---|
| **Uber** | Fact | One row per booking request (~150K rows), the source of every KPI |
| **Calender** | Dimension | Date table that powers month, quarter and weekday analysis |
| **IMG** | Dimension | Maps each vehicle type to an image URL for the visual vehicle selector and table |
| **Cancel Rides** | Supporting | Cancellation detail used for cancellation-reason analysis |
| **Date Axis** | Field parameter | Drives the **Month / Quarter** toggle buttons on the trend charts |
| **measuress** | Measure table | Holds all 24 DAX measures ([full reference](DAX_MEASURES.md)) |
| **Test** | Scratch | Not used by any visual |

> Relationship keys are inferred from how the report uses the fields. Confirm them in Power BI Desktop under **Model view**.

---

## Data Dictionary: `Uber` (fact table)

| Column | Type | Description | Example values |
|---|---|---|---|
| Booking ID* | Text | Unique ID of each booking request | — |
| Date* | Date | Date of the booking | Jan–Dec |
| Booking Status | Text | Final outcome of the request | Completed, Cancelled, Incomplete |
| Customer ID | Text | Unique customer identifier | C1000119 |
| Vehicle Type | Text | Ride category booked | Auto, Bike, Go Mini, Go Sedan, Premier Sedan, Uber XL |
| Ve_Type | Text | Display version of vehicle type used in visuals | Same as above |
| Pickup Location | Text | Area where the ride started | Khandsa, Saket, AIIMS |
| Drop Location | Text | Area where the ride ended | Ashram, Barakhamba Road |
| Booking Value | Number (₹) | Fare amount of the booking | 634, 1498 |
| Ride Distance* | Number (km) | Distance travelled | ~24.6 avg |
| Payment Method | Text | How the customer paid | UPI, Cash, Uber Wallet, Credit Card, Debit Card |
| Customer Rating | Decimal | Rating given **by** the customer (1–5) | 4.40 avg |
| Driver Ratings | Decimal | Rating given **to** the driver (1–5) | 4.23 avg |
| Time Slot | Text | 3-hour time bucket derived from booking time | 06 PM – 09 PM |
| Cancellation reason* | Text | Why a ride was cancelled (when applicable) | Wrong Address |

> **Note:** fields marked with an asterisk (*) are used by the measures but their exact column names were not visible in the report file, so check them in Power BI Desktop.
>
> `Time Slot` is a **derived column** that groups booking times into 3-hour buckets for the day × time heatmap on the Location page.

## Data Dictionary: `Calender`

| Column | Description |
|---|---|
| Date | Continuous calendar date (key) |
| month | Month name, used on all trend axes |
| Weekday | Day name (Sun–Sat), used on the heatmap columns |
| Quarter* | Quarter label, used by the Month / Quarter toggle |

## Data Dictionary: `IMG`

| Column | Description |
|---|---|
| Vehicle Type | Vehicle category (key to `Uber`) |
| IMG | Image URL, shown with the image-URL data category |

---

## Design Decisions

- **Separate measure table:** keeps all business logic in one place and out of the data tables.
- **Field parameter for Month / Quarter:** one chart switches its grain instead of duplicating visuals.
- **Image table:** turns a plain vehicle-type filter into a visual, clickable selector.
- **Derived time slots:** 3-hour buckets make the demand heatmap readable compared with 24 hourly columns.
