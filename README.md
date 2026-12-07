 &#x20;\<div align="center">   \<img src="[https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge\&logo=php\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge\&logo=mysql\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Bootstrap_Icons-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white](https://img.shields.io/badge/Bootstrap_Icons-563D7C?style=for-the-badge\&logo=bootstrap\&logoColor=white)" />

\<br>\<br>

&#x20; \<h1 align="center">🛍️ E-Commerce Website\</h1>

&#x20; \<p align="center">
&#x20;   \<strong>A modern and responsive online shopping platform for browsing products, managing carts, and placing orders.\</strong>
&#x20; \</p>
\</div>

\<hr>

## Features

### 🛒 Customer storefront

- 🧾 Browse products, categories, brands, and product details
- 🛒 Add products to a shopping cart
- 🔐 Customer registration and login
- 📍 Manage profile information and delivery details
- 📦 Place orders and view order history
- ❌ Cancel eligible orders

### 🧰 Staff portal

- 📊 Access the staff dashboard
- 📦 View and manage customer orders
- 🛍️ Manage products and inventory
- 👥 View customer information
- 🏷️ Manage categories, brands, partners, and team information

### 🛡️ Administrator portal

- 📊 Access the administration dashboard
- 👤 Create, edit, and delete users
- 🏷️ Manage Admin, Staff, and Client roles
- 🛍️ Manage products, categories, and brands
- 📦 Manage orders and customers
- 📈 Monitor inventory, revenue, and registered users

## 👥 User roles

| Role        | Main access                                              | Login location          |
| ----------- | -------------------------------------------------------- | ----------------------- |
| 🛒 `Client` | Storefront, cart, checkout, profile, and personal orders | `/pages/auth/login.php` |
| 🧰 `Staff`  | Store management and operational dashboard               | `/admin/login.php`      |
| 🛡️ `Admin` | Full dashboard and user management                       | `/admin/login.php`      |

The application supports role-based access control. New public registrations are created as Client accounts.

## 💻 Technology

- 🐘 PHP 8 or newer
- 🗄️ MySQL or MariaDB
- 🌐 HTML5, CSS3, and JavaScript
- 🎨 Bootstrap Icons
- 🖥️ Apache Web Server

## 📂 Project Structure

```text
enterprise-ecommerce-aws-deployment/
├── actions/          # Application form handlers
├── admin/            # Staff and administrator portal
├── assests/          # Application assets (verify folder spelling)
├── config/           # Database configuration
│   └── database.php
├── db/               # Database files
│   └── ecommerce.sql
├── includes/         # Shared application components
├── pages/            # Storefront and customer pages
├── testimages/       # Application images
├── index.php         # Main website entry point
├── LICENSE
└── README.md
```

## ⚙️ Installation

1. 🚀 Install XAMPP and start Apache and MySQL.

2. 📁 Copy the project folder into the XAMPP `htdocs` directory.

3. 🗃️ Open `http://localhost/phpmyadmin`.

4. Create a database named `ecommerce`.

5. 📥 Import the SQL file:

   `db/ecommerce.sql`

6. 🔧 Open `config/database.php` and configure your MySQL connection details.

7. 🌐 Open the website in your browser:

- 🛍️ Website: `http://localhost/enterprise-ecommerce-aws-deployment/`
- 🛒 Customer login: `http://localhost/enterprise-ecommerce-aws-deployment/pages/auth/login.php`
- 🔐 Admin and staff login: `http://localhost/enterprise-ecommerce-aws-deployment/admin/login.php`

**Note:** Import the SQL file into a fresh test database because it contains a statement that drops the existing `ecommerce` database.

## 🗄️ Database overview

- 👥 `users`: User accounts and role assignments
- 📇 `clients`: Customer contact and delivery information
- 🛍️ `products`: Product information
- 🏷️ `categories` and `brands`: Product classification
- 📦 `orders` and `order_items`: Customer purchases
- 🤝 `team` and `partners`: Store management information

## 🔒 Security notes

- 🔐 Use strong passwords for all accounts.
- 🛡️ Restrict administrator access.
- 🚫 Never expose database credentials publicly.
- 🔑 Use secure database access permissions.
- 🌐 Use HTTPS when hosting the website publicly.
- ⚠️ Change all development credentials before production deployment.
