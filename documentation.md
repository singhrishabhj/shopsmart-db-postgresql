# ShopSmart DB
## PostgreSQL E-Commerce Database Design and Testing Project

**Author:** Rishabh Singh  
**Database:** PostgreSQL  
**Tools:** PostgreSQL, pgAdmin, SQL, Git and GitHub  
**Project Focus:** Database Design | SQL | Database Testing | QA Fundamentals

---

# 1. Introduction

ShopSmart DB is a database project developed while learning SQL and relational database concepts. The project simulates the database layer of a basic e-commerce application, where customers can purchase products and the system maintains information about users, products, orders, and purchased items.

The main purpose was to understand how a database is designed, how different tables are connected, and how information can be retrieved and validated using SQL.

Along with database design, I explored the QA side of database development. This included checking whether the database accepts valid information, rejects invalid records, maintains relationships between tables, and returns correct results for business queries.

The project helped me connect SQL concepts with practical application scenarios instead of learning individual commands in isolation.

## 1.1 Project Objectives

The objectives of this project were to:

- Design a relational database for a basic e-commerce application.
- Create tables with appropriate data types and constraints.
- Establish relationships using primary and foreign keys.
- Insert and manage sample customer, product, and order records.
- Write SQL queries to retrieve business-related information.
- Use joins and aggregate functions to generate reports.
- Write validation queries to identify possible data inconsistencies.
- Understand positive, negative, and boundary-value database testing.
- Explore indexing and query execution plans in PostgreSQL.

---

# 2. Application Scenario

Consider an online shopping application where customers can browse products and place orders.

The application needs to store information about its customers, the products available for purchase, and the orders placed by those customers.

For example, when a customer purchases a smartphone, the database needs to maintain:

- Customer information.
- Product information.
- Order details.
- Quantity purchased.
- Price at the time of purchase.
- Current order status.

The database should also support common business questions, such as:

- Which customer placed a particular order?
- Which products are included in an order?
- How much revenue was generated from shipped and delivered orders?
- Which products have sold the most?
- Which customers have not placed any orders?
- Does the stored order amount match the calculated amount?

These requirements were used as the basis for designing the database and writing the SQL queries.

---

# 3. Database Architecture

The database contains four main tables:

| Table | Purpose |
|---|---|
| users | Stores customer information |
| products | Stores product details and inventory |
| orders | Stores customer order information |
| order_items | Stores individual products included in orders |

The `order_items` table connects orders and products. It also stores the quantity and purchase-time price for each item.

## 3.1 Database Relationship Overview

The main relationships are:

- One user can place multiple orders.
- Each order belongs to one user.
- One order can contain multiple order items.
- Each order item refers to one product.
- One product can appear in multiple order items.

The overall relationship is:

`users → orders → order_items ← products`

This represents a one-to-many relationship between users and orders, and a many-to-many relationship between orders and products through the order_items table.

## 3.2 Users Table

The `users` table stores customer information.

| Column | Data type | Purpose |
|---|---|---|
| user_id | SERIAL | Unique customer identifier |
| name | VARCHAR(100) | Customer name |
| email | VARCHAR(150) | Customer email |
| phone | VARCHAR(15) | Contact number |
| created_at | TIMESTAMP | Record creation time |

Important rules:

- `user_id` is the primary key.
- Name and email are mandatory.
- Email must be unique.
- The name cannot contain only blank spaces.
- The email has a basic format check.

The unique constraint on email prevents two users from registering with the same email address.

## 3.3 Products Table

The `products` table stores information about the available products.

| Column | Data type | Purpose |
|---|---|---|
| product_id | SERIAL | Unique product identifier |
| name | VARCHAR(150) | Product name |
| description | TEXT | Product description |
| price | NUMERIC(10,2) | Product price |
| stock_quantity | INTEGER | Available stock |
| category | VARCHAR(100) | Product category |
| created_at | TIMESTAMP | Record creation time |

Important rules:

