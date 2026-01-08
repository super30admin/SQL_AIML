# SQL for ML Engineers — FAANG-Level Lab

## Goal
Train ML engineers to write efficient SQL queries, prepare datasets, and generate features for ML pipelines while understanding performance, joins, and aggregation intricacies.

## Outcome
Students can handle real-world tabular data, engineer features in SQL, and reason about query efficiency, just like FAANG ML engineers.

---

## Lab Rules (FAANG Style)

- ❌ No naive subqueries if a JOIN or window function works better  
- ✅ Always analyze time & space complexity  
- ✅ Prefer set-based operations over row-by-row processing  
- ✅ Explain **why** each query is correct  

---

## Dataset

Simulated **E-commerce Dataset** (or Kaggle sales dataset) with tables:

### customers
- `customer_id`
- `name`
- `age`

- `signup_date`
- `country`

### orders
- `order_id`
- `customer_id`
- `product_id`
- `order_date`
- `quantity`
- `price`

### products
- `product_id`
- `category`
- `price`

---

## Section 1 — Basic Queries

- Select first 10 customers  
- Count the number of customers per country  
- Find the maximum, minimum, and average age of customers  

**Interview Notes:**

- Aggregate functions are expected to be precise  
- Understanding `NULL` behavior is crucial  

---

## Section 2 — Filtering & Conditional Logic

- Orders with `quantity > 5` and `price > 100`  
- Customers who signed up after 2020  
- Use `CASE` to categorize customers by age groups  
  - Young  
  - Mid  
  - Senior  

**FAANG Tip:**

- Correct handling of edge conditions (`NULL`s, empty sets) is often probed  

---

## Section 3 — Joins (Critical for ML Features)

- Join `orders` with `customers` to get customer age per order  
- Join `orders` with `products` to get category-wise revenue  
- Multi-table JOINs:  
  - `orders` + `products` + `customers`  
  - Calculate total revenue per country  

**Interview Insights:**

- Left, right, inner, outer joins — know when each applies  
- ML pipelines often require wide joins; understand performance implications  

---

## Section 4 — Aggregation & Window Functions

- Total revenue per customer  
- Average order value per customer using `GROUP BY`  
- Rank customers by revenue using `RANK()` / `DENSE_RANK()`  
- Rolling sums / cumulative revenue using  
  - `SUM() OVER (PARTITION BY ...)`  

**FAANG Tip:**

- Window functions are widely used in production to create features efficiently without multiple joins  

---

## Section 5 — Feature Engineering for ML

Create the following features:

- `total_orders_last_30_days` per customer  
- `average_order_value_last_90_days`  
- `most_frequent_category` per customer  

**Notes:**

- These are common features for:
  - Churn prediction  
  - Recommendation systems  
  - Customer Lifetime Value (CLTV) models  

---

## Section 6 — Performance & Optimization

- Suggest indexes for `customers`, `orders`, and `products`  
- Use `EXPLAIN` to analyze query execution plans  
- Avoid correlated subqueries when joins or window functions suffice  

---

## Section 7 — Mini Case Study

### Task
Generate an ML-ready dataset with **one row per customer** containing:

- Age  
- Country  
- Total orders in last 30 days  
- Average order value  
- Most frequent product category  
- Total revenue  

---

## Submission Expectations

Students must submit:

- Clean SQL notebook or `.sql` script  
- Markdown explanations for every query  
- Justification for performance-related decisions  

---

## FAANG Evaluation Rubric

| Skill                              | Evaluated |
|------------------------------------|-----------|
| Joins mastery                      | ✅        |
| Aggregation & window functions     | ✅        |
| Feature engineering for ML         | ✅        |
| Query optimization                 | ✅        |
| Explanation clarity                | ✅        |

---

## Stretch / Optional

- Create customer-level time-series features using SQL only  
- Handle missing data efficiently in SQL  
- Compare performance between subqueries vs window functions  
