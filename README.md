 # Enterprise E-Commerce AWS Deployment

<div align="center">

<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />

### Enterprise E-Commerce Application

A PHP and MySQL-based online shopping application, deployed as an AWS cloud infrastructure project.

</div>

---

## 🛍️ Application Features

### Customer storefront
- Browse products, categories, brands, and product details.
- Add products to a shopping cart.
- Customer registration and login.
- Manage profile and delivery information.
- Place orders and view order history.
- Cancel eligible orders.

### Staff portal
- Staff dashboard.
- Manage customer orders.
- Manage products and inventory.
- View customer information.
- Manage categories, brands, partners, and team information.

### Administrator portal
- Administration dashboard.
- Create, edit, and delete users.
- Manage Admin, Staff, and Client roles.
- Manage products, categories, and brands.
- Manage orders and customers.
- Monitor inventory, revenue, and registered users.

## 💻 Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend application |
| MySQL | Database |
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript | Frontend functionality |
| Bootstrap Icons | Interface icons |
| Apache | Web server |
| AWS | Cloud hosting and infrastructure |

## 📂 Project Structure

```text
enterprise-ecommerce-aws-deployment/
├── actions/
├── admin/
├── assests/
├── config/
├── db/
├── includes/
├── pages/
├── testimages/
├── index.php
├── LICENSE
└── README.md
```

## 🗄️ Database

The application uses a MySQL database named `ecommerce`.

SQL file: `db/ecommerce.sql`

Main database tables include:
- users
- clients
- products
- categories
- brands
- orders
- order_items
- team
- partners

**Important:** Import the SQL file into a fresh test database. It contains a statement that drops an existing database named `ecommerce`.

## ☁️ AWS Deployment Project

The objective of this project is to deploy and host the existing e-commerce application using AWS infrastructure.

Planned infrastructure areas include:
- Amazon EC2
- Amazon VPC and subnets
- Application Load Balancer
- Auto Scaling
- IAM and security groups
- Amazon CloudWatch
- AWS CloudTrail
- Amazon S3
- AWS SNS
- AWS Budgets and Cost Explorer

Implementation status will be documented as the AWS deployment progresses.

## 🔒 Security Considerations

- Never expose database credentials publicly.
- Use dedicated database users with restricted permissions.
- Change all development credentials before production deployment.
- Restrict administrator access.
- Configure appropriate security groups.
- Use HTTPS for public production hosting.

## 📌 Project Goal

To gain practical experience in deploying an existing web application on AWS, configuring cloud infrastructure, monitoring resources, and applying cloud security and cost-management practices.