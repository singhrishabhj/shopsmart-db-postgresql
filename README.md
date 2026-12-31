# ShopSmart DB
## PostgreSQL E-Commerce Database & Testing Project

<p align="center">
  <a href="https://www.crio.do/learn/portfolio/singhrishabhj19/" target="_blank">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=25&pause=900&color=00C2FF&center=true&vCenter=true&width=650&height=65&lines=EXPLORE+MY+PORTFOLIO+%E2%86%97;VIEW+MY+WORK+AND+PROJECTS;RISHABH+SINGH" alt="Explore Rishabh Singh's portfolio" />
  </a>
</p>

<p align="center">
  <a href="https://www.crio.do/learn/portfolio/singhrishabhj19/">
    <strong>↗ Visit my Crio portfolio</strong>
  </a>
</p>

ShopSmart DB is a hands-on SQL project built while learning PostgreSQL and relational database concepts. It simulates the database layer of a basic e-commerce application, covering customers, products, orders, and the items included in each order.

The project brings together database design, SQL reporting, data integrity rules, and database testing from a QA perspective. It was a practical way to understand how data is structured, how tables are connected, and how database rules can be checked through SQL.

## Project Objectives

- Design a relational database for a basic e-commerce application.
- Create tables and relationships using primary and foreign keys.
- Apply constraints to protect data integrity.
- Write SQL queries for common business reporting requirements.
- Create validation queries to identify data inconsistencies.
- Explore database testing scenarios from a QA perspective.
- Learn the basics of indexing and query execution plans in PostgreSQL.

## Tech Stack

- PostgreSQL
- SQL
- pgAdmin
- Git and GitHub

## Database Architecture

The database contains four core tables:

| Table | Purpose |
|---|---|
| `users` | Stores customer information |
| `products` | Stores product details, price, category, and stock |
| `orders` | Stores customer order information and status |
| `order_items` | Connects orders with products and records quantity and purchase-time price |

### Table Relationships

- One user can place multiple orders.
- Each order belongs to one user.
- One order can contain multiple order items.
- Each order item refers to one product.
- A product can appear in multiple order items.

The `order_items` table represents the many-to-many relationship between orders and products. It also stores `price_at_purchase`, so historical order details are not dependent on the product's current price.

## Data Integrity and Constraints

The schema uses database constraints to control the information that can be stored:

- Primary keys to identify records.
- Foreign keys to maintain relationships between tables.
- NOT NULL constraints for required fields.
- UNIQUE constraint on customer email.
- CHECK constraints for product price, stock, order quantity, order total, and order status.
- DEFAULT timestamps for record creation.

The schema also demonstrates `ON DELETE CASCADE` and `ON DELETE RESTRICT` behaviour for related records.

## Business SQL Queries

The project includes queries for common e-commerce reporting needs:

- Retrieve order details with customer and product information using multi-table JOINs.
- Calculate revenue from shipped and delivered orders.
- Identify top-selling products.
- Find customers who have not placed an order.
- Calculate monthly revenue using PostgreSQL date functions.

These queries practise JOINs, aggregate functions, GROUP BY, HAVING, filtering, and sorting.

## Database Testing – QA Perspective

The project also explores database testing from a Quality Assurance perspective. The focus is on checking whether the database accepts valid information, rejects invalid records, maintains relationships, and supports the expected business rules.

### Testing areas

- Positive and negative database testing.
- Primary key, foreign key, UNIQUE, and NOT NULL validation.
- CHECK constraint testing.
- Referential integrity checks.
- Boundary value testing.
- Business rule validation, including order total checks.
- Duplicate and inconsistent data detection.
- Delete behaviour using CASCADE and RESTRICT.

### Example test scenarios

| Scenario | Expected result |
|---|---|
| Insert a customer with an existing email | Reject the insert |
| Insert a product with a negative price | Reject the insert |
| Create an order for a non-existing user | Reject the insert |
| Insert an order item with zero quantity | Reject the insert |
| Delete a product referenced by an order item | Restrict deletion |
| Compare stored order total with calculated item totals | Identify any mismatch |

The detailed documentation includes example SQL, expected results, and a test execution format. Scenarios that have not yet been executed are identified as not run; they are not presented as passed tests.

## Indexing and Performance

The project includes an indexing script for columns used in joins, lookups, and filtering:

- `orders.user_id`
- `order_items.order_id`
- `order_items.product_id`
- `products.category`

The original script also includes `users.email`, although PostgreSQL already creates an index for the UNIQUE constraint on that column. This duplicate index is a candidate for cleanup.

The project introduces `EXPLAIN ANALYZE` for inspecting query execution plans. Actual before-and-after performance measurements have not yet been documented, so no performance improvement is claimed.

## Project Structure

```text
shopsmart-db-postgresql/
├── schema/
│   └── create_tables.sql
├── data/
│   └── sample_data.sql
├── queries/
│   ├── business_queries.sql
│   └── qa_validation_queries.sql
├── performance/
│   └── indexes.sql
├── documentation.md
└── README.md
```

## How to Run

1. Create a PostgreSQL database:

   ```sql
   CREATE DATABASE shopsmart_db;
   ```

2. Connect to the new database in PostgreSQL or pgAdmin.
3. Execute `schema/create_tables.sql` to create the tables.
4. Execute `data/sample_data.sql` to insert the sample records.
5. Run the business and QA queries in the `queries/` directory.
6. Optionally execute `performance/indexes.sql` and inspect selected queries with `EXPLAIN ANALYZE`.

**Note:** The sample data and index scripts are not currently designed for repeated execution without cleanup. Existing records or indexes may cause duplicate or already-exists errors.

## Detailed Documentation

[Read the complete project documentation](documentation.md)

The documentation covers the database design, table relationships, constraints, business queries, QA testing approach, example test scenarios, project limitations, and setup instructions.

## Key Learnings

Through this project, I practised:

- Relational database design and table relationships.
- SQL joins, filtering, grouping, and aggregate functions.
- Data integrity using database constraints.
- PostgreSQL date functions.
- Database validation from a QA perspective.
- Positive, negative, and boundary-value testing concepts.
- Indexing fundamentals and query execution plan analysis.

## Author

**Rishabh Singh**  
SQL | PostgreSQL | Database Testing | QA / SDET
