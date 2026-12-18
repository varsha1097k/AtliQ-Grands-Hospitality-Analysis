# AtliQ Grands – Hospitality Analytics Dashboard

An end-to-end Power BI dashboard for **AtliQ Grands**, a hotel chain with 25 properties across **Delhi, Mumbai, Bangalore and Hyderabad**. Built as part of the Codebasics data analytics course to help the revenue management team track performance and identify revenue recovery opportunities.

**Tools:** Excel · Power Query · Data Modelling · DAX · Power BI

---

## Business Problem

AtliQ Grands was losing market share and revenue to competitors in the luxury and business hotel segments. Management needed one dashboard that answers:

- How are revenue, occupancy and ratings performing, and how do they compare with the previous month?
- Which cities, properties and booking platforms perform best and worst?
- How do weekdays and weekends differ?
- How much revenue is lost to cancellations and no-shows?

## Dashboard Preview
![Dashboard page 1](dashboard%20-%201.png)

![Dashboard page 2](dashboard%20-%202.png)

![Dashboard page 3](dashboard%20-%203.png)

![Dashboard page 4](dashboard%20-%204.png)

## Dataset

Five tables covering **1 May 2022 to 31 July 2022**:

| Table | Description |
|---|---|
| `fact_bookings` | 134,590 individual bookings: platform, status, ratings, revenue generated and realized |
| `fact_aggregated_bookings` | Daily capacity and successful bookings by property and room category |
| `dim_hotels` | 25 properties with category (Luxury / Business) and city |
| `dim_rooms` | Room classes |
| `dim_date` | Date table with month, week number and weekday/weekend type |

## Data Model

Star schema: the fact tables connect to `dim_hotels`, `dim_rooms,` and `dim_date` through one-to-many relationships. All measures are stored in a dedicated **Key Measures** table.

## Key Measures (DAX)

| Metric | Logic |
|---|---|
| Revenue | Sum of realized revenue |
| Occupancy % | Successful bookings ÷ total capacity |
| Average Rating | Average of ratings given |
| Cancellation % / No Show Rate % | Cancelled or no-show bookings ÷ total bookings |
| Realisation % | 1 − (Cancellation % + No Show Rate %) |
| ADR | Revenue ÷ total bookings |
| RevPAR | Revenue ÷ total capacity |
| DBRN / DSRN / DURN | Daily booked, sellable and utilized room nights |
| Booking % by Platform / Room Class | Share of total bookings |
| Chg % vs PM | Change versus the previous month, using `DATEADD` |
| WoW Change % | Week-over-week change for Revenue, Occupancy, ADR, RevPAR, Realisation and DSRN, using variables |

## Dashboard Features

- KPI cards for Revenue, Occupancy % and Average Rating, each with change vs previous month
- Property-level table with Revenue, Occupancy %, Average Rating and Cancellation %
- Revenue, Occupancy % and Average Rating by city
- Occupancy by day type (weekday vs weekend)
- Booking % by platform
- Weekly trend of Occupancy % and Average Rating
- Slicers for property, city, month, week, booking platform and booking status

## Key Insights

- **Revenue:** ₹1.71 billion realized across 134,590 bookings, with an ADR of about ₹12,696 and RevPAR of about ₹7,347.
- **Occupancy:** Overall occupancy was **57.9%**. Weekends reached **62.6%** against **56.0%** on weekdays.
- **Cities:** Mumbai earned the most revenue (about ₹669M, 39% of the total). Delhi had the highest occupancy (60.5%) and best rating (3.78). Bangalore had the lowest occupancy (55.8%) and lowest rating (3.41).
- **Segments:** Luxury properties generated about **62%** of revenue.
- **Revenue leakage:** **24.8%** of bookings were cancelled and **5.0%** were no-shows, so only about **70%** of bookings were realized.
- **Platforms:** "Others" brought in 40.9% of bookings, followed by MakeYourTrip (20.0%). Direct online and direct offline together were only about 15%.
- **Properties:** Atliq Exotica had the highest revenue. Atliq Seasons had the lowest by a wide margin.

## Recommendations

1. Reduce the 24.8% cancellation rate with flexible-rebooking offers or non-refundable discounts.
2. Run weekday offers for business travellers to lift the 56.0% weekday occupancy.
3. Investigate customer feedback in Bangalore to understand its low ratings.
4. Grow direct bookings to reduce dependence on third-party platforms.

## Files

- `Hospitality Domain - Project.pbix`: the Power BI report (open with Power BI Desktop)

## About Me

I'm **Varsha**, moving into data analytics from a sales background. I have completed the Codebasics Excel and Power BI courses and am building projects with Power Query, data modelling and DAX.

[LinkedIn](https://www.linkedin.com/in/varsha-5268b92a7)