- Product name cannot be blank.
- Price must be greater than zero.
- Stock quantity cannot be negative.

These checks help prevent invalid product information from being stored.

## 3.4 Orders Table

The `orders` table stores order-level information.

| Column | Data type | Purpose |
|---|---|---|
| order_id | SERIAL | Unique order identifier |
| user_id | INTEGER | Customer reference |
| order_date | TIMESTAMP | Order date and time |
| status | VARCHAR(20) | Current order status |
| total_amount | NUMERIC(12,2) | Stored order amount |

The `user_id` column references `users.user_id`.

The permitted order statuses are:

- PENDING
- SHIPPED
- DELIVERED
- CANCELLED

The `valid_status` check constraint prevents unsupported status values from being inserted.

## 3.5 Order Items Table

The `order_items` table stores the individual products included in an order.

| Column | Data type | Purpose |
|---|---|---|
| order_item_id | SERIAL | Unique order-item identifier |
| order_id | INTEGER | Related order |
| product_id | INTEGER | Related product |
| quantity | INTEGER | Number of units purchased |
| price_at_purchase | NUMERIC(10,2) | Price when the order was placed |

One important design decision is storing `price_at_purchase` separately from the current product price.

A product's price can change over time. Historical order information should continue to reflect the amount paid when the purchase happened, rather than the product's latest price.

---

# 4. Database Constraints and Data Integrity

Database constraints are rules applied to tables and columns to control what information can be stored.

They help maintain data quality at the database level.

The project uses the following constraints:

| Constraint | Purpose | Example |
|---|---|---|
| PRIMARY KEY | Uniquely identifies a record | user_id |
| FOREIGN KEY | Maintains table relationships | orders.user_id |
| NOT NULL | Requires a value | users.name |
| UNIQUE | Prevents duplicate values | users.email |
| CHECK | Enforces a condition | products.price > 0 |
| DEFAULT | Supplies a value automatically | created_at |

## 4.1 Primary Key

A primary key uniquely identifies each record in a table.

For example:

`user_id SERIAL PRIMARY KEY`

PostgreSQL generates a new sequence-based identifier when a record is inserted.

This prevents multiple users from having the same primary key.

## 4.2 Foreign Key

A foreign key establishes a relationship between two tables.

For example:

`FOREIGN KEY (user_id) REFERENCES users(user_id)`

This ensures that an order references a user who exists in the users table.

## 4.3 CHECK Constraints

The project uses several CHECK constraints.

Examples:

`CHECK (price > 0)`

Prevents zero or negative product prices.

`CHECK (stock_quantity >= 0)`

Prevents negative inventory.

`CHECK (quantity > 0)`

Prevents an order item from having zero or negative quantity.

`CHECK (status IN ('PENDING', 'SHIPPED', 'DELIVERED', 'CANCELLED'))`

Restricts order status to the supported values.

## 4.4 Referential Actions

The project uses two deletion behaviours.

**ON DELETE CASCADE**

This is used between users and orders, and between orders and order items.

When a parent record is deleted, dependent records can be deleted automatically.

This demonstrates cascading relationships. In a real e-commerce application, deleting customer or order history would require careful consideration because transaction records often need to be retained.

**ON DELETE RESTRICT**

This is used between products and order items.

A product cannot be deleted while an order item still references it.

This helps preserve historical order information.

---

# 5. Sample Data

The project includes sample records for testing and practising SQL queries.

The current sample dataset contains:

- Four users.
- Four products.
- Three orders.
- Three order items.

The sample records allow us to practise retrieving information across multiple tables.

For example, the first order belongs to the first user and contains the first product.

The data is intentionally small and is suitable for learning and demonstrating SQL concepts. It is not intended to represent a large production dataset.

---

# 6. Business SQL Queries

The project contains SQL queries that simulate common reporting requirements in an e-commerce application.

## 6.1 Retrieve Complete Order Details

**Business requirement:** Display order information along with the customer's name and purchased product details.

The query joins the following tables:

