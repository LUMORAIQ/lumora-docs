# Database Design

## Overview

LUMORA follows a **domain-driven database design**.

Instead of documenting the entire database as a single Entity Relationship Diagram (ERD), the data model is organized into business domains. This approach improves readability, maintainability and scalability while reflecting how enterprise SaaS applications are typically documented.

---

# Identity Domain

Responsible for user management, authentication and organizational structure.

```mermaid
erDiagram

    COMPANY ||--o{ USERS : contains
    COMPANY ||--o{ DEPARTMENT : owns
    USERS }o--|| ROLE : assigned
    USERS }o--|| DEPARTMENT : belongs_to

    COMPANY {
        int id PK
        string name
        string legal_name
        string tax_id
        string industry
        string country
        datetime created_at
    }

    USERS {
        int id PK
        int company_id FK
        int role_id FK
        int department_id FK
        string first_name
        string last_name
        string email
        string password_hash
        boolean active
        datetime created_at
    }

    ROLE {
        int id PK
        string name
        string description
        string permissions
        boolean active
        datetime created_at
    }

    DEPARTMENT {
        int id PK
        int company_id FK
        string name
        string description
        string cost_center
        boolean active
        datetime created_at
    }
```

---

# Operations Domain

Responsible for retail operations including stores, products, suppliers and inventory.

```mermaid
erDiagram

    COMPANY ||--o{ STORES : owns
    COMPANY ||--o{ PRODUCTS : manages
    COMPANY ||--o{ SUPPLIERS : contracts

    STORES ||--o{ INVENTORY : stores
    PRODUCTS ||--o{ INVENTORY : tracked
    SUPPLIERS ||--o{ PRODUCTS : supplies
    COMPANY ||--o{ INVENTORY_MOVEMENTS : records

    STORES {
        int id PK
        int company_id FK
        string name
        string city
        string country
        string address
        boolean active
        datetime created_at
    }

    PRODUCTS {
        int id PK
        int company_id FK
        int supplier_id FK
        string sku
        string name
        string description
        string category
        decimal unit_price
        string status
        datetime created_at
    }

    INVENTORY {
        int id PK
        int store_id FK
        int product_id FK
        int quantity
        int minimum_stock
        int maximum_stock
        string status
        datetime updated_at
    }

    INVENTORY_MOVEMENTS {
        int id PK
        int company_id
        int inventory_id
        int store_id
        string store
        int product_id
        string product
        int previous_quantity
        int current_quantity
        int delta
        string movement_type
        string reason
        string actor
        datetime occurred_at
    }

    SUPPLIERS {
        int id PK
        int company_id FK
        string name
        string contact_name
        string email
        string phone
        string country
        boolean active
        datetime created_at
    }
```

---

# Sales Domain

Responsible for sales transactions and business reporting.

```mermaid
erDiagram

    STORES ||--o{ SALES : generates
    SALES ||--o{ SALE_ITEMS : contains
    PRODUCTS ||--o{ SALE_ITEMS : sold_as
    COMPANY ||--o{ KPI_TARGETS : sets

    STORES {
        int id PK
        string name
        string city
        boolean active
    }

    SALES {
        int id PK
        int store_id FK
        datetime sale_date
        string sale_type
        decimal subtotal
        decimal tax
        decimal total
        string payment_method
        datetime created_at
    }

    SALE_ITEMS {
        int id PK
        int sale_id FK
        int product_id FK
        int quantity
        decimal unit_price
        decimal discount
        decimal tax
        decimal total
    }

    KPI_TARGETS {
        int id PK
        int company_id FK
        string period
        decimal revenue_goal
    }

```

---

# Domain Summary

## Identity

Manages users and organizational structure.

- Company
- Users
- Roles
- Departments

---

## Operations

Represents the operational side of the business.

- Stores
- Products
- Inventory
- Suppliers

---

## Sales

Stores transactional information used for reporting and analytics.

- Sales and SaleItems
- Revenue
- Monthly company KPI targets

---

# Future Database Extensions

The MVP intentionally keeps the schema simple.

Future releases may introduce:

## Customer Management

- CUSTOMERS

## Sales

- PAYMENTS
- RETURNS

## Procurement

- PURCHASE_ORDERS
- PURCHASE_ITEMS

## Inventory

- WAREHOUSES
- INVENTORY_MOVEMENTS
- STOCK_ADJUSTMENTS

## Product Catalog

- CATEGORIES
- BRANDS

## Analytics

- KPI_SNAPSHOTS
- AI_RECOMMENDATIONS
- FORECASTS

## Security

- AUDIT_LOGS
- USER_SESSIONS

---

# Design Principles

The database has been designed following enterprise software best practices.

- Multi-tenant architecture
- Domain-driven organization
- Normalized relational model (3NF)
- PostgreSQL compatible
- Spring Data JPA ready
- Scalable for SaaS environments
- Designed for future AI and analytics capabilities

## Tenant integrity

Department belongs to a company; store, product, supplier and user already do. Inventory and sales inherit ownership from the store; sale lines inherit ownership from their sale. SKU is unique within each company on fresh schemas, inventory has unique store+product and targets have unique company+period. Services validate all related objects against the authenticated tenant. See the API repository migration note for pre-existing schemas.

Inventory movement IDs and labels are stored as historical snapshots; they are not foreign keys that cascade on deletion. Opening balances, entries, exits and closures are appended to the ledger. Imported historical sales do not decrement stock automatically.
