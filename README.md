# 🔄 Laundry Management System

![PHP](https://img.shields.io/badge/PHP-7.x%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

A complete web-based **Laundry Management System** built with PHP and MySQL. It allows laundry shop owners to manage washing machines, customers, bookings, and track the entire laundry process from booking to completion.

---

## 📋 Table of Contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Installation](#-installation)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [API Endpoints](#-api-endpoints)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## ✨ Features

### 🏠 Dashboard
- Real-time overview of all washing machines
- Shows which machines are **free** 🟢 or **busy** 🔴
- Displays remaining time and current washing mode
- Summary statistics (total, free, and busy machines)

### 🔄 Machine Management
- View all machines in a visual grid layout
- Color-coded status indicators (green = free, red = busy)
- Shows current mode and time remaining for busy machines

### 📋 Booking System
- Book a machine for a customer
- **AJAX-powered customer verification** — checks if the customer exists in real-time
- Select machine, washing mode, cloth type, and quantity
- Dynamic service details (duration + price) loaded via AJAX
- Automatic cost calculation
- Generates a booking receipt upon confirmation

### 👤 Customer Management
- Add new customers (name, phone, email, address)
- View complete customer list
- Delete customers with **smart safety checks**:
  - If customer has no bookings → deleted directly
  - If customer has bookings → shows a warning page with options to delete everything or cancel

### 📜 Booking History
- Complete history of all bookings
- Filterable status display (pending, processing, completed, cancelled)
- **Status update workflow**:
  - `Pending` → `Processing` (Start Processing)
  - `Processing` → `Completed` (Mark Completed)
- Automatically frees up the machine when a booking is completed

### 🎨 User Interface
- Clean, modern, responsive design
- Frame-based layout (header + menu + main content)
- Color-coded status indicators
- Smooth hover animations and transitions
- Mobile-friendly responsive grid

---

## 📸 Screenshots

```
/screenshots
  ├── dashboard.png
  ├── booking.png
  ├── customers.png
  ├── history.png
  └── machines.png
```

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla) |
| **Backend** | PHP 7.x+ |
| **Database** | MySQL / MariaDB |
| **AJAX** | XMLHttpRequest (Vanilla JS) |
| **Layout** | HTML Frameset |
| **Styling** | Custom CSS (no frameworks) |

---

## 📁 Project Structure

```
laundry-management-system/
│
├── index.html                  # Main entry point (frameset layout)
├── header.php                  # Top header frame
├── menu.php                    # Left navigation menu
├── dashboard.php               # Machine status overview
├── machines.php                # Machine grid view
├── booking.php                 # Booking form with AJAX
├── customers.php               # Customer management
├── history.php                 # Booking history & status updates
│
├── db.php                      # Database connection
├── add_customer.php            # Insert new customer
├── delete_customer.php         # Delete customer (with safety check)
├── delete_customer_force.php   # Force delete customer + bookings
├── check_customer.php          # AJAX: check if customer exists
├── get_service_details.php     # AJAX: get service duration & price
├── process_booking.php         # Process booking + generate receipt
├── update_status.php           # Update booking status
│
├── style.css                   # Complete stylesheet
├── laundry_db.sql              # Database schema + sample data
└── README.md                   # This file
```

---

## 🗄 Database Schema

### `machines`
| Column | Type | Description |
|--------|------|-------------|
| `machine_id` | INT (PK, AI) | Machine identifier |
| `machine_name` | VARCHAR(20) | Display name (e.g., "Machine 1") |
| `status` | ENUM('free','busy') | Current status |
| `current_mode` | VARCHAR(50) | Active washing mode |
| `time_remaining` | INT | Minutes remaining |
| `updated_at` | TIMESTAMP | Last update time |

### `services`
| Column | Type | Description |
|--------|------|-------------|
| `service_id` | INT (PK, AI) | Service identifier |
| `service_name` | VARCHAR(50) | Mode name |
| `duration_minutes` | INT | Duration in minutes |
| `price` | DECIMAL(10,2) | Price per item |

### `customers`
| Column | Type | Description |
|--------|------|-------------|
| `customer_id` | INT (PK, AI) | Customer identifier |
| `name` | VARCHAR(100) | Full name |
| `phone` | VARCHAR(15) | Phone number |
| `email` | VARCHAR(100) | Email address |
| `address` | TEXT | Address |
| `created_at` | TIMESTAMP | Registration date |

### `bookings`
| Column | Type | Description |
|--------|------|-------------|
| `booking_id` | INT (PK, AI) | Booking identifier |
| `customer_id` | INT (FK) | References `customers` |
| `machine_id` | INT (FK) | References `machines` |
| `service_id` | INT (FK) | References `services` |
| `cloth_type` | VARCHAR(50) | Type of cloth |
| `quantity` | INT | Number of items |
| `total_cost` | DECIMAL(10,2) | Total price |
| `booking_date` | TIMESTAMP | Booking timestamp |
| `status` | ENUM | pending / processing / completed / cancelled |
| `completion_time` | TIMESTAMP | Completion timestamp |

