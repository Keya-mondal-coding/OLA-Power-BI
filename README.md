# 🚖 Ola Ride Analytics Dashboard | Power BI

> An interactive, 5-page Power BI dashboard analysing **89,653 ride bookings** and **₹30.44M in completed booking value** (Ola, July 2024) to find out *why ~38% of bookings never become completed rides*, and where revenue, vehicle mix and customer experience can be improved.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=flat)
![Domain](https://img.shields.io/badge/Domain-Ride--Hailing%20Analytics-green?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

![Overall dashboard](images/01-overall.png)

---

## 📌 Project at a glance

| Metric | Value |
|---|---|
| Reporting window | 5 Jul – 31 Jul 2024 (27 days) |
| Total bookings | **89,653** |
| Completed rides | **55,624** (62.04%) |
| Booking value (completed rides) | **₹30.44M** |
| Cancellation rate (driver + customer) | **28.07%** |
| "Driver Not Found" rate | **9.89%** |
| Avg. value per completed ride | ≈ ₹547 |
| Avg. bookings per day | ≈ 3,320 |
| Vehicle categories analysed | 7 (Prime Sedan, Prime SUV, Prime Plus, Mini, Auto, Bike, E-Bike) |

---

## 🎯 Business problem

In ride-hailing, **every booking that doesn't complete is lost revenue and a worse rider experience**. Operations and product teams need a single view that answers:

- How many bookings turn into completed rides, and where does the rest leak out?
- Who cancels more, drivers or customers, and *why*?
- Which vehicle types, payment methods and customers drive revenue?
- Is service quality (ratings) consistent across the fleet?

This dashboard turns raw booking data into those answers, with a date slicer and page navigation so a stakeholder can explore without writing a single query.

---

## 🔑 Key findings

1. **Only 62% of bookings complete.** About ₹18.7M (≈38%) of total booking value never converted into a ride.
2. **Drivers are the biggest leak.** Driver cancellations (17.85%) outnumber customer cancellations (10.22%) by roughly **1.75×**, and another 9.89% of requests end in "Driver Not Found".
3. **~71% of customer cancellations trace back to service issues**, not customer whim: the driver isn't moving toward pickup (30.1%), the driver asks the customer to cancel (25.4%), or the AC isn't working (15.1%).
4. **95% of revenue is Cash + UPI** (55% / 40%). Credit and debit cards together are under 5%.
5. **No customer-concentration risk.** The #1 customer contributes ~0.03% of revenue, so revenue is broad-based.
6. **Demand is steady**: ~3,070–3,430 bookings and ₹1.07–1.19M revenue per day, with no vehicle type dominating.
7. **Auto is a pricing outlier.** Its average trip is ~10 km vs ~25 km for every other type, yet booking value per ride is almost identical (≈ ₹545), so revenue per km is ~2.5× higher (≈ ₹54 vs ≈ ₹22).

---

## 🖥️ Dashboard walkthrough

### 1️⃣ Overall: the health check
![Overall](images/01-overall.png)

- KPI cards for total bookings and booking value, a **Booking Status Breakdown** pie, and a **Ride Volume Over Time** line chart.
- Booking status: **Success 62.04% · Canceled by Driver 17.85% · Canceled by Customer 10.22% · Driver Not Found 9.89%**.
- Daily volume stays in a tight band (low 3,072, high 3,432); the sharp drop on the final date is worth validating as a possible partial-day cut-off.

### 2️⃣ Vehicle Type: fleet performance
![Vehicle Type](images/02-vehicle-type.png)

| Vehicle | Total Booking Value | Success Booking Value | Success % ≈ | Avg. Distance (km) | Total Distance |
|---|---|---|---|---|---|
| Prime Sedan | 7.21M | 4.51M | 62.5% | 24.99 | 204K |
| Prime SUV | 6.94M | 4.26M | 61.4% | 24.87 | 196K |
| Prime Plus | 6.98M | 4.32M | 61.9% | 25.10 | 197K |
| Mini | 6.94M | 4.22M | 60.8% | 24.97 | 196K |
| Auto | 7.05M | 4.39M | 62.3% | **10.06** | **81K** |
| Bike | 6.91M | 4.33M | 62.7% | 25.08 | 199K |
| E-Bike | 7.10M | 4.39M | 61.8% | 25.16 | 201K |

- **Prime Sedan** leads in both total and successful booking value; **Mini** has the lowest completion (≈ 60.8%).
- Completion rates sit in a narrow 60.8–62.7% band, so the cancellation problem is **platform-wide, not tied to one vehicle type**.
- **Auto** is the outlier on distance (≈ 10 km, roughly 60% shorter), yet it earns about as much per ride, a pricing/data point worth investigating.

### 3️⃣ Revenue: where the money comes from
![Revenue](images/03-revenue.png)

- **Revenue by payment method:** Cash ₹16.7M · UPI ₹12.3M · Credit Card ₹1.1M · Debit Card ₹0.3M.
- **Daily revenue** is consistently ₹1.07M–₹1.19M, an average of ≈ ₹1.13M per day.
- **Top 5 customers** each contribute ₹5,986–₹8,025 (all five together ≈ 0.1% of revenue).

### 4️⃣ Cancellation: root-cause analysis
![Cancellation](images/04-cancellation.png)

- Total bookings **89.653K** → Success **55.624K** → Cancelled/unfulfilled **34.029K**; **Cancellation rate 28.07%**.
- **Why customers cancel (9.16K):** driver not moving toward pickup 30.1% · driver asked to cancel 25.41% · change of plans 19.76% · AC not working 15.06% · wrong address 9.67%.
- **Why drivers cancel (16K):** personal & car-related issues 35.47% · customer-related issue 29.51% · customer was coughing/sick 19.71% · more than permitted passengers 15.32%.

### 5️⃣ Ratings: service quality
![Ratings](images/05-ratings.png)

- Driver and customer ratings are essentially flat at **≈ 4.0 / 5** across all seven vehicle types (range 3.98–4.01).
- Ratings **do not differentiate** vehicle categories, so they can't explain the cancellation gap. Behavioural and operational data (pickup ETA, driver acceptance) would be the next lens.

---

## ❓ Business questions answered

**1. How many bookings actually turn into revenue?**
62.04% (55,624 of 89,653). The remaining 37.96% is split between driver cancellations (17.85%), customer cancellations (10.22%) and no driver found (9.89%).

**2. Who cancels more, drivers or customers?**
Drivers: 16K vs 9.16K cancellations, about 64% of all cancelled-by-party bookings.

**3. Are customers really cancelling "by choice"?**
Mostly not. Only ~29% of customer cancellations are genuinely customer-driven (change of plans 19.76%, wrong address 9.67%). About **71%** relate to the driver or vehicle: driver not moving, driver asking to cancel, or a faulty AC.

**4. Why do drivers cancel?**
The top reason is personal and car-related issues (35.47%). About **65%** of driver cancellations cite customer-side circumstances (customer-related issue, customer unwell, too many passengers).

**5. Which vehicle type performs best?**
Prime Sedan has the highest booking value (₹7.21M), successful value (₹4.51M) and distance (204K km). Bike has the best completion rate (≈ 62.7%). Mini has the weakest (≈ 60.8%). The spread is small, so no vehicle type is a clear problem.

**6. How do customers pay, and does it matter?**
Cash (≈ 55%) and UPI (≈ 40%) dominate. Cards are ≈ 4.6% combined. High cash share means more reconciliation overhead and less opportunity for prepaid or pre-authorised payments.

**7. Is revenue dependent on a handful of customers?**
No. The top customer accounts for ~0.03% of revenue; the top 5 for ~0.1%.

**8. Is demand stable over the month?**
Yes. Bookings hover around 3,300 per day and daily revenue stays within ₹1.07–1.19M, with small recurring dips (e.g. 3,223 / 3,242 / 3,237 / 3,246) and a peak of 3,432 in late July.

**9. Does service quality differ by vehicle type?**
No. All seven categories rate ≈ 4.0 from both drivers and customers.

---

## 💡 Recommendations

| Priority | Recommendation | Evidence |
|---|---|---|
| 🔴 High | Reduce **driver-side cancellations** with acceptance-quality scoring, cancellation penalties/incentives, and vehicle-readiness checks | Largest single leak: 17.85% of bookings |
| 🔴 High | Improve the **pickup experience** with live ETA tracking and auto-reassign when a driver stalls | 55% of customer cancellations: driver not moving / asks to cancel |
| 🟠 Medium | Tackle **supply gaps** through demand-based incentives where "Driver Not Found" spikes | 9.89% of requests unfulfilled |
| 🟠 Medium | Run **vehicle quality audits** (AC and cabin checks) | AC not working = 15.06% of customer cancellations |
| 🟡 Low | Encourage **digital payments** (UPI cashback, saved cards) | Cash is ~55% of revenue |
| 🟡 Low | **Validate Auto pricing** against distance | ≈ ₹54/km vs ≈ ₹22/km for other types |

---

## 📐 Metric definitions & notes

- **Cancellation rate (28.07%)** = (Canceled by Driver + Canceled by Customer) ÷ Total bookings = 17.85% + 10.22%. **Driver Not Found (9.89%)** is tracked separately as a supply-side failure; adding it gives the full **37.96%** of bookings that did not complete (34,029 bookings).
- **Booking value (₹30.44M)** reconciles with the sum of *Success Booking Value* across vehicle types (₹30.42M, rounding) and with total revenue by payment method (₹30.4M), so it represents the value of **completed rides**. The *Total Booking Value* column on the Vehicle Type page includes all bookings (≈ ₹49.1M).
- Figures marked **≈** are derived from the dashboard's displayed values and are subject to rounding.
- Currency is shown in ₹ (INR).

---

## 🛠️ Tech stack & skills demonstrated

- **Power BI Desktop**: report design, KPI cards, slicers, pie / line / column charts, table visuals, custom icon-based navigation sidebar across 5 pages
- **DAX**: calculated measures (e.g. cancellation rate, successful booking value, revenue aggregates)
- **Data cleaning & modelling**: Power Query transformations, date handling, status and reason categorisation
- **Analytical skills**: KPI design, funnel/leakage analysis, root-cause analysis, segmentation (vehicle, payment, customer), data validation and metric reconciliation
- **Communication**: turning raw data into prioritised, evidence-backed business recommendations

---

## 🗃️ Data fields used

`Date` · `Booking Status` · `Vehicle Type` · `Booking Value` · `Ride Distance` · `Payment Method` · `Customer ID` · `Customer Cancellation Reason` · `Driver Cancellation Reason` · `Driver Rating` · `Customer Rating`

> **Dataset source:** _add link here (e.g. Kaggle / company data) and a note on whether it is real or synthetic._

---

## ▶️ How to explore

1. Download **`Ola_Dashboard.pbix`** from this repo (add your file name).
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the **Date slicer** (top right of each page) and the **left sidebar** to navigate: *Overall → Vehicle Type → Revenue → Cancellation → Ratings*.

---

## 🚀 Possible next steps

- Add **hour-of-day / pickup-location** analysis to find where and when "Driver Not Found" peaks
- **Drill-through** from cancellation reason to vehicle type and payment method
- Add **forecasting** for daily bookings and revenue
- Publish to **Power BI Service** with scheduled refresh

---

## 👤 Author

**[Your Name]** · [LinkedIn](https://www.linkedin.com/in/your-handle) · [GitHub](https://github.com/your-username) · [Email](mailto:you@example.com)

⭐ If you found this project useful, consider starring the repo!