- orders
- users
- order_items
- products

It uses INNER JOIN to retrieve matching records from the related tables.

**SQL concepts covered:**

- SELECT
- INNER JOIN
- Table aliases
- Column aliases

This query demonstrates how information stored across multiple relational tables can be retrieved in one result.

## 6.2 Calculate Total Revenue

**Business requirement:** Calculate revenue from shipped and delivered orders.

The query uses:

`SUM(total_amount)`

It filters records using:

`WHERE status IN ('SHIPPED', 'DELIVERED')`

Pending and cancelled orders are excluded from this calculation.

**SQL concepts covered:**

- SUM()
- WHERE
- IN operator
- Aggregate functions

The result provides a basic revenue figure based on the order totals stored in the database.

## 6.3 Identify Top-Selling Products

**Business requirement:** Find products based on the total quantity sold.

The query joins `order_items` with `products`, groups the records by product name, and calculates the total quantity using `SUM(quantity)`.

The result is sorted in descending order.

**SQL concepts covered:**

- JOIN
- SUM()
- GROUP BY
- ORDER BY
- DESC

For a more accurate business report, the calculation should also define which order statuses count as completed sales.

## 6.4 Find Users Who Never Placed an Order

**Business requirement:** Identify customers who do not have any order records.

The query uses LEFT JOIN between users and orders.

It then checks:

`WHERE o.order_id IS NULL`

A LEFT JOIN retains records from the left table even when there is no matching record in the right table.

This makes it useful for identifying customers without orders.

## 6.5 Calculate Monthly Revenue

**Business requirement:** Display revenue grouped by month.

The query uses:

`DATE_TRUNC('month', order_date)`

This groups timestamps into monthly periods.

It then uses SUM() to calculate revenue for each month.

**SQL concepts covered:**

- DATE_TRUNC()
- SUM()
- GROUP BY
- ORDER BY

This query demonstrates how PostgreSQL can be used to prepare basic time-based business reports.

---

# 7. Database Testing – QA Perspective

While working on this project, I also explored how database testing can be performed from a Quality Assurance perspective.

In an application, testing should not stop at checking whether the correct information is displayed on the screen. The data stored in the database should also be accurate, consistent, and properly connected.

For example, when a customer places an order, the database should maintain the correct customer reference, product reference, quantity, purchase price, and order amount.

If any of these values are incorrect, it can affect order history, revenue reports, inventory information, and other application functionality.

The database testing section focuses on validating these conditions directly through SQL.

## 7.1 Database Testing Scope

The following testing areas are relevant to this project:

| Testing area | What is being checked |
|---|---|
| Data integrity testing | Whether records satisfy database rules |
| Primary key testing | Whether duplicate primary keys are rejected |
| Foreign key testing | Whether invalid references are rejected |
| NOT NULL testing | Whether mandatory fields reject missing values |
| UNIQUE testing | Whether duplicate values are prevented |
| CHECK constraint testing | Whether invalid values are rejected |
| Referential integrity testing | Whether relationships remain consistent |
| Business rule testing | Whether stored values match business calculations |
| Boundary value testing | Whether minimum and maximum conditions behave correctly |
| Data validation | Whether incorrect or unexpected records can be identified |

## 7.2 Database Test Scenarios

The following test cases describe the expected behaviour of the database.

| Test ID | Scenario | Expected result |
|---|---|---|
| DB_001 | Insert a user with valid details | Record should be inserted |
| DB_002 | Insert a user without a name | Insert should fail |
| DB_003 | Insert a user with an existing email | Insert should fail |
| DB_004 | Insert a product with a negative price | Insert should fail |
| DB_005 | Insert a product with negative stock | Insert should fail |
| DB_006 | Insert an order for a non-existing user | Insert should fail |
| DB_007 | Insert an order with an invalid status | Insert should fail |
| DB_008 | Insert an order item with zero quantity | Insert should fail |
| DB_009 | Insert an order item with a non-existing product | Insert should fail |
| DB_010 | Delete a product referenced by an order item | Delete should be restricted |
| DB_011 | Compare stored order total with calculated total | Values should match |
| DB_012 | Find customers without orders | Only matching customers should be returned |

