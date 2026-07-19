# AWS Custom VPC Web Hosting Project

## 📖 Project Overview

This project demonstrates how to build a custom AWS networking environment, launch an Amazon EC2 instance, and host a simple HTML webpage using the Apache Web Server.

The project covers the complete process of creating a custom Virtual Private Cloud (VPC), configuring networking components, securely connecting to an EC2 instance, installing Apache, and deploying a static website.

---

# 🎯 Project Objectives

- Create a Custom VPC
- Create a Public Subnet
- Create and Attach an Internet Gateway
- Configure a Route Table
- Associate the Route Table with the Public Subnet
- Launch an Amazon EC2 Instance
- Configure Security Groups
- Connect to EC2 using MobaXterm (SSH)
- Install Apache HTTP Server
- Host a Static HTML Website

---

# 🏗️ Architecture

```
                Internet
                    │
                    ▼
         Internet Gateway (IGW)
                    │
                    ▼
              Custom AWS VPC
                    │
                    ▼
             Public Subnet
                    │
                    ▼
            Amazon EC2 Instance
                    │
                    ▼
         Apache HTTP Web Server
                    │
                    ▼
              Static HTML Website
```

---

# 🛠️ AWS Services Used

- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table
- Security Group
- Amazon EC2
- Apache HTTP Server

---

# 💻 Technologies Used

- HTML
- CSS
- Linux
- Apache HTTP Server
- AWS Management Console

---

# 📂 Project Structure

```
AWS-VPC-EC2-Website-Hosting
│
├── screenshots
│   ├── 01-Custom-VPC-Created.png
│   ├── 02-Public-Subnet-Created.png
│   ├── 03-Internet-Gateway-Created.png
│   ├── 04-Internet-Gateway-Attached.png
│   ├── 05-Route-Table-Created.png
│   ├── 06-Route-Table-Listed.png
│   ├── 07-Default-Route-Configured.png
│   ├── 08-Route-Table-Associated-with-Public-Subnet.png
│   ├── 09-Security-Group-Created.png
│   ├── 10-EC2-Instance-Running.png
│   ├── 11-EC2-SSH-Connection-MobaXterm.png
│   ├── 12-Apache-Web-Server-Installed.png
│   └── 13-Website-Hosted-on-EC2.png
│
├── source-code
│   └── index.html
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 Implementation Steps

1. Created a Custom VPC
2. Created a Public Subnet
3. Created and Attached an Internet Gateway
4. Configured a Route Table
5. Associated the Route Table with the Public Subnet
6. Created a Security Group
7. Launched an Amazon EC2 Instance
8. Connected to the EC2 Instance using MobaXterm (SSH)
9. Installed Apache HTTP Server
10. Hosted a Static HTML Website
11. Verified Website Accessibility

---

# 📸 Project Screenshots

## Networking

- Custom VPC Created
- Public Subnet Created
- Internet Gateway Created
- Internet Gateway Attached
- Route Table Created
- Route Table Listed
- Route Table Associated with Public Subnet

## Compute

- Security Group Created
- EC2 Instance Running
- SSH Connection using MobaXterm

## Deployment

- Apache Web Server Installed
- Website Hosted Successfully

---

# 🎓 Skills Demonstrated

- AWS Networking Fundamentals
- Amazon VPC Configuration
- Public Subnet Configuration
- Internet Gateway Setup
- Route Table Configuration
- Security Group Configuration
- Amazon EC2 Deployment
- Linux Administration
- SSH Remote Access
- Apache Web Server Installation
- Static Website Hosting

---

# 📌 Learning Outcomes

After completing this project, I learned how to:

- Design a custom AWS network
- Deploy cloud infrastructure
- Configure internet connectivity within a VPC
- Launch and manage Amazon EC2 instances
- Install and manage Apache Web Server
- Host a static website on AWS

---

# 🔮 Future Improvements

- Add HTTPS using AWS Certificate Manager
- Configure an Application Load Balancer
- Enable Auto Scaling
- Monitor the instance using Amazon CloudWatch
- Automate deployment using AWS CloudFormation or Terraform

---

# 👨‍💻 Author

**Mohansai**

Full Stack Developer | AWS Cloud Learner

GitHub: https://github.com/YOUR_GITHUB_USERNAME

---

# 📄 License

This project is licensed under the MIT License.