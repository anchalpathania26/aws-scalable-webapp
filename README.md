# 🚀 AWS Scalable Web Application

> A production-style, highly available, auto-scaling 3-tier web application deployed on Amazon Web Services (AWS) following cloud architecture best practices.

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![EC2](https://img.shields.io/badge/EC2-Compute-blue)
![RDS](https://img.shields.io/badge/RDS-MySQL-green)
![ALB](https://img.shields.io/badge/Application%20Load%20Balancer-Red)
![Auto Scaling](https://img.shields.io/badge/Auto%20Scaling-Enabled-success)

---

# 📖 Project Overview

This project demonstrates the deployment of a **highly available, scalable, and secure web application** on **Amazon Web Services (AWS)**.

The application is deployed using a **3-tier architecture**, where incoming traffic is distributed through an **Application Load Balancer (ALB)** to EC2 instances managed by an **Auto Scaling Group**, while application data is securely stored in **Amazon RDS MySQL**.

The project focuses on cloud architecture principles including:

- High Availability
- Scalability
- Fault Tolerance
- Secure Networking
- Cost Optimization
- Infrastructure Best Practices

This project was completed as part of the **AWS Academy Cloud Architecting Capstone**.

---

# 🌐 Application Preview

The application is successfully deployed on AWS and accessible through an **Application Load Balancer**.

> **Replace the screenshot below with your application's homepage screenshot.**

![Application Homepage](screenshots/application-home.png)

---

# 🏗️ Solution Architecture

The application follows a classic **3-tier cloud architecture**.

```
                Internet
                    │
                    ▼
        Application Load Balancer
                    │
      ┌─────────────┴─────────────┐
      │                           │
   EC2 Instance               EC2 Instance
      │                           │
      └─────────────┬─────────────┘
                    │
            Auto Scaling Group
                    │
                    ▼
             Amazon RDS MySQL
```

📄 Detailed architecture documentation is available in:

- `docs/Architektur.pdf`

---

# ☁️ AWS Services Used

| Service | Purpose |
|----------|----------|
| Amazon EC2 | Hosts the web application |
| Application Load Balancer | Distributes incoming traffic |
| Auto Scaling Group | Automatically scales EC2 instances |
| Amazon RDS MySQL | Managed relational database |
| AWS Secrets Manager | Secure database credentials |
| Amazon VPC | Network isolation |
| Security Groups | Network security |
| Launch Template | EC2 configuration |

---

# ✨ Key Features

- Highly Available Architecture
- Auto Scaling based on demand
- Load Balanced Web Traffic
- Secure Database Connectivity
- Secrets stored in AWS Secrets Manager
- Managed MySQL Database
- Fault Tolerant Infrastructure
- Production-style AWS Deployment

---

# 📂 Repository Structure

```
aws-scalable-webapp/
│
├── docs/
│   ├── Architektur.pdf
│   ├── pricing.pdf
│   └── Cloud Computing - Project Plan Presentation.pdf
│
├── screenshots/
│   ├── application-home.png
│   ├── StudentRecordsVPC.png
│   ├── alb.png
│   ├── app-working.png
│   ├── asg-healthy.png
│   ├── instances.png
│   ├── launch-template.png
│   ├── Mydbsecret.png
│   ├── rds-data.png
│   ├── rds-database.png
│   ├── security-groups.png
│   └── target-group.png
│
└── README.md
```

---

# 📸 Infrastructure Screenshots

## 🌐 Application

![Application](screenshots/application-home.png)

---

## Amazon VPC

![VPC](screenshots/StudentRecordsVPC.png)

---

## Application Load Balancer

![ALB](screenshots/alb.png)

---

## Auto Scaling Group

![Auto Scaling](screenshots/asg-healthy.png)

---

## Running EC2 Instances

![Instances](screenshots/instances.png)

---

## Launch Template

![Launch Template](screenshots/launch-template.png)

---

## AWS Secrets Manager

![Secrets Manager](screenshots/Mydbsecret.png)

---

## Amazon RDS Database

![RDS](screenshots/rds-database.png)

---

## Database Records

![Database](screenshots/rds-data.png)

---

## Security Groups

![Security Groups](screenshots/security-groups.png)

---

## Target Group

![Target Group](screenshots/target-group.png)

---

# 🔐 Security

The infrastructure follows AWS security best practices.

- Private MySQL database
- Security Groups controlling inbound and outbound traffic
- Database credentials stored in AWS Secrets Manager
- Public access only through the Application Load Balancer
- Network isolation using Amazon VPC

---

# 📈 Scalability & High Availability

The application is designed to automatically adapt to changing workloads.

Features include:

- Automatic instance provisioning
- Automatic instance termination
- Health checks using Application Load Balancer
- Traffic distribution across healthy EC2 instances
- Improved availability and resilience

---

# 💰 Cost Optimization

The architecture minimizes unnecessary cloud costs by using:

- Auto Scaling to reduce idle resources
- Managed database service (Amazon RDS)
- Elastic Load Balancer
- AWS Academy Lab environment

Detailed pricing estimation is available in:

📄 `docs/pricing.pdf`

---

# 📚 Project Documentation

Additional project documentation is available in the **docs** folder.

Included documents:

- Architecture Design
- Project Presentation
- Pricing Estimation

---

# 🎯 Learning Outcomes

This project provided hands-on experience with:

- Designing scalable cloud architectures
- Deploying EC2 instances
- Configuring Auto Scaling Groups
- Building Application Load Balancers
- Managing Amazon RDS MySQL
- Implementing AWS Secrets Manager
- Configuring Security Groups
- Working with Amazon VPC
- Deploying production-style cloud infrastructure

---

# 🛠️ Technology Stack

- Amazon EC2
- Amazon RDS MySQL
- Application Load Balancer
- Auto Scaling
- AWS Secrets Manager
- Amazon VPC
- Security Groups
- Git
- GitHub

---

# 👩‍💻 Author

**Anchal Pathania**

Cloud | Data Engineering | AWS Enthusiast

GitHub: **https://github.com/anchalpathania26**

---

## ⭐ If you found this project useful, feel free to star the repository!