These test cases are designed around the existing schema and its constraints. They are proposed test scenarios until execution results have been recorded.

## 7.3 Positive Testing

Positive testing checks whether the database accepts valid information.

Example: Insert a customer with a valid name, unique email address, and phone number.

```sql
INSERT INTO users (name, email, phone)
VALUES (
    'Test Customer',
    'test.customer@example.com',
    '9876501234'
);
```

**Expected result:** The record should be inserted successfully and PostgreSQL should generate a new user ID.

This test verifies that valid customer information can be stored.

## 7.4 Negative Testing

Negative testing checks whether the database rejects invalid information.

### Test Case DB_003 – Duplicate Email

```sql
INSERT INTO users (name, email, phone)
VALUES (
    'Customer Two',
    'rishabh@email.com',
    '9876501111'
);
```

**Expected result:** The insert should fail because the email address already exists in the sample data.

**Validation rule:** The UNIQUE constraint on `users.email` should prevent the duplicate record.

### Test Case DB_004 – Negative Product Price

```sql
INSERT INTO products
(name, description, price, stock_quantity, category)
VALUES
('Test Product', 'Negative price test', -100, 10, 'Testing');
```

**Expected result:** The insert should fail because product price must be greater than zero.

**Validation rule:** The `price_positive` CHECK constraint should reject the record.

### Test Case DB_005 – Negative Stock Quantity

```sql
INSERT INTO products
(name, description, price, stock_quantity, category)
VALUES
('Stock Test Product', 'Inventory validation', 500, -5, 'Testing');
```

**Expected result:** The insert should fail because stock quantity cannot be negative.

**Validation rule:** The `stock_non_negative` CHECK constraint should reject the record.

### Test Case DB_006 – Invalid User Reference

```sql
INSERT INTO orders (user_id, status, total_amount)
VALUES (9999, 'PENDING', 1500);
```

**Expected result:** The insert should fail if user ID 9999 does not exist.

**Validation rule:** The foreign key on `orders.user_id` should reject the invalid reference.

### Test Case DB_007 – Invalid Order Status

```sql
INSERT INTO orders (user_id, status, total_amount)
VALUES (1, 'UNKNOWN_STATUS', 1500);
```

**Expected result:** The insert should fail because the status is not included in the allowed values.

**Validation rule:** The `valid_status` CHECK constraint should reject the record.

### Test Case DB_008 – Zero Order Quantity

```sql
INSERT INTO order_items
(order_id, product_id, quantity, price_at_purchase)
VALUES (1, 1, 0, 79999);
```

**Expected result:** The insert should fail because the quantity must be greater than zero.

**Validation rule:** The `quantity_positive` CHECK constraint should reject the record.

## 7.5 Referential Integrity Testing

Referential integrity testing verifies that relationships between tables remain valid.

For example:

- An order should not refer to a customer who does not exist.
- An order item should not refer to an order that does not exist.
- An order item should not refer to a product that does not exist.

The following query checks for order items without a matching product:

```sql
SELECT oi.*
FROM order_items oi
LEFT JOIN products p
    ON oi.product_id = p.product_id
WHERE p.product_id IS NULL;
```

**Expected result:** No records should be returned.

The foreign key in the existing schema should prevent these invalid relationships during normal database operations. The query provides an additional data-audit check.

## 7.6 Business Rule Testing – Order Total Validation

One important database validation is checking whether the stored order total matches the calculated value of its order items.

The expected total is calculated using:

`Quantity × Price at Purchase`

The following query checks for mismatches:

```sql
SELECT
    o.order_id,
    o.total_amount AS stored_total,
    COALESCE(
        SUM(oi.quantity * oi.price_at_purchase),
        0
    ) AS calculated_total
FROM orders o
LEFT JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY o.order_id, o.total_amount
HAVING o.total_amount <> COALESCE(
    SUM(oi.quantity * oi.price_at_purchase),
    0
);
```

