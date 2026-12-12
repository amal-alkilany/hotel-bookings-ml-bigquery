
# Hotel Bookings Machine Learning Case Study (BigQuery ML)

An end-to-end Machine Learning and SQL analytics project built in **Google BigQuery ML** using hotel booking data (`119,390` records). The project addresses three core hospitality revenue management challenges: predicting booking cancellations, estimating daily room rates (ADR), and segmenting guest profiles.

---

## Project Objectives & Key Results

1. **Cancellation Prediction (Binary Classification - Logistic Regression)**
   - **Goal:** Predict whether a booking will be canceled prior to arrival while preventing data leakage (excluding post-booking fields such as `reservation_status`, `assigned_room_type`, and `required_car_parking_spaces`).
   - **Key Findings:** Achieved **74.8% test accuracy** and high precision on *Non-Refund* bookings (1,741 / 1,748 high-certainty cancellations identified).
   - **Business Optimization:** Selected a probability threshold of **0.70**, minimizing total financial cost to **€597,600** based on asymmetric false-positive (€150) and false-negative (€400) penalties.

2. **Dynamic Room Pricing (Linear Regression)**
   - **Goal:** Predict Average Daily Rate (`adr`) on clean, valid bookings (`0 < adr < €1,000`).
   - **Key Findings:** Achieved a validation **MAE of €22.29** (R² = 0.58), outperforming simple baseline heuristics (€26.51 and €35.66).
   - **Error Diagnosis:** Identified seasonal under-prediction in August (€141.43 predicted vs. €190.71 actual) due to missing interaction terms between hotel type (Resort vs. City) and peak summer months.

3. **Guest Segmentation (Unsupervised Learning - K-Means Clustering)**
   - **Goal:** Group guests into actionable behavioral clusters (k = 4) using lead time, stay duration, party size, and booking history.
   - **Segments Identified:**
     - **Short-Stay Guests (33,176):** Target with extra-night extension offers.
     - **Business Customers (14,382):** Target with complimentary Wi-Fi and workspace perks.
     - **Early Bookers (13,870):** Target with early-bird loyalty discounts.
     - **Summer Families (11,991):** Target with family meal and kids-stay packages.

---

## Repository Contents
- `Hotel_Bookings_ML_Case_Study.pdf`: Full analytical report, SQL methodology, model evaluation screenshots, and executive memo for the Revenue Manager.
- `hotel_bookings_ml_queries.sql`: SQL scripts used for exploratory data analysis, data leakage validation, model training, evaluation, and clustering in BigQuery ML.

## Tools & Technologies
- **Google BigQuery & BigQuery ML** (SQL, Logistic Regression, Linear Regression, K-Means)

