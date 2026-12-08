# Olist--E-Comm---Analysis
SQL (PostgreSQL) and Power BI analysis of Olist Brazilian e-commerce dataset.




# Main question :
# Why do so few Olist customers buy a second time, and what could the company do about it?


# Sub-questions
1.  What percentage of customers reorder? Customers are counted by customer_unique_id, not customer_id.
2.  How do repeat and one-time buyers differ in product category, order value and region?
3.  Does a bad first experience (late delivery or a low review score) make a second purchase less likely?



# Tools
• PostgreSQL for the analysis
• Power BI for the dashboard
• GitHub README to document progress








# Progress so far
All numbers use delivered orders only.

Step 1: Repeat rate
• Counted customers by customer_unique_id.
• Found 93,358 customers in total: 2,801 repeat (about 3%) and 90,557 one-time.
• Built the customer_labels CTE. It joins orders to customers on customer_id, groups by customer_unique_id, and labels each customer repeat if they have more than one order, otherwise one_time.
• Checked the label counts against the earlier numbers: 2,801 + 90,557 = 93,358, so no customer was lost or counted twice.

Step 2: Category comparison (repeat vs one-time buyers)
• Added two more CTEs on top of customer_labels: label_totals (total items per group) and category_counts (items per label and product category).
• Total items bought: 7,213 for repeat buyers and 102,984 for one-time buyers.
• Calculated pct_of_group, each category's share of its own group's items, so the two groups of very different size can be compared fairly.
• Finding: cama_mesa_banho is 14.88% of repeat buyers' items vs 9.59% of one-time buyers' items. Its share is higher among repeat buyers.
• Other top categories seen in both groups: moveis_decoracao, esporte_lazer, utilidades_domesticas, informatica_acessorios, beleza_saude and telefonia.

### Step 3: Order value (repeat vs one-time buyers)

- Built an `order_values` CTE that sums `price` per `order_id`, then joined it to `orders`, `customers` and `customer_labels` to get the average order value for each group.
- One-time buyers: 90,557 orders, average order value 137.96.
- Repeat buyers: 5,921 orders, average order value 123.00.
- Finding: repeat buyers spend slightly less per order than one-time buyers (about 11% lower).


# Next steps    

2.  Region: compare where the two groups live.
3.  First experience: delivery delay and review score vs second purchase.
4.  Power BI dashboard.
5.  Final write-up with recommendations.