**Expected result:** No records should be returned when every order total is correct.

The LEFT JOIN is important because it also includes orders that do not have any order items. COALESCE treats the missing item total as zero for this comparison.

This check can help identify incorrect order calculations or inconsistent updates.

## 7.7 Boundary Value Testing

Boundary value testing checks how the database behaves at the limits of permitted values.

| Field | Test value | Expected result |
|---|---:|---|
| Product price | 0 | Rejected |
| Product price | 0.01 | Accepted |
| Stock quantity | 0 | Accepted |
| Stock quantity | -1 | Rejected |
| Order quantity | 0 | Rejected |
| Order quantity | 1 | Accepted |
| Order total | 0 | Accepted |
| Order total | -1 | Rejected |

These values are based on the CHECK constraints in the current schema.

The test should be executed against the database to confirm that the actual behaviour matches the expected result.

## 7.8 Testing Delete Behaviour

The project uses both CASCADE and RESTRICT rules.

These should also be tested because they affect how records behave when parent records are deleted.

**Scenario 1: Delete a product that is referenced by an order item.**

Expected result: PostgreSQL should reject the deletion because the product relationship uses ON DELETE RESTRICT.

**Scenario 2: Delete an order that contains order items.**

Expected result: The related order items should be deleted because the relationship uses ON DELETE CASCADE.

These tests help verify whether the database follows the intended relationship rules.

## 7.9 Test Execution and Defect Reporting

Each test should be executed against the PostgreSQL database.

The actual result should then be compared with the expected result.

A test execution report can use the following format:

| Test ID | Expected result | Actual result | Status |
|---|---|---|---|
| DB_001 | Record inserted | Not executed | Not Run |
| DB_002 | Insert rejected | Not executed | Not Run |
| DB_003 | Insert rejected | Not executed | Not Run |
| DB_004 | Insert rejected | Not executed | Not Run |
| DB_005 | Insert rejected | Not executed | Not Run |
| DB_006 | Insert rejected | Not executed | Not Run |
| DB_007 | Insert rejected | Not executed | Not Run |
| DB_008 | Insert rejected | Not executed | Not Run |

The status should be updated only after the test has actually been executed.

If the actual result does not match the expected result, the issue should be documented with:

- Test case ID.
- SQL query or operation performed.
- Expected result.
- Actual result.
- Error message or incorrect database output.
- Relevant table and record details.

This provides a clear record of what was tested and makes investigation easier.

---

# 8. Indexing and Performance Analysis

The project includes a separate SQL script for creating indexes.

An index is a database structure that can help PostgreSQL find records without scanning every row in a table.

The existing indexing script includes the following columns:

| Table | Column | Intended use |
|---|---|---|
| users | email | Customer lookup |
| orders | user_id | Fetching orders for a customer |
| order_items | order_id | Retrieving items for an order |
| order_items | product_id | Product-related queries |
| products | category | Category filtering |

One detail worth noting is that the UNIQUE constraint on `users.email` already creates a unique index in PostgreSQL. A separate index on the same column is therefore redundant in the current implementation.

## 8.1 EXPLAIN ANALYZE

PostgreSQL provides `EXPLAIN ANALYZE` to execute a query and display its execution plan with actual execution information.

It can help us understand:

- Whether PostgreSQL uses a sequential scan or index scan.
- How tables are joined.
- How much time different execution steps take.
- Whether an index is useful for a particular query.

Adding an index does not automatically make every query faster. PostgreSQL selects an execution plan based on factors such as table size, available statistics, and query conditions.

Since the current dataset is small, performance comparisons should be treated as learning exercises rather than evidence of production-scale performance.

---

# 9. Project Limitations and Improvement Opportunities

ShopSmart DB is a learning-oriented database simulation. It covers important SQL and database-testing concepts, but some areas can be strengthened.

