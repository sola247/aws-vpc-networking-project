# AWS VPC Networking Infrastructure Project

## Overview

This project demonstrates the creation of a custom Amazon Virtual Private Cloud (VPC) environment from scratch. The goal was to understand how AWS networking components work together to provide internet connectivity to cloud resources while maintaining a structured and secure network design.

Rather than relying on the default VPC provided by AWS, I created and configured my own VPC, public subnet, route table, and internet gateway, then validated the configuration using an EC2 instance and Apache web server.

This repository serves both as a portfolio project and as a learning reference for anyone beginning their AWS networking journey.

---

# Architecture

```text
Internet
    │
    ▼
Internet Gateway
    │
    ▼
Route Table
    │
    ▼
Public Subnet
    │
    ▼
EC2 Instance
```

---

# Learning Objectives

By completing this project, I aimed to understand:

* What a VPC is and why organizations use it
* How subnets segment cloud networks
* The purpose of an Internet Gateway
* How Route Tables control network traffic
* How Security Groups regulate access
* How EC2 instances communicate with the internet

---

# AWS Services Used

| Service            | Purpose                               |
| ------------------ | ------------------------------------- |
| Amazon VPC         | Creates an isolated virtual network   |
| Public Subnet      | Hosts internet-accessible resources   |
| Internet Gateway   | Enables internet connectivity         |
| Route Tables       | Direct network traffic                |
| Security Groups    | Control inbound and outbound traffic  |
| Amazon EC2         | Used to validate network connectivity |
| Apache HTTP Server | Used to verify successful deployment  |

---

# Step 1 – Create a Custom VPC

A custom VPC was created using a private IPv4 address range.

### Configuration

```text
VPC CIDR Block: 10.0.0.0/16
DNS Resolution: Enabled
DNS Hostnames: Enabled
```

### Why?

A VPC acts as a private network inside AWS. It allows cloud resources to communicate securely while giving administrators full control over networking configuration.

---

# Step 2 – Create a Public Subnet

A public subnet was created inside the VPC.

### Configuration

```text
Subnet CIDR Block: 10.0.1.0/24
Availability Zone: us-east-2a
Auto Assign Public IP: Enabled
```

### Why?

Resources inside this subnet can receive public IP addresses and communicate with the internet once routing is configured.

---

# Step 3 – Create and Attach an Internet Gateway

An Internet Gateway (IGW) was created and attached to the VPC.

### Why?

Without an Internet Gateway, resources inside the VPC cannot communicate with the public internet.

The Internet Gateway acts as the bridge between AWS resources and the outside world.

---

# Step 4 – Configure Route Tables

A route table was configured and associated with the public subnet.

### Routes Added

```text
10.0.0.0/16 → local
0.0.0.0/0 → Internet Gateway
```

### Why?

The local route allows communication within the VPC.

The default route (0.0.0.0/0) sends internet-bound traffic to the Internet Gateway.

Without this route, the subnet would remain isolated.

---

# Step 5 – Launch an EC2 Instance

An Amazon Linux EC2 instance was launched inside the public subnet.

### Configuration

```text
Instance Type: t3.micro
Operating System: Amazon Linux 2023
Subnet: public-subnet-1
Public IP: Enabled
```

### Why?

The EC2 instance was used to validate that the networking infrastructure was functioning correctly.

---

# Step 6 – Install Apache Web Server

After connecting to the instance using EC2 Instance Connect, Apache was installed.

### Commands Used

```bash
sudo dnf install httpd -y

sudo systemctl start httpd

sudo systemctl enable httpd
```

A simple test page was created.

```bash
echo "<h1>AWS VPC Networking Project Successful</h1>" | sudo tee /var/www/html/index.html
```

---

# Validation Performed

### Apache Service Status

```bash
sudo systemctl status httpd
```

### Connectivity Test

```bash
curl localhost
```

Expected Output:

```html
<h1>AWS VPC Networking Project Successful</h1>
```

This confirmed that:

* Apache was running
* The EC2 instance was functioning correctly
* The networking configuration supported successful deployment

---

# Project Screenshots

### Infrastructure Validation

Sensitive identifiers have been masked before publication.

---

# Lessons Learned

Through this project I gained practical experience with:

* Designing custom AWS networks
* Configuring public subnets
* Understanding route table behavior
* Implementing internet connectivity
* Launching and validating EC2 resources
* Installing and managing Linux web servers
* Troubleshooting AWS networking issues

---

# Cost Management

After validation was completed:

* The test EC2 instance was terminated
* Unused resources were reviewed
* Ongoing AWS costs were minimized

This reflects a cloud engineering best practice: build, validate, document, and remove unnecessary resources.

---

# Skills Demonstrated

* AWS VPC Design
* Cloud Networking
* Route Table Configuration
* Internet Gateway Configuration
* EC2 Administration
* Linux Administration
* Apache Web Server Deployment
* Infrastructure Troubleshooting
* Technical Documentation

---

# Author

**Sola Samuel Ogunleye**
<img width="1800" height="1180" alt="aws_vpc_networking_portfolio_collage" src="https://github.com/user-attachments/assets/a826b486-ca63-4496-9f3e-65b1356656c7" />
