# Customer Shopping Behavior Analysis

## Project Overview
This project analyzes customer shopping behavior to uncover insights that can support data-driven business decisions. The dataset contains transaction-level information including customer demographics, purchasing behavior, product ratings, and shipping preferences.

The goal of this analysis is to identify patterns in customer spending, purchasing preferences, and engagement levels in order to provide strategic recommendations for improving revenue and customer retention.

---

## Dataset Summary
- Total Purchases: 3,900
- Total Columns: 18
- Missing Values: 37 (in the Review Rating column)

The dataset includes information such as:
- Customer demographics
- Product purchases
- Discounts used
- Shipping preferences
- Subscription status
- Customer ratings

---

## Project Workflow

### 1. Data Loading
The dataset was imported and processed using Python libraries such as pandas.

### 2. Initial Exploration
Exploratory data analysis was performed to understand the dataset structure, column types, and summary statistics.

### 3. Missing Data Handling
Missing values in the Review Rating column were handled by imputing the median value.

### 4. Feature Engineering
Additional features were created to enhance analysis, including:
- Customer age groups
- Purchase frequency indicators

### 5. Database Integration
The processed dataset was connected to PostgreSQL to enable structured querying and analysis.

---

## Key Insights

### Revenue by Gender
Analysis showed that female customers generate slightly higher total revenue than male customers. This suggests that gender-based marketing strategies may help optimize revenue.

### High-Value Discount Users
Some customers spend above-average amounts while still using discounts. These "smart shoppers" represent an opportunity for targeted premium offers.

### Top Rated Products
Products with the highest customer satisfaction include:
- Blouse
- Dress
- Shirt

These items consistently receive strong review ratings and can be prioritized in marketing campaigns.

### Shipping Preferences
Customers choosing express shipping spend more on average compared to those using standard shipping. This indicates a potential link between urgency and purchase value.

### Subscription Impact
Subscription customers demonstrate significantly higher engagement:
- Higher spending levels
- Strong repeat purchase behavior
- Significant contribution to total revenue

---

## Customer Segmentation

Customers were segmented into three groups:

- Loyal Customers (15%)  
  High-value customers with frequent purchases.

- Returning Customers (35%)  
  Regular shoppers who purchase occasionally.

- New Customers (50%)  
  First-time buyers with potential for conversion.

---

## Strategic Recommendations

### Boost Subscriptions
Promote subscription benefits to increase long-term customer engagement and revenue.

### Implement Loyalty Programs
Reward repeat purchases to improve customer retention and encourage long-term loyalty.

### Targeted Marketing
Focus marketing campaigns on high-value segments and customers who prefer express shipping.

### Product Promotion
Highlight top-rated products in marketing materials to drive higher customer satisfaction and sales.

---

## Tools and Technologies Used
- Python
- Pandas
- PostgreSQL
- Data Analysis Techniques
- Data Visualization

---

## Conclusion
This project demonstrates how customer transaction data can be leveraged to generate meaningful insights. By analyzing purchasing patterns, customer preferences, and behavioral segments, businesses can implement strategies that improve revenue generation and customer retention.

---

## Author
Mokshit Reddy
