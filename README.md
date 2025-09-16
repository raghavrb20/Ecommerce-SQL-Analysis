CREATE DATABASE ecommerce;
USE ecommerce;
-- Customers Table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    city VARCHAR(50),
    country VARCHAR(50)
);

-- Products Table
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10,2)
);

-- Orders Table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    product_id INT,
    quantity INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);


INSERT INTO customers (customer_id, name, city, country) VALUES
(1, 'Rohan Mehta', 'Delhi', 'India'),
(2, 'Aisha Khan', 'Mumbai', 'India'),
(3, 'John Smith', 'New York', 'USA'),
(4, 'Emily Brown', 'London', 'UK'),
(5, 'Arjun Verma', 'Bangalore', 'India');

INSERT INTO products (product_id, product_name, category, price) VALUES
(1, 'iPhone 14', 'Electronics', 80000),
(2, 'Samsung TV', 'Electronics', 60000),
(3, 'Nike Sneakers', 'Fashion', 5000),
(4, 'Study Table', 'Furniture', 7000),
(5, 'Boat Headphones', 'Electronics', 2000),
(6, 'Levi’s Jeans', 'Fashion', 3000);

INSERT INTO orders (order_id, customer_id, product_id, quantity, order_date) VALUES
(1, 1, 1, 1, '2025-09-01'),
(2, 2, 3, 2, '2025-09-05'),
(3, 3, 2, 1, '2025-09-06'),
(4, 1, 4, 1, '2025-09-07'),
(5, 4, 6, 3, '2025-09-08'),
(6, 5, 5, 2, '2025-09-10'),
(7, 2, 1, 1, '2025-09-12'),
(8, 3, 3, 2, '2025-09-13'),
(9, 5, 2, 1, '2025-09-14'),
(10, 4, 4, 1, '2025-09-15');

SELECT p.product_name, SUM(o.quantity) AS total_sold
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_sold DESC
LIMIT 5;

SELECT DATE_FORMAT(order_date, '%Y-%m') AS month,
       SUM(o.quantity * p.price) AS revenue
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY month
ORDER BY month;

SELECT c.name, SUM(o.quantity * p.price) AS total_spent
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products p ON o.product_id = p.product_id
GROUP BY c.name
ORDER BY total_spent DESC;

SELECT p.category,
       AVG(o.quantity * p.price) AS avg_order_value
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category;
