# 🎨 Dashboard Polish Checklist (Phase 3)

Fixes to make in **Power BI Desktop** (`Uber.pbix`), roughly 1–2 hours of work in total. Tick each box as you go, then republish and retake the screenshots.

← [Back to README](../README.md)

---

## 1. Fix typos in visuals (≈10 min)

| Page | Where | Current | Change to |
|---|---|---|---|
| Overview | Line chart title | Bookings by Months & **Quaters** | Bookings by Month & Quarter |
| Overview | Column chart title | Revenue by Months & **Quaters** | Revenue by Month & Quarter |
| Revenue | Area chart title | Monthly & **Quaterly** Revenue | Monthly & Quarterly Revenue |
| Customer | Area chart title | Monthly & **Quaterly** Customer | Monthly & Quarterly Customers |
| Location | Area chart title | Monthly & **Quaterly** Distance | Monthly & Quarterly Distance |
| All pages | Toggle button | **Quater** | Quarter |
| All pages | KPI card labels | Lost_Bookings, Total_Distance, Average_Distance | Lost Bookings, Total Distance, Avg Distance (km) |
| Vehicle | Table headers | Ve_Type, Contri %, Customer_Count | Vehicle, Revenue Share %, Customers |

**How:** select the visual, open **Format → General → Title** and edit the text. For field labels, right-click the field in the **Build** pane, choose **Rename for this visual**, and type the new name.

- [ ] Titles fixed
- [ ] Button text fixed
- [ ] KPI and table labels cleaned up

## 2. Clean up the model (≈10 min)

- [ ] Rename table `Calender` to **`Calendar`**
- [ ] Rename table `measuress` to **`_Measures`** (the underscore keeps it at the top of the Data pane)
- [ ] Delete the `Test` table *if* no measure references it. No visual uses it. Check by right-clicking it and choosing **View dependencies**, or search the measures for "Test".
- [ ] Add a **description** to each measure (Model view → select measure → Properties → Description). These show up as tooltips for anyone exploring the model.
- [ ] Hide key and helper columns that viewers don't need (IDs, sort columns) so the field list stays tidy.

## 3. Make visuals easier to read (≈20 min)

- [ ] **Donut charts (Overview, Location):** turn on **Detail labels** showing the percentage. Right now the Completed / Cancelled / Incomplete donuts have no numbers.
- [ ] **Customer page:** widen the "Customer Cancellation" card so the label isn't cut off.
- [ ] **Location heatmap:** set the number format to `#,0.0,,"M"` (or display units = Millions) so cells read like "2.1M" instead of "2113232", and add a subtitle naming the metric shown.
- [ ] **MoM Revenue % card:** format it as a percentage (it currently shows `0.09`) and add a ▲ or ▼ conditional colour.
- [ ] **Revenue per KM / Avg Revenue per Booking:** add a ₹ prefix.
- [ ] Add a small **"Data period: Jan–Dec"** text box (or a "Last refreshed" card) to the header.

## 4. Add helpful context (≈15 min)

- [ ] **KPI tooltips:** for each KPI card, go to **Format → General → Tooltips** and add the plain-English definition from [DAX_MEASURES.md](DAX_MEASURES.md). Example: *"Lost Bookings: requests that were cancelled or left incomplete."*
- [ ] **Info button (ⓘ) per page:** add a button with a tooltip that explains how to read the page.
- [ ] **Insight text box:** add one sentence per page that states the key takeaway. Example for Revenue: *"₹19.8M lost to rides that never completed, which is ~38% of earned revenue."*
- [ ] **Reset filters button:** add a bookmark that clears all slicers, so viewers can easily get back to the default view.

## 5. Retake screenshots & record a demo (≈20 min)

- [ ] **Clear all filters first.** The current screenshots show the vehicle panel set to **Auto**.
- [ ] Export each page at full resolution: **File → Export → Export to PDF**, then crop, or use the **Snipping Tool** at 1920 px wide.
- [ ] Save over the existing files in `assets/screenshots/` with the **same names** (`home.png`, `overview.png`, `vehicle.png`, `revenue.png`, `customer.png`, `location.png`). The README will update automatically.
- [ ] Screenshot **Model view** and save it as `assets/screenshots/data-model.png`.
- [ ] Record a 20–30 second GIF of yourself clicking through the pages with [ScreenToGif](https://www.screentogif.com/) (free). Keep it under 10 MB and save it as `assets/demo.gif`.

## 6. Republish (≈5 min)

- [ ] **File → Publish** to your workspace, so the live Fabric link shows the updated version.
- [ ] Check that the public "Publish to web" link still works.
- [ ] Commit the updated `Uber.pbix` and images.

---

### After you finish

- Embed `demo.gif` at the top of the README and `data-model.png` in [DATA_MODEL.md](DATA_MODEL.md)
- Paste the exported DAX formulas into [DAX_MEASURES.md](DAX_MEASURES.md)
- Update any README numbers that changed
