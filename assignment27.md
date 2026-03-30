### (a) Data Quality Diagnosis

Based on the analyst observations, here are four distinct data quality issues identified:

| **Issue Identified**          | **Classification**                      | **Specific Treatment**                                                                                                                                                                    |
| ----------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Negative Prep Time**        | **Data Entry Error**                    | **Filter out or replace negative values with the median** `<span class="citation-113">prep_time_mins</span>`if the count is small, as negative time is physically impossible.           |
| **Zero Delivery Time**        | **Data Entry Error / Structural Issue** | **Investigate if these represent "store pickups" or system glitches; if they are errors, remove these 214 rows to avoid biasing the model.**                                              |
| Rs.**2.95 Lakh Bakery Order** | **Outlier**                             | Cap/Winsorize the value or exclude this specific record from the training set, as it is a massive deviation from the Rs.**310 median.**                                                   |
| **Null Customer Ratings**     | **Missing Value**                       | **Use a "flagging" strategy: fill nulls with 0 or a placeholder and create a boolean column** `<span class="citation-104">is_rated</span>`to capture the lack of feedback as a feature. |

---

### (b) Distribution Analysis

* **Distribution Shape:** The fact that the **Mean (18.4) > Median (14.2)** indicates a **Positively Skewed (Right-Skewed)** distribution.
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
* **Transformation:** A **Log Transformation** or **Square Root Transformation** should be applied. This compresses the long right tail and makes the distribution more "normal," which helps linear models perform better.

---

### (c) Correlation Interpretation

* **Logical Flaw:** The PM is assuming **causation** from **correlation**. While they are related (**$r=+0.74$**), eliminating delays may not eliminate *all* refunds (e.g., refunds for damaged items or missing products).
* **Actual Indication:** Correlation indicates a strong **linear relationship** where both variables tend to increase together, but it does not prove one causes the other.
* **Possible Confounders:** 1. **Rain (rain_flag):** Rain causes both slower deliveries and higher chances of food getting soggy/damaged, leading to refunds.
  2. **Order Complexity (items_count):** Larger orders take longer to deliver and have a higher mathematical probability of containing a wrong/missing item.

---

### (d) Bimodal Pattern in Tier-1 Cities

* **Operational Reasons:** The two peaks (12-14 min and 28-32 min) likely represent **Hyper-local vs. Extended zone** deliveries. The first peak is for orders very close to the hub; the second peak could represent traffic congestion or deliveries at the edge of the service radius.
* **Modeling Necessity:** If ignored, the model will predict an "average" time (e.g., 22 mins) that is actually **wrong for both groups**.
* **Modeling Mistake:** This is known as **Underfitting** or a **Modality Bias**. The model will have high residuals because it fails to account for the two distinct underlying subpopulations.

---

### (e) Business Trade-Off

* **Priority:** ZeptoFresh should prioritize **Recall**.
* **Justification:** Kavya notes that deliveries over 30 minutes significantly increase **customer churn**, which is an expensive, long-term loss. While high Recall might lead to "unnecessary rider reallocations" (Lower Precision), the cost of a wasted rider shift is much lower than the lifetime value of a lost customer.

---

### (f) Advanced Feature Engineering

| **Feature Name**        | **Formula**                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **delivery_efficiency** | `<span class="citation-89">delivery_time_mins</span>`/`<span class="citation-89">rider_distance_km</span>`                                          |
| **avg_item_prep_time**  | `<span class="citation-88">prep_time_mins</span>`/`<span class="citation-88">items_count</span>`                                                    |
| **peak_hour_flag**      | `<span class="citation-87">1</span>`if `<span class="citation-87">order_hour</span>`in (18, 19, 20, 21) else `<span class="citation-87">0</span>` |
