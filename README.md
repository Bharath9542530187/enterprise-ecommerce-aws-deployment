# ☁️ Enterprise E-Commerce AWS Deployment

<div align="center">

<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Cloud_Infrastructure-AWS-orange?style=for-the-badge" />

### Deploying an E-Commerce Application on AWS

A cloud infrastructure project focused on hosting an existing PHP and MySQL e-commerce application using AWS services, with an emphasis on scalability, availability, security, monitoring, and cost management.

</div>

---

## 🎯 Project Overview

This project focuses on deploying an existing PHP-based e-commerce application on Amazon Web Services (AWS).

The application provides customer shopping functionality and administrative management. The primary focus of this project is designing, configuring, deploying, and managing the AWS cloud infrastructure required to host the application.

**Project focus:**
- AWS infrastructure provisioning and configuration
- Web application hosting on EC2
- Network architecture using Amazon VPC
- Load balancing and Auto Scaling
- Cloud monitoring and security
- Backup and cost management

## 🛍️ Application Features

### Customer Storefront
- Browse products, categories, and brands.
- Customer registration and login.
- Add products to the shopping cart.
- Manage profile and delivery information.
- Place orders and view order history.

### Administration Portal
- Administrative dashboard.
- Manage products and inventory.
- Manage customer orders.
- Manage user accounts and roles.
- Monitor inventory and application information.

## 💻 Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend application |
| MySQL | Database |
| HTML5, CSS3, JavaScript | Frontend |
| Apache | Web server |
| Amazon EC2 | Application hosting |
| Amazon VPC | Network isolation |
| Application Load Balancer | Traffic distribution |
| AWS IAM | Access management |
| Amazon CloudWatch | Monitoring |
| AWS CloudTrail | Activity auditing |

## ☁️ AWS Infrastructure

The project covers the following AWS services:

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Host the e-commerce application |
| Amazon VPC | Create an isolated cloud network |
| Public and Private Subnets | Organize network resources |
| Internet Gateway | Provide internet connectivity |
| NAT Gateway | Allow private resources outbound internet access |
| Application Load Balancer | Distribute incoming application traffic |
| Auto Scaling | Adjust application capacity |
| IAM | Manage permissions and access |
| Security Groups | Control inbound and outbound traffic |
| Amazon S3 | Store backups and application-related files |
| Amazon CloudWatch | Monitor infrastructure and metrics |
| AWS CloudTrail | Track AWS account activity |
| Amazon SNS | Send notifications and alerts |
| AWS Budgets | Monitor cloud spending |
| AWS Cost Explorer | Analyze AWS costs |

*AWS services will be documented as they are implemented. Planned services will not be presented as completed deployments.*

## 🏗️ Planned Deployment Architecture

The following diagram represents the target architecture for the project. It is a design plan, not a statement that every resource has already been deployed.

```mermaid
flowchart TB
    U[Customers] --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]

    subgraph VPC[Amazon VPC - 10.0.0.0/16]
        subgraph PUB[Public Subnets - Multiple AZs]
            ALB
            NAT[NAT Gateway]
        end

        subgraph PRIV[Private Subnets - Multiple AZs]
            ASG[EC2 Application Tier - Auto Scaling]
            DB[(MySQL Database Tier)]
        end

        ASG --> DB
        NAT -. Outbound internet access .-> ASG
    end

    ASG --> CW[CloudWatch Monitoring]
    VPC --> CT[CloudTrail Audit Events]
    CW --> SNS[SNS Alerts]
    DB -. Planned backup .-> S3[Amazon S3 - Backups and Files]
```

### Planned Network Layout

| Resource | CIDR / Configuration | Purpose |
|---|---|---|
| VPC | 10.0.0.0/16 | Main isolated AWS network |
| Public Subnet 1 | 10.0.1.0/24 | Public-facing load balancer and network resources |
| Public Subnet 2 | 10.0.2.0/24 | Public-facing resources in another Availability Zone |
| Private Subnet 1 | 10.0.3.0/24 | Private application/database tier |
| Private Subnet 2 | 10.0.4.0/24 | Private application/database tier in another Availability Zone |
| AWS Region | ap-southeast-2 (Sydney) | Planned deployment region |

### Intended Request Flow

1. Customers access the application through the internet.
2. The Internet Gateway provides internet connectivity to the VPC.
3. The Application Load Balancer receives incoming web requests in the public subnets.
4. The load balancer forwards requests to EC2 application instances in the private subnets.
5. The application tier communicates with the MySQL database tier over private networking.
6. A NAT Gateway is planned for outbound internet access from private resources when required.
7. CloudWatch, CloudTrail, and SNS are planned for monitoring, auditing, and notifications.
8. Amazon S3 is planned for backup and application-related file storage.

*Subnet CIDRs and resource placement are design targets and may be adjusted during implementation. The database hosting option will be documented once selected.*

## 📂 Project Structure

```text
enterprise-ecommerce-aws-deployment/
├── actions/
├── admin/
├── assets/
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

The application uses MySQL with a database named `ecommerce`.

SQL file:

`db/ecommerce.sql`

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

**Important:** The SQL file contains a database-drop statement. Import it only into a fresh test database.

## 🔐 Security and Monitoring

The infrastructure project focuses on:

- IAM permissions and access control.
- Security group configuration.
- Public and private subnet separation.
- CloudTrail activity monitoring.
- CloudWatch metrics and alarms.
- SNS notifications.
- Database credential protection.
- Backup and recovery planning.
- AWS cost monitoring.

## 📌 Project Scope and Contribution

This repository uses an existing open-source PHP and MySQL e-commerce application as its application foundation.

The main focus of this portfolio project is the AWS infrastructure deployment, cloud configuration, hosting, monitoring, security, and operational management.

The original application's source and its applicable MIT License and copyright notice are retained. This project does not claim original authorship of the underlying e-commerce application.

## 📜 License

The underlying application is distributed under the MIT License.

Refer to the `LICENSE` file in this repository for the original copyright notice and license terms.

---

**Project:** Enterprise E-Commerce AWS Deployment  
**Focus:** AWS Cloud and DevOps Infrastructure
