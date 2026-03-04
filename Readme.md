# ?? EC2 Instance Launch Project

## ?? Project Title
Launch an EC2 Instance and Host a Website on AWS

---

## ?? Project Description
This project demonstrates how to launch an Amazon EC2 instance, configure security and networking, and deploy a live website using a web server. It covers core AWS concepts such as *AMI, instance types, security groups, SSH access, and public IP usage*.

---

## ?? Objectives
- Launch an EC2 instance using Amazon Linux
- Configure Security Groups and networking
- Connect to EC2 using SSH
- Install and configure a web server
- Deploy and access a live website

---

## ??? Services Used
- Amazon EC2
- Amazon VPC
- Security Groups
- Amazon Linux AMI
- Elastic IP (optional)

---

## ??? Project Architecture
![screenshort-1](./img/spotwebarch.png)

## ?? Prerequisites
- AWS Free Tier Account
- Basic Linux commands
- SSH client (Terminal / PuTTY)
- Internet connection

---

## ?? Steps to Launch EC2 Instance

### 1?? Launch EC2 Instance
- Login to AWS Console
- Navigate to EC2 ? Launch Instance

![screenshort-2](./img/Screenshot%202025-12-13%20145051.png)

- Select *Amazon Linux 2023 AMI*
- Choose *t2.micro (Free Tier eligible)*

![screenshort-3](./img/Screenshot%202025-12-13%20145208.png)
---

### 2?? Configure Key Pair
- Create a new key pair
- Download .pem file
- Keep it secure for SSH access

![screenshort-4](./img/Screenshot%202025-12-13%20145301.png)

![screenshort-5](./img/Screenshot%202025-12-13%20145415.png)
---

### 3?? Configure Security Group
Allow inbound traffic:

| Type | Port | Source |
|----|----|----|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere |
| HTTPS | 443 | Anywhere |

---

### 4?? Launch the Instance
- Review settings

![screenshort-6](./img/Screenshot%202025-12-13%20145415.png)

- Click *Launch Instance*

![screenshort-7](./img/Screenshot%202025-12-13%20145442.png)

- Wait until instance state becomes *Running*

![screenshort-8](./img/Screenshot%202025-12-13%20145529.png)


---

### ?? Summary
Launching an EC2 instance involves creating a virtual server on AWS to run applications or host services. The process includes selecting an Amazon Machine Image (AMI), choosing an appropriate instance type, configuring networking and security groups, creating a key pair for secure access, and launching the instance. Once running, users can connect to the instance using SSH or RDP, install required software, and deploy applications.

This process provides a scalable, secure, and cost-effective compute environment in the cloud and forms the foundation of many AWS solutions such as web hosting, application deployment, and DevOps workflows.


## ????? Author

Sakshi Tayade
*AWS / Cloud Engineer (Fresher)*


