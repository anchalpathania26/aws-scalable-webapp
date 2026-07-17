# 🚀 AWS Scalable Web Application

> A highly available, fault-tolerant, and auto-scaling 3-tier web application deployed on AWS using industry best practices.

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![EC2](https://img.shields.io/badge/EC2-Compute-blue)
![RDS](https://img.shields.io/badge/RDS-MySQL-green)
![ALB](https://img.shields.io/badge/Application_Load_Balancer-red)
![Auto Scaling](https://img.shields.io/badge/Auto-Scaling-success)

---

## 📖 Project Overview

This project demonstrates the deployment of a **production-style scalable web application** on Amazon Web Services (AWS).

The architecture follows a **3-tier design** consisting of:

- 🌐 Presentation Layer (Application Load Balancer)
- ⚙️ Application Layer (EC2 Auto Scaling Group)
- 🗄️ Database Layer (Amazon RDS MySQL)

The infrastructure is designed to provide:

- High Availability
- Automatic Scaling
- Load Balancing
- Secure Database Connectivity
- Secrets Management
- Fault Tolerance

This project was completed as part of the **AWS Academy Cloud Foundations / Cloud Architecting Capstone Project**.

---

# 🏗️ Architecture

```
                Internet
                    │
                    ▼
        Application Load Balancer
                    │
         ┌──────────┴──────────┐
         │                     │
      EC2 Instance         EC2 Instance
         │                     │
         └──────────┬──────────┘
                    │
              Auto Scaling Group
                    │
                    ▼
              Amazon RDS MySQL
```

Detailed architecture diagram:

📄 `docs/Architektur.pdf`

---

# ☁️ AWS Services Used

- Amazon EC2
- Amazon RDS (MySQL)
- Application Load Balancer (ALB)
- Auto Scaling Group
- Launch Template
- Security Groups
- AWS Secrets Manager
- Amazon VPC

---

# ✨ Features

✅ Highly Available Architecture

✅ Automatic Horizontal Scaling

✅ Load Balanced Traffic

✅ Secure Database Access

✅ Secrets stored in AWS Secrets Manager

✅ MySQL Backend

✅ Fault Tolerant Infrastructure

---

# 📂 Repository Structure

```
aws-scalable-webapp
│
├── docs
│   ├── Architektur.pdf
│   ├── pricing.pdf
│   └── Cloud Computing - Project Plan Presentation.pdf
│
├── screenshots
│   ├── alb.png
│   ├── app-working.png
│   ├── asg-healthy.png
│   ├── instances.png
│   ├── launch-template.png
│   ├── Mydbsecret.png
│   ├── rds-data.png
│   ├── rds-database.png
│   ├── Security Groups.png
│   ├── StudentRecordsVPC.png
│   └── target-group.png
│
└── README.md
```

---

# 📸 Infrastructure Screenshots

## VPC

![VPC](screenshots/StudentRecordsVPC.png)

---

## Application Load Balancer

![ALB](screenshots/alb.png)

---

## Auto Scaling Group

![ASG](screenshots/asg-healthy.png)

---

## EC2 Instances

![EC2](screenshots/instances.png)

---

## Launch Template

![Launch Template](screenshots/launch-template.png)

---

## RDS Database

![RDS](screenshots/rds-database.png)

---

## Security Groups

![Security Groups](screenshots/Security%20Groups%20.png)

---

# 🔐 Security

- Private database deployment
- Restricted Security Groups
- Database credentials stored securely in AWS Secrets Manager
- Controlled inbound and outbound traffic
- Load Balancer as the only public entry point

---

# 📊 Scalability

The application automatically:

- Launches new EC2 instances during high traffic
- Removes unused instances during low traffic
- Distributes incoming traffic using ALB
- Maintains high availability across the infrastructure

---

# 💰 Cost Optimization

The project incorporates AWS cost optimization practices:

- Auto Scaling to avoid over-provisioning
- Managed RDS service
- Elastic Load Balancer
- Instance termination during low utilization

Pricing details are available in:

📄 `docs/pricing.pdf`

---

# 📚 Documentation

Project documentation:

- 📄 Architecture Design
- 📄 Cost Estimation
- 📄 Project Presentation

Available inside the **docs** folder.

---

# 🎯 Learning Outcomes

Through this project I gained practical experience in:

- Designing scalable AWS architectures
- Deploying EC2 instances
- Configuring Auto Scaling Groups
- Creating Application Load Balancers
- Managing Amazon RDS
- Implementing AWS Secrets Manager
- Configuring Security Groups
- Designing secure VPC networking
- Building production-ready cloud infrastructure

---

# 🛠️ Tech Stack

- AWS EC2
- Amazon RDS MySQL
- Application Load Balancer
- Auto Scaling
- AWS Secrets Manager
- Amazon VPC
- Security Groups

---

# 👩‍💻 Author

**Anchal Pathania**

Cloud & Data Engineering Enthusiast

GitHub: https://github.com/anchalpathania26

---

⭐ If you found this project interesting, feel free to star the repository.