### Sample Data Included
- ✅ 6 washing machines
- ✅ 4 service modes (with prices)
- ✅ 3 sample customers
- ✅ 3 sample bookings

---

## ⚙ Installation

### Prerequisites
- PHP 7.0 or higher
- MySQL 5.7+ or MariaDB
- Apache / Nginx (or XAMPP / WAMP / MAMP)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Aravind-2803/Laundry-Management-System.git
```

### Step 2: Move to Web Server Directory

```bash
# For XAMPP
cp -r Laundry-Management-System /path/to/xampp/htdocs/

# For WAMP
cp -r Laundry-Management-System /path/to/wamp/www/
```

### Step 3: Create the Database

1. Open **phpMyAdmin** or your MySQL client
2. Run the SQL file:

```bash
mysql -u root -p < laundry_db.sql
```

Or import `laundry_db.sql` via phpMyAdmin.

### Step 4: Configure Database Connection

Edit `db.php` if your credentials differ:

```php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "laundry_db";
```

### Step 5: Start the Server

Make sure Apache and MySQL are running, then open:

```
http://localhost/Laundry-Management-System/index.html
```

---

## 🚀 Usage

### 1. View Dashboard
- Click **🏠 Dashboard** in the menu
- See all machines with their current status

### 2. Add a Customer
- Go to **👤 Customers**
- Fill in the "Add New Customer" form
- Click **Add Customer**

### 3. Book a Machine
- Go to **📋 Book Machine**
- Type the customer's name → the system **auto-verifies** if they exist
- If the customer exists ✅ → select machine, mode, cloth type, quantity
- Click **Book Machine** → get a receipt

### 4. Track & Complete Bookings
- Go to **📜 History**
- Click **▶ Start Processing** on pending bookings
- Click **✅ Mark Completed** when done
- The machine is automatically freed 🟢

### 5. Manage Customers
- View all customers in **👤 Customers**
- Click **Delete** to remove a customer
- If they have bookings → choose to delete everything or cancel

---

## 🔄 How It Works

### Booking Flow

```
Customer Name (AJAX check)
        │
        ▼
  Customer exists?
   ├── No  → ❌ Show error, block submission
   └── Yes → ✅ Store customer_id in hidden field
        │
        ▼
Select Machine + Mode + Cloth Type + Quantity
        │
        ▼ (AJAX)
Service details loaded (duration + price)
        │
        ▼
Submit → process_booking.php
        │
        ├── Insert booking (status = 'pending')
        ├── Update machine (status = 'busy')
        └── Show receipt 🧾
```

### Status Workflow

```
pending ──▶ processing ──▶ completed
                                │
                                ▼
                        Machine freed 🟢
```

### AJAX Endpoints

| File | Purpose | Parameters |
|------|---------|-----------|
| `check_customer.php` | Verify customer exists | `?name=John` |
| `get_service_details.php` | Fetch service info | `?service_id=1` |

---

## 📡 API Endpoints (AJAX)

### `GET check_customer.php?name={name}`

**Response:**
```json
{
  "exists": true,
  "customer_id": 1,
  "name": "Aravind"
}
```

### `GET get_service_details.php?service_id={id}`

**Response:**
```json
{
  "duration": 45,
  "price": 120
}
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

### Ideas for Improvement
- [ ] User authentication (admin login)
- [ ] Replace framesets with modern flexbox/grid layout
- [ ] Add SQL prepared statements (security improvement)
- [ ] Real-time machine timer countdown
- [ ] PDF receipt generation
- [ ] Search & filter in history/customers
- [ ] Edit customer details
- [ ] Booking cancellation feature
- [ ] Payment tracking

---

## ⚠️ Known Issues & Security Notes

> **Important:** This project was built for learning/demo purposes. Before production use:

- ⚠️ SQL queries are **not parameterized** — vulnerable to SQL injection
- ⚠️ No authentication or authorization
- ⚠️ Frameset layout is outdated (deprecated in HTML5)
- ⚠️ No CSRF protection
- ⚠️ Error messages expose database structure

**Recommended fixes for production:**
- Use prepared statements (`PDO` or `mysqli` prepared)
- Add user authentication
- Migrate away from framesets
- Sanitize and validate all inputs

---

## 📄 License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2025 Aravind

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 👤 Author

**Aravind**

- GitHub: [Aravind-2803](https://github.com/Aravind-2803/Laundry-Management-System)
- Email: aravindv2803@gmail.com

---

## 🙏 Acknowledgments

- Built with ❤️ using PHP & MySQL
- Icons and emojis for visual indicators
- Inspired by real-world laundry management workflows

---

<p align="center">
  <b>⭐ If you found this project helpful, please give it a star! ⭐</b>
</p>
