# 🏠 homteq: Smart-Home E-Commerce Platform

## **Project Overview**
**homteq** is a database-driven web application developed for a specialized retailer of smart-home devices. The system manages the full retail lifecycle, from product discovery to secure order processing and administrative inventory control.

---

## **🚀 Key Features**

### **Customer Interface**
* **Product Discovery**: Browse a diverse catalog of smart security cameras, energy systems, and wearable tech.
* **Persistent Shopping Basket**: Temporarily reserve products before finalizing a purchase.
* **User Account Management**: Secure registration for new users and login functionality for returning customers.
* **Seamless Checkout**: Integrated workflow to finalize orders and record transaction data.

### **Administrative Suite**
* **Inventory Management**: Full CRUD capabilities to add new devices or update existing stock levels and prices.
* **Order Processing**: View customer orders and update shipping statuses such as "Placed," "Ready to Ship," or "Shipped".
* **Automated Logistics**: System-calculated shipping dates based on defined business rules, such as shipping within 2 days of order placement.

---

## **🛠 Technical Implementation**
* **Backend**: Developed using **PHP** for server-side logic and session management.
* **Database**: Built on a relational database architecture mapped from **Conceptual and Logical ERDs**.
* **Requirement Prioritization**: Features elicited and prioritized using the **MoSCoW** (Must, Should, Could, Won't) technique.

---

## **💻 How to Run**

### **1. Prerequisites**
* A local server environment (e.g., **XAMPP**, **WAMP**, or **MAMP**).
* A modern web browser.

### **2. Database Setup**
1. Open **phpMyAdmin** (usually at `http://localhost/phpmyadmin`).
2. Create a new database named `hometeq`.
3. Click the **Import** tab and select the `hometeq.sql` file from the project folder.
4. Click **Go** to generate the tables and initial data.

### **3. Configuration**
Open `db.php` in your code editor and ensure your credentials match your local environment:

```php
<?php
$host = "localhost";
$user = "root";
$pswd = ""; 
$dbName = "hometeq";

$conn = mysqli_connect($host, $user, $pswd, $dbName);
?>