## 9.1 Automatic Order Total Calculation

The current database stores `total_amount` in the orders table.

However, there is no automatic mechanism ensuring that the stored amount always matches the sum of the associated order items.

A future improvement could introduce a controlled transaction or database-side mechanism to maintain this value.

## 9.2 Inventory Management

The products table stores the available stock quantity, but the current project does not implement a complete inventory workflow.

A future version could include stock deduction when an order is placed and stock restoration when an order is cancelled.

## 9.3 Transaction Testing

The project can be extended to demonstrate transactions using COMMIT and ROLLBACK.

This would help verify that related database operations are completed consistently or rolled back when an operation fails.

## 9.4 Automated Database Testing

The current QA validation queries are standalone SQL statements.

They can be extended into a more structured test suite with repeatable test data, expected results, and execution records.

## 9.5 Sample Data Improvements

The current sample data is intentionally small.

More varied records could be added to cover:

- Multiple products in a single order.
- Different order statuses.
- Customers with no orders.
- Products with zero stock.
- Orders with multiple quantities.

## 9.6 Performance Evidence

The indexing script defines indexes, but actual before-and-after performance measurements have not yet been documented.

Future work should compare execution plans and measured query times before making performance claims.

---

# 10. Project Setup and Execution

The project can be executed using PostgreSQL and a SQL client such as pgAdmin.

## Step 1: Create the database

```sql
CREATE DATABASE shopsmart_db;
```

## Step 2: Create the tables

Execute:

`schema/create_tables.sql`

This creates the four main tables.

## Step 3: Insert sample data

Execute:

`data/sample_data.sql`

This inserts the sample users, products, orders, and order items.

## Step 4: Run business queries

Execute the queries from:

`queries/business_queries.sql`

Review the results of each reporting query.

## Step 5: Run QA validation queries

Execute:

`queries/qa_validation_queries.sql`

Review the output and understand what each query checks.

## Step 6: Explore indexing

Execute:

`performance/indexes.sql`

Then use EXPLAIN ANALYZE on selected queries to inspect their execution plans.

**Execution note:** The sample data and index scripts are not designed to be blindly executed repeatedly. Existing records and indexes can cause duplicate or already-exists errors. These scripts can be improved in a later revision to support repeatable execution.

---

# 11. Learning Outcomes

Working on ShopSmart DB provided practical exposure to several SQL and database concepts.

The main areas covered were:

- Creating relational tables and selecting suitable data types.
- Using primary keys and foreign keys.
- Applying NOT NULL, UNIQUE, CHECK, and DEFAULT constraints.
- Understanding one-to-many and many-to-many relationships.
- Writing SQL queries using INNER JOIN and LEFT JOIN.
- Using aggregate functions such as SUM() and COUNT().
- Applying GROUP BY and HAVING.
- Working with PostgreSQL date functions.
- Writing data validation and audit queries.
- Understanding positive, negative, and boundary-value testing.
- Exploring database indexes.
- Understanding query execution plans using EXPLAIN ANALYZE.

The QA portion also helped me understand that database testing is not limited to checking whether a record exists. It involves checking whether the data is correct, whether relationships are maintained, and whether database rules behave as expected.

---

# 12. Conclusion

ShopSmart DB was developed as a practical SQL learning project to understand how the database layer of an e-commerce application can be designed and tested.

It covers relational database design, data integrity, business reporting, SQL-based validation, and introductory performance analysis.

The project also introduces a QA perspective by using SQL to check data consistency, validate business rules, and test how the database handles valid and invalid information.

The next step is to strengthen the existing implementation, execute the proposed database test cases, and add more structured testing examples.

The aim is to develop the project into a stronger database testing portfolio that demonstrates not only SQL knowledge, but also an understanding of how a QA engineer approaches data quality and database reliability.

---

## Project Repository

https://github.com/singhrishabhj/shopsmart-db-postgresql

**Author:** Rishabh Singh
