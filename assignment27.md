### (a) Data Quality Diagnosis

Here are four data quality issues I found:

| **Issue**          | **Type**                      | **Fix**                                                                                                                                                                    |
| ------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Negative Prep Time**        | **Data Entry Error**                    | Filter out negative values or replace with median `prep_time_mins` if there aren't many, since negative time doesn't make sense.           |
| **Zero Delivery Time**        | **Data Entry Error / System Issue** | Check if these are store pickups or system glitches; if they're errors, remove these 214 rows so they don't bias the model.                                              |
| Rs.**2.95 Lakh Bakery Order** | **Outlier**                             | Cap this value or exclude it from training since it's way off from the Rs.**310** median.                                                   |
| **Null Customer Ratings**     | **Missing Values**                       | Fill nulls with 0 and add a boolean column `is_rated` to track missing ratings as a feature. |

---

### (b) Distribution Analysis

* **Distribution Shape:** Mean (18.4) > Median (14.2) means it's **right-skewed**.
* **ASCII Histogram:**

  ```
  Freq | *
       | ***
       | *****
       | ********* (Peak/Mode near 12-14)
       | *******
       | ****
       | **
       | *
       | *
       | *
       | * (Long Tail toward 142 mins)
       +--------------------------------------
         0  14  30  60  100+ (Minutes)
  ```
* **Transformation:** Try **log transformation** or **square root transformation**. This compresses the long tail and helps linear models work better.

---

### (c) Correlation Interpretation

* **The Problem:** The PM thinks correlation means causation. Even though they're related (r=+0.74), fixing delays won't eliminate all refunds - some are for damaged items or missing products.
* **What it Actually Means:** Correlation just shows they tend to increase together, not that one causes the other.
* **Other Factors:** 1. **Rain (rain_flag):** Rain slows down deliveries and can damage food, leading to refunds.
  2. **Order Size (items_count):** Bigger orders take longer and have more chances of errors.

---

### (d) Bimodal Pattern in Tier-1 Cities

* **Why it happens:** The two peaks (12-14 min and 28-32 min) are probably **nearby vs. far** deliveries. First peak is close to the hub, second peak might be traffic or deliveries at the edge of the service area.
* **Why it matters:** If we ignore this, the model will predict an "average" time (like 22 mins) that's wrong for both groups.
* **The Mistake:** This is **underfitting** - the model has high errors because it doesn't account for the two different groups.

---

### (e) Business Trade-Off

* **Priority:** ZeptoFresh should focus on **Recall**.
* **Why:** Kavya says deliveries over 30 minutes increase **customer churn**, which is expensive long-term. Even if high recall means wasting some rider time (lower precision), that cost is much less than losing a customer for good.

---

### (f) Advanced Feature Engineering

| **Feature**        | **Formula**                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **delivery_efficiency** | `delivery_time_mins`/`rider_distance_km`                                          |
| **avg_item_prep_time**  | `prep_time_mins`/`items_count`                                                    |
| **peak_hour_flag**      | `1` if `order_hour` in (18, 19, 20, 21) else `0` |
