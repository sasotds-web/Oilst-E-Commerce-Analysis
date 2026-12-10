Olist E-Commerce Analysis

Context
Olist is a Brazilian e-commerce marketplace. In this project I act as the
analyst who reports to management on sales, customers and operations
(~100k orders, 2016-2018).


Business questions

SALES PERFORMANCE - Commercial Analysis

1 - How has Olist's revenue evolved over time? Is the business growing?
2 - Which product categories generate the most revenue?
3 - Which Brazilian states contribute most to Olist's revenue?

CUSTOMER RETENTION - Customer Analytics

4 - What percentage of customers make repeat purchases?
5 - How long does it take customers to make another purchase?
6 - How does customer retention evolve over time after the first purchase?

DELIVERY & CUSTOMER SATISFACTION - Operational Analysis

7 - How reliably does Olist deliver orders within the estimated delivery date?
8 - How do delivery delays relate to customer review scores?
9 - Which Brazilian states expirince the worst delivery performance?

KPIs needed for each section -
1) Total Revenue, Revenue Growth Percentage and Total Orders
2) Revenue by Category, Category Revenue Share Percentage
3) Revenue by State, Geographic Revenue Share Percentage
4) Repeat Purchase Rate, One-Time Customer Rate
5) Average Days Between Purchases, Average Orders per Customer
6) Cohort Retention Rate, Monthly Customer Retention Percentage
7) On-Time Delivery Rate, Late Delivery Rate
8) Average Review Score, Review Score by Delivery Status
9) Average Delivery Delay, Late Delivery Rate by State

Conclusion Questions Per Dashboard Page

Sales: Which category or state represents the strongest growth opportunity?
Retention: Is Oilst overly dependent on acquiring new customers rather than retaining existing ones?
Operations: Should Olist prioritise improving delivery performance in particular states?

Tools

Power BI for the model and dashboard

Documentation:

PREPARATION
1 - For the Orders dataset, I've created a new columna (delivery_data_quality) which identifies the type of the row according to its documentation values. A text Column with the types ("OK", "Not delivered yet", "Missing delivery date", "Missing customer date", "Missing Carrier date", "Missing approval but delivered" and "Inconsistent row") Inconsistent row is detected when arrival dates are before the date when the order was stated, or when customer date is before delivery date.

2 - For Geolocation Dataset, I've corrected mistakes in city names. I've also changes longitude and latitude into readable quantities ready to use.

3 - Added a column to verify reviews consistency (valid_timestamp) with values ("Insustanciable" and "Verosimil").

4 - I changed name category from null to unknown when needed in products dataset. And refines mistakes in city names from Sellers dataset.

DATA PREPARATION
5 - I might have to create a new dim geolocation table that gives an average latitude and longitude per zip code to establish a 1:many relation to other tables in the schema.

6 - Ceated a validation table outside the schema to velidate the relations according to the number of lost rows.
Status

1. Preparation
[x] Identify and inspect all dataset tables
[x] Define business questions and KPI definitions
[x] Import the necessary CSV files

2. Data preparation
[x] Clean data types and missing values
[x] Remove unnecessary columns and duplicates where appropriate
[x] Document Power Query transformations

3. Data modelling
[x] Build the fact and dimension tables
[x] Create and validate relationships
[x] Create a dedicated date table

4. DAX
[ ] Create revenue, order and customer measures
[ ] Create delivery and review measures
[ ] Validate calculations against SQL

5. Dashboard
[ ] Build executive overview
[ ] Build sales and product analysis
[ ] Build customer and geographic analysis
[ ] Build logistics analysis
[ ] Add slicers and navigation

6. Publication
[ ] Write analytical findings and recommendations
[ ] Take dashboard screenshots
[ ] Write a professional README
[ ] Publish the project on GitHub