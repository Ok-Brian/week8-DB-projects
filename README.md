# 📦 E-commerce Store Database

This project defines a relational database schema for an **E-commerce Store**.  
It models customers, products, orders, payments, and categories, including proper constraints and relationships.

---

## 📑 Features
- **Customers**: Store customer details (unique email & phone).  
- **Products & Categories**: Organized into categories with stock tracking.  
- **Orders & OrderDetails**: Customers place orders with multiple products.  
- **Payments**: Each order has one payment record.  
- **Constraints**: 
  - `PRIMARY KEY` for uniqueness.
  - `FOREIGN KEY` for relationships.
  - `NOT NULL` for required fields.
  - `UNIQUE` for email and order-payment mapping.
  - `CHECK` to ensure positive quantities.

---

## 🗂️ Database Schema

### Entities
1. **Customers**  
   - `customer_id`, `first_name`, `last_name`, `email`, `phone`, `address`, `city`, `country`

2. **Categories**  
   - `category_id`, `category_name`

3. **Products**  
   - `product_id`, `product_name`, `description`, `price`, `stock_quantity`, `category_id`

4. **Orders**  
   - `order_id`, `customer_id`, `order_date`, `status`

5. **OrderDetails** *(junction table for many-to-many)*  
   - `order_id`, `product_id`, `quantity`, `price`

6. **Payments** *(one-to-one with Orders)*  
   - `payment_id`, `order_id`, `amount`, `payment_date`, `method`

---

## 🔗 Relationships
- **One-to-Many**: 
  - Customers → Orders  
  - Categories → Products  

- **Many-to-Many**: 
  - Orders ↔ Products (via `OrderDetails`)  

- **One-to-One**: 
  - Orders → Payments  

---

## ⚙️ How to Use

1. Import the schema into MySQL:
   ```sql
   SOURCE ecommerce_store.sql;
