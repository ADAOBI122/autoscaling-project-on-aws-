# 🚀 Secure Web Application Deployment on AWS

## With Load Balancing and Auto Scaling

---

## 📌 Project Overview

This project demonstrates how to design and deploy a **highly available, scalable web application** on AWS.
 The architecture ensures that the application:

* Handles multiple users efficiently
* Does not rely on a single server
* Automatically scales based on demand
* Distributes traffic evenly across servers

---

## 🎯 Objectives

By completing this project, I was able to:

* Launch and configure EC2 instances using a Launch Template
* Set up a Target Group to manage  servers
* Configure an Application Load Balancer to distribute traffic
* Implement an Auto Scaling Group to automatically manage instances
* Understand how traffic flows through AWS infrastructure

---

## 🧱 Architecture Summary

The system consists of:

* Launch Template (defines instance configuration)
* Auto Scaling Group (creates and manages instances)
* Target Group (keeps and tracks healthy instances)
* Application Load Balancer (routes user traffic within servers)

### 🔄 Traffic Flow

```
User → Load Balancer →  EC2 Instances → Target Group 
```

---

## ⚙️ Step-by-Step Implementation

---

## 1️⃣ Creating a Launch Template

### Purpose:

Defines how EC2 instances should be created.

### Configuration:

* **AMI**: Ubuntu Server 24.04 LTS
* **Instance Type**: t3.micro
* **Key Pair**: Created `.pem` file for SSH access
* **Security Group**:

  * HTTP (Port 80) → 0.0.0.0/0
  * SSH (Port 22) → My IP

### User Data Script:

```bash
#!/bin/bash
apt update -y
apt install -y apache2

systemctl start apache2
systemctl enable apache2

echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

### Explanation:

* Installs Apache web server
* Starts the service
* Displays the hostname to identify each instance

---

## 2️⃣ Creating a Target Group

### Purpose:

Acts as a **list of EC2 instances** that the Load Balancer will send traffic to.

### Configuration:

* **Target Type**: Instances
* **Protocol**: HTTP
* **Port**: 80
* **Health Check Path**: `/`

### Key Concept:

* Instances are automatically registered in target group  when it is attached Auto Scaling Group
* Health checks ensure only healthy servers receive traffic

---

## 3️⃣ Creating an Application Load Balancer

### Purpose:

Distributes incoming user traffic across multiple EC2 instances.

### Configuration:

* **Scheme**: Internet-facing
* **Listener**: HTTP (Port 80)
* **Availability Zones**: Selected at least two (for high availability)
* **Security Group**:

  * Allowed HTTP (Port 80) from anywhere

### Target Group:

* Attached the previously created Target Group

---

## 4️⃣ Creating Auto Scaling Group

### Purpose:

Automatically creates, maintains, and scales EC2 instances.

### Configuration:

* **Launch Template**: Selected previously created template
* **VPC**: Default
* **Subnets**: Selected multiple (e.g., two Availability Zones)
* **Load Balancer**: Attached via Target Group

### Capacity Settings:

* **Minimum**: 2
* **Desired**: 2
* **Maximum**: 4

### Availability Zone Distribution:

* Selected **Balanced best effort**

---

## 🧠 Key Concept:

The Auto Scaling Group:

* Creates EC2 instances
* Automatically registers them in the Target Group
* Replaces unhealthy instances
* Scales based on demand

---

## 5️⃣ Security Group Configuration

### Inbound Rules:

| Type | Port | Source    |
| ---- | ---- | --------- |
| HTTP | 80   | 0.0.0.0/0 |
| SSH  | 22   | My IP     |

### Outbound Rules:

* Default (allow all traffic)

---

## 6️⃣ Testing the Application

### Steps:

1. Retrieved Load Balancer DNS name
2. Opened it in browser:

   ```
   http://<load-balancer-dns>
   ```
3. Refreshed multiple times

### Result:

* Different responses observed:

  ```
  Hello from ip-172-31-x-x
  Hello from ip-172-31-y-y
  ```

### Conclusion:

* Load Balancer successfully distributed traffic
* Multiple EC2 instances were working

---

## 🔄 System Workflow Explanation

1. User sends request via browser
2. Load Balancer receives request
3. Load Balancer checks Target Group
4. Selects a healthy EC2 instance
5. Instance processes request and responds

---

## 🧩 Key Learnings

* Launch Template is a blueprint (not a server)
* Auto Scaling Group creates and manages instances
* Target Group maintains list of healthy instances
* Load Balancer distributes traffic efficiently

---

## 🧹 Cleanup

To avoid unnecessary charges:

* Deleted Auto Scaling Group
* Deleted Load Balancer
* Terminated EC2 instances
* Removed Target Group

---

## 🎯 Conclusion

This project successfully demonstrated how to build a **scalable, fault-tolerant web application** using AWS services.

The system ensures:

* High availability
* Load distribution
* Automatic scaling
* Improved reliability


