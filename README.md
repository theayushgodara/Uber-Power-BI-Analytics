<div align="center">

# 🚖 Uber Ride Analytics — Power BI Dashboard

**Turning 150,000 ride bookings into decisions on revenue, fleet, customers and demand.**

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/power-query/)
[![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?style=for-the-badge&logo=microsoft&logoColor=white)](https://app.fabric.microsoft.com/)

### [🔗 **View the Live Interactive Dashboard**](https://app.fabric.microsoft.com/view?r=eyJrIjoiMWM3NDhiOWItNWZhNi00ODc2LTg1MjQtYmM2Y2Y5ODM1MTJkIiwidCI6ImY5YTQzODQwLWY3OGUtNDE3Yy05ZDgwLTg5NTJhMmJhN2Y0YiJ9)

<img src="assets/screenshots/home.png" alt="Uber dashboard home page" width="900"/>

</div>

---

## 📑 Table of Contents

- [At a Glance](#-at-a-glance)
- [Business Questions Answered](#-business-questions-answered)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Dashboard Walkthrough](#-dashboard-walkthrough)
- [How It Was Built](#-how-it-was-built)
- [Dataset](#-dataset)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)
- [Skills Demonstrated](#-skills-demonstrated)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📊 At a Glance

| 🚗 Completed Bookings | ❌ Lost Bookings | 💰 Revenue | 🛣️ Total Distance | 📏 Avg Distance | ⭐ Customer Rating | ⭐ Driver Rating |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **93K** | **57K** | **₹52M** | **2.51M km** | **24.64 km** | **4.40** | **4.23** |

> **What does "Lost Bookings" mean?** Of roughly 150K booking requests, about 93K were completed and 57K were **lost**: cancelled by the customer or driver, or left incomplete. That puts the ride completion rate at **62.21%**, and closing that gap is the biggest opportunity this dashboard surfaces.

---

## ❓ Business Questions Answered

| Question | Answered on |
|---|---|
| How is the business performing overall, month by month? | [Overview](#-dashboard-walkthrough) |
| Which vehicle types earn the most, and how reliably do they complete rides? | [Vehicle](#-dashboard-walkthrough) |
| Where does revenue come from, and how much is being lost? | [Revenue](#-dashboard-walkthrough) |
| Are customers loyal, and why do they cancel? | [Customer](#-dashboard-walkthrough) |
| Where and when is demand highest? | [Location](#-dashboard-walkthrough) |

---

## 💡 Key Insights

### 🚗 Fleet & Vehicles
- **Auto is the top earner** with **₹12.9M (24.8%)** of revenue, followed by Bike (₹11.5M, 22.1%) and Go Mini (₹10.3M, 19.9%).
- **Budget categories dominate.** Auto, Bike and Go Mini together bring in **~67% of revenue**.
- **Uber XL contributes under 3%** (₹1.5M), so it is a niche segment.

### 💰 Revenue
- **₹19.8M of revenue was lost** to incomplete and cancelled rides. That is equal to **~38% of the revenue actually earned**.
- **UPI is the leading payment method** (~₹23M, ~45%), followed by Cash (~₹13M). About **3 in 4 rupees are paid digitally**.
- Average revenue is **₹348.51 per booking** and **₹20.63 per km**.
- **February is the weakest month** for both bookings and revenue (₹3.97M). Part of this is simply that the month is shorter. March rebounds to the yearly peak.

### 👥 Customers
- **"Wrong Address" is the #1 customer cancellation reason.** It is a fixable, product-side problem.
- Customer cancellations: **11K rides**, a **7% cancellation rate**, and **₹5.34M in revenue impact** (10% of revenue at risk).
- **Most customers ride only once:** ~48K first-time riders vs ~11K regulars and ~6K returning. Retention is weak.
- Ratings are healthy but not exceptional: **customers 4.40★, drivers 4.23★**.

### 📍 Location & Time
- **Khandsa** is the top pickup point (600 rides) and **Ashram** the top drop point (592 rides).
- **6 PM – 9 PM is the busiest time slot**, with **Sunday and Monday evenings** showing the highest values in the heatmap.
- Demand is spread evenly across top areas (Khandsa, Barakhamba Road, Saket, Badarpur each ~920–950 km). No single area dominates.

---

## ✅ Recommendations

| # | Insight | Recommended action | Expected impact |
|:---:|---|---|---|
| 1 | "Wrong Address" is the top cancellation reason | Add map-pin confirmation and address autocomplete at booking | Fewer customer cancellations; recover part of the ₹5.34M impact |
| 2 | Only 62% of bookings are completed | Investigate driver-side cancellations and incomplete rides; add incentives for completing accepted trips | Recover part of the ₹19.8M lost revenue |
| 3 | Most customers are one-time riders | Run "second ride" discounts and loyalty rewards for first-time users | Higher repeat rate and lifetime value |
| 4 | 6–9 PM is peak demand, especially Sun/Mon | Pre-position drivers and apply targeted surge pricing in the evening slot | Shorter wait times, more completed rides |
| 5 | Auto, Bike and Go Mini drive ~67% of revenue | Prioritise driver onboarding and promotions in budget categories | Protect the core revenue base |
| 6 | Digital payments are ~75% of revenue | Offer UPI or wallet cashback to move cash riders to digital payment | Faster settlement, less cash handling |

---

## 🧭 Dashboard Walkthrough

The report has **six pages** connected by a sidebar of icon buttons. Every analytical page shares the same KPI header and vehicle-type selector, so filters behave the same way everywhere.

<details open>
<summary><b>1️⃣ Home: Landing Page</b></summary>

<br>

A branded entry page that explains what the dashboard covers and links to each analytical page.

<img src="assets/screenshots/home.png" alt="Home page" width="900"/>
</details>

<details>
<summary><b>2️⃣ Overview: Executive Snapshot</b></summary>

<br>

**Purpose:** Business health at a glance for executives.

**Visuals:** KPI cards · bookings and revenue trends with a Month/Quarter toggle · revenue by vehicle type · top pickup and drop locations · average customer and driver ratings.

**What it shows:** Bookings hold steady at ~7.5K–8K per month, with a clear February dip. Auto leads revenue across every month.

<img src="assets/screenshots/overview.png" alt="Overview page" width="900"/>
</details>

<details>
<summary><b>3️⃣ Vehicle: Fleet Performance</b></summary>

<br>

**Purpose:** Find out which vehicle types drive the business.

**Visuals:** Vehicle-wise table (customers, revenue, completed bookings, contribution %) · sparklines of completed bookings by month · top revenue vehicle · completion vs incomplete rate.

**What it shows:** Auto earns 24.84% of revenue. Overall, 62.21% of rides complete and 38.19% don't.

<img src="assets/screenshots/vehicle.png" alt="Vehicle page" width="900"/>
</details>

<details>
<summary><b>4️⃣ Revenue: Financial Health & Leakage</b></summary>

<br>

**Purpose:** Show where money comes from and where it leaks.

**Visuals:** Monthly/quarterly revenue trend · revenue by vehicle, payment method and top customers · MoM change · average revenue per booking · revenue per km · lost revenue.

**What it shows:** ₹19.8M is lost to rides that never complete. UPI is the dominant payment channel.

<img src="assets/screenshots/revenue.png" alt="Revenue page" width="900"/>
</details>

<details>
<summary><b>5️⃣ Customer: Behaviour & Cancellations</b></summary>

<br>

**Purpose:** Understand loyalty and why customers cancel.

**Visuals:** Segmentation (first-time / returning / regular) · cancellation rate and revenue risk · customer trend · payment preference · top cancellation reason · customer-level detail table.

**What it shows:** "Wrong Address" leads cancellations, which cost ₹5.34M. Most riders never come back for a second trip.

<img src="assets/screenshots/customer.png" alt="Customer page" width="900"/>
</details>

<details>
<summary><b>6️⃣ Location: Demand Patterns</b></summary>

<br>

**Purpose:** Show where and when demand happens, to support driver allocation.

**Visuals:** Distance trend · distance by vehicle type · distance by area · day × time-slot heatmap.

**What it shows:** Evening (6–9 PM) is the peak slot. Top areas have near-equal activity.

<img src="assets/screenshots/location.png" alt="Location page" width="900"/>
</details>

---

## 🛠 How It Was Built

```mermaid
flowchart LR
    A[(Raw ride data<br/>150K rows)] --> B[Power Query<br/>cleaning & shaping]
    B --> C[Data model<br/>relationships]
    C --> D[DAX measures<br/>KPIs & time intelligence]
    D --> E[6-page report<br/>Power BI Desktop]
    E --> F[Published to<br/>Microsoft Fabric]
```

| Step | What was done |
|---|---|
| **Data preparation** | Cleaned and shaped the ride data in Power Query: data types, date attributes (month, quarter, weekday) and time-slot buckets |
| **Modelling** | Star schema: a booking fact table with Calendar and vehicle-image dimensions, a dedicated measure table, and a field parameter for the Month/Quarter toggle |
| **DAX measures** | 24 measures: completion rate, revenue contribution %, MoM revenue change, revenue per km, lost revenue, customer segmentation, cancellation impact and more |
| **Design** | Uber-inspired monochrome theme, sidebar navigation, Month/Quarter toggle buttons, vehicle images, sparklines and a heatmap |
| **Publishing** | Shared publicly through Microsoft Fabric / Power BI Service |

### 📘 Technical documentation

| Document | What's inside |
|---|---|
| [🧮 DAX Measures Reference](docs/DAX_MEASURES.md) | All 24 measures: business meaning, calculation logic, values, and which page uses each |
| [🧱 Data Model & Data Dictionary](docs/DATA_MODEL.md) | Table roles, relationship diagram, column definitions, design decisions |
| [🎨 Dashboard Polish Checklist](docs/DASHBOARD_IMPROVEMENTS.md) | Planned visual and UX refinements to the report |

---

## 📂 Dataset

- **Size:** ~150,000 ride booking records with 10+ features
- **Region:** Delhi NCR (locations such as Khandsa, Saket, Barakhamba Road, AIIMS)
- **Granularity:** One row per booking request
- **Key fields:** Booking ID · booking status · vehicle type · customer ID · pickup and drop location · ride distance · booking value · payment method · customer and driver ratings · cancellation reason · date and time

| Field group | Used for |
|---|---|
| Booking status | Completed / cancelled / incomplete splits, lost bookings |
| Booking value, payment method | Revenue analysis |
| Vehicle type | Fleet comparison |
| Customer ID | Segmentation (first-time / returning / regular) |
| Locations, date and time | Demand heatmap, top areas |
| Ratings, cancellation reason | Service quality and churn drivers |

> This is a sample dataset used for learning and portfolio purposes. It does not represent Uber's official data.

---

## 🗂 Repository Structure

```
Uber-Power-BI-Analytics/
├── Uber.pbix                             # Power BI report file
├── README.md
├── LICENSE
├── assets/
│   └── screenshots/                      # Page screenshots used in this README
│       ├── home.png
│       ├── overview.png
│       ├── vehicle.png
│       ├── revenue.png
│       ├── customer.png
│       └── location.png
└── docs/
    ├── DAX_MEASURES.md                     # All 24 DAX measures explained
    ├── DATA_MODEL.md                       # Data model + data dictionary
    ├── DASHBOARD_IMPROVEMENTS.md           # Report polish checklist
    ├── Uber_Dashboard_Insight_Report.docx  # Page-by-page business requirements
    └── Uber_Dashboard_Presentation.pptx    # Slide deck summary
```

---

## ▶️ How to Use

**Option 1: In the browser (no install)**
Open the [live dashboard](https://app.fabric.microsoft.com/view?r=eyJrIjoiMWM3NDhiOWItNWZhNi00ODc2LTg1MjQtYmM2Y2Y5ODM1MTJkIiwidCI6ImY5YTQzODQwLWY3OGUtNDE3Yy05ZDgwLTg5NTJhMmJhN2Y0YiJ9) and use the sidebar icons to switch pages.

**Option 2: In Power BI Desktop**
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Clone this repo or download `Uber.pbix`.
3. Open `Uber.pbix`.
4. Navigate with the sidebar buttons. Click a vehicle image to filter by vehicle type, and use the **Month / Quarter** buttons to change the trend view.

---

## 🧠 Skills Demonstrated

- **Business analysis:** turning stakeholder questions into KPIs and page requirements
- **Data preparation:** cleaning and feature creation in Power Query
- **Data modelling:** relationships that support cross-page filtering
- **DAX:** ratio KPIs, time intelligence (MoM), contribution %, lost-revenue estimation
- **Data storytelling:** insights paired with actionable recommendations
- **Dashboard UX:** consistent layout, navigation, toggles and visual hierarchy

---

## 🚀 Future Enhancements

- [x] Document all DAX measures and the data model ([DAX](docs/DAX_MEASURES.md) · [Model](docs/DATA_MODEL.md))
- [ ] Apply the [dashboard polish checklist](docs/DASHBOARD_IMPROVEMENTS.md) and add a demo GIF
- [ ] Demand forecasting by area and time slot
- [ ] Customer churn prediction for one-time riders
- [ ] Driver-level performance and cancellation analysis
- [ ] Automated scheduled refresh with live data

---

## 👤 Author

**Ayush**
Master's student in Data Science & Artificial Intelligence, skilled in Python, SQL, Power BI and Tableau. I turn raw data into actionable business insights. Currently seeking a **Data Analyst internship**.

[![GitHub](https://img.shields.io/badge/GitHub-theayushgodara-181717?style=flat&logo=github)](https://github.com/theayushgodara)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/ayush-godara-b62178233/)

⭐ If you found this project useful, consider giving it a star!

---

<sub>Disclaimer: This is an independent portfolio project built on a sample dataset. It is not affiliated with or endorsed by Uber Technologies Inc.</sub>
