
# ☁️ Enterprise E-Commerce AWS Deployment

<div align="center">

<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
<img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />

### Deploying a PHP E-Commerce Application on AWS

A hands-on AWS project where I deployed a PHP and MariaDB e-commerce application and built the cloud environment around it: networking, hosting, load balancing, monitoring, auditing, and cost alerts.

</div>

---

## 🎯 Project Overview

I deployed a PHP-based e-commerce application on AWS and set up the infrastructure it runs on. The application has a customer storefront and separate staff and administrator portals. I did not write the application itself. My work in this project was the cloud side: building the network, hosting the application, putting a load balancer in front of it, and adding monitoring, alerts, auditing, and budget tracking.

The application runs on an Amazon EC2 instance (Amazon Linux 2023) with Apache, PHP 8, and MariaDB. I pull the source code from GitHub and serve it through an Application Load Balancer.

**What I set up:**
- A custom VPC with public and private subnets across multiple Availability Zones
- An Internet Gateway, route tables, and security groups
- An EC2 instance running Apache, PHP 8, and MariaDB
- An Application Load Balancer with a target group and health checks
- IAM roles for access control
- A CloudWatch CPU alarm with SNS email alerts
- CloudTrail for activity auditing
- AWS Budgets for cost alerts

## 🛍️ Application Features

### Customer Storefront
- Register, log in, and manage profile and delivery details
- Browse products, categories, and brands
- Add items to a shopping cart
- Place orders, view order history, and cancel eligible orders

### Staff Portal
- Staff dashboard
- Manage products, inventory, and customer orders
- View customer information
- Manage categories, brands, partners, and team information

### Administrator Portal
- Administrator dashboard
- Create, update, and delete users, and manage Admin, Staff, and Client roles
- Manage products, categories, brands, and orders
- Monitor inventory and revenue information

## 💻 Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8 | Backend application |
| MariaDB (MySQL-compatible) | Database |
| HTML5, CSS3, JavaScript | Frontend |
| Apache | Web server |
| Amazon Linux 2023 | Operating system |
| Git and GitHub | Version control and source code |
| Amazon EC2 | Application hosting |
| Amazon VPC | Network isolation |
| Application Load Balancer | Entry point with health checks |
| AWS IAM | Access management |
| Amazon CloudWatch | Monitoring |
| AWS CloudTrail | Activity auditing |

## ☁️ AWS Services I Used

| AWS Service | What I used it for |
|---|---|
| Amazon EC2 | Hosting the PHP application, Apache, and MariaDB |
| Amazon VPC | An isolated network for the project |
| Public and Private Subnets | Organizing network resources across Availability Zones |
| Internet Gateway | Internet connectivity for public resources |
| Route Tables | Controlling how traffic is routed |
| Security Groups | Controlling inbound and outbound traffic |
| IAM | Managing permissions and access |
| Application Load Balancer | Receiving HTTP requests and forwarding them to the application |
| Target Group | Registering the EC2 instance and running health checks |
| Amazon CloudWatch | Monitoring EC2 metrics and CPU utilization |
| Amazon SNS | Sending email notifications for alarms |
| AWS CloudTrail | Recording AWS account activity and API events |
| AWS Budgets | Tracking spending and sending budget alerts |

*NAT Gateway, Auto Scaling, Amazon S3 backups, and AWS Cost Explorer are planned improvements, not part of the current deployment. They are listed under Planned Improvements below.*

## 🛠️ How I Deployed It

1. Pushed the application source code to GitHub.
2. Created a custom VPC with public and private subnets across multiple Availability Zones.
3. Attached an Internet Gateway and configured route tables and security groups.
4. Launched an EC2 instance and installed Apache, PHP 8, and MariaDB.
5. Deployed the application code, created the database, and imported the SQL file.
6. Created a target group and an Application Load Balancer, and checked that the target passed its health check.
7. Set up a CloudWatch alarm on EC2 CPU utilization and subscribed an email address through SNS.
8. Enabled CloudTrail for activity tracking and created an AWS Budget with alerts.

## ⚖️ Load Balancer and Health Checks

The Application Load Balancer is the public entry point for the application. It receives HTTP requests on its listener and forwards them to the EC2 instance registered in the target group. The target group runs health checks, so the load balancer only sends traffic to a target that is reporting healthy.

At the moment there is one registered EC2 instance, so I used the load balancer for the listener, target group, and health check configuration, not to spread traffic across several servers. Adding a second instance in another Availability Zone is on my list of next steps.

## 📊 Monitoring, Auditing and Cost Control

- **CloudWatch:** an alarm watches EC2 CPU utilization and triggers above 70%, evaluated over a 5-minute period.
- **SNS:** the alarm sends an email notification to my subscribed address.
- **CloudTrail:** records account activity and API events.
- **AWS Budgets:** tracks spending and sends alerts, which matters because the load balancer and other resources are billed while they exist.

## 🔐 Security

- IAM roles and permissions control access to AWS resources.
- SSH access is restricted to an authorized IP address.
- HTTP traffic enters through the Application Load Balancer.
- Security groups limit which traffic can reach the instance.
- Database credentials are kept in the configuration file and are not committed to the repository.
- The site currently runs on HTTP. HTTPS is a planned improvement.

## 🏗️ Planned Deployment Architecture

This is the architecture I am working towards. It shows the planned AWS layout; individual services will be marked as completed in the project documentation only after I configure and test them.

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

## 🚀 Planned Improvements

- Add an Auto Scaling Group with a second instance in another Availability Zone
- Move the database to a private subnet, or to Amazon RDS
- Add a NAT Gateway for outbound access from private resources
- Serve the site over HTTPS using AWS Certificate Manager
- Back up the database to Amazon S3
- Review spending with AWS Cost Explorer
- Automate deployments with a GitHub Actions pipeline
- Describe the infrastructure as code with CloudFormation or Terraform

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

The application uses a MariaDB database named `ecommerce`, which is compatible with the MySQL SQL file that comes with the application.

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

## 📌 Project Scope and Contribution

The PHP and MySQL application provides the workload for this project. The work documented here focuses on deploying it on AWS and managing the supporting cloud infrastructure, including networking, hosting, security, monitoring, and operations.

The original source attribution, copyright notice, and license are retained in the repository.



**Project:** Enterprise E-Commerce AWS Deployment  

Deployed a PHP 8 e-commerce application on Amazon EC2 (Amazon Linux 2023) with Apache and MariaDB, pulling the source code from GitHub.

Built a custom VPC with public and private subnets across two Availability Zones, route tables, an Internet Gateway, security groups, and IAM roles, with an Application Load Balancer and health-checked target group in front of the instance.

Configured a CloudWatch CPU alarm (70% threshold, 5-minute period) with SNS email alerts, enabled CloudTrail for auditing, and set up AWS Budgets for cost alerts.

