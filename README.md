# Costco Database Management System

## Overview

This project involved designing and implementing a relational database system for Costco using SQL. The database was built from the ground up to manage core business operations including memberships, inventory, suppliers, stores, products, and sales transactions.

The goal was to create a scalable database structure capable of supporting retail operations while providing meaningful business insights through analytical SQL queries.

---

## Business Problem

Large retail organizations such as Costco manage millions of transactions across multiple stores while maintaining relationships with members, suppliers, products, and inventory systems.

This project developed a centralized database capable of:

- Tracking member information and membership tiers
- Managing store inventory
- Monitoring supplier relationships
- Recording sales transactions
- Tracking product categories and pricing
- Supporting business reporting and analytics

---

## Database Design

### Core Entities

#### Member
Stores customer membership information:

- Member ID
- Membership Number
- Name
- Email
- Membership Tier
- Join Date

#### Product
Tracks all products sold by Costco:

- SKU
- Product Name
- Brand
- Category
- Unit Cost
- Unit Price

#### Store
Represents Costco warehouse locations:

- Store ID
- State
- City

#### Supplier
Maintains supplier information:

- Supplier Name
- Contact Information
- Email

#### Category
Groups products into categories:

- Grocery
- Electronics
- Concessions
- Fuel
- Wellness
- Clothing

#### Sales
Stores transaction-level information:

- Sale ID
- Member ID
- Store ID
- Sale Date
- Transaction Total

#### Sale_Line
Captures detailed line items for each transaction:

- Product Purchased
- Quantity
- Unit Price
- Line Number

#### Inventory
Tracks product availability across warehouse locations.

---

## Database Relationships

- Members create Sales Transactions
- Stores process Sales Transactions
- Sales contain multiple Sale Line Items
- Products belong to Categories
- Inventory links Products to Stores
- Suppliers provide products sold by Costco

---

## Key SQL Concepts Used

### Database Creation

```sql
CREATE DATABASE C_DB;
```

### Table Creation

```sql
CREATE TABLE Member (...);
CREATE TABLE Product (...);
CREATE TABLE Sales (...);
```

### Data Manipulation

```sql
INSERT
UPDATE
SELECT
```

### Joins

```sql
INNER JOIN
LEFT JOIN
```

### Aggregation

```sql
SUM()
COUNT()
GROUP BY
```

### Data Validation

```sql
COALESCE()
ORDER BY
```

---

## Business Analytics Queries

The project includes analytical queries such as:

### Product Performance

Identify top-selling products based on units sold.

### Member Spending Analysis

Calculate:

- Number of visits
- Total spending
- Member value

### Inventory Visibility

Monitor product availability across stores.

### Sales Reporting

Generate transaction-level and store-level sales reports.

### Data Quality Checks

Identify orphan records and potential data integrity issues.

---

## Example Insights Generated

- Highest selling products by quantity
- Most valuable members by spending
- Inventory availability across locations
- Sales performance by store
- Product revenue calculations

---

## Technologies Used

- MySQL
- SQL
- Relational Database Design
- Data Modeling
- Business Reporting

---

## Skills Demonstrated

- Relational Database Design
- Schema Development
- SQL Querying
- Data Modeling
- Business Analytics
- Data Integrity Validation
- Retail Operations Analytics

---

## Future Improvements

- Add foreign key constraints
- Implement stored procedures
- Create automated inventory replenishment logic
- Build Power BI dashboards connected to database
- Add supplier-product relationship tables
