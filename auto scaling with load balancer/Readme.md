# Auto Scaling Group with Application Load Balancer (AWS)

##  Project Description
This project demonstrates the use of **AWS Auto Scaling Groups (ASG)** integrated with an **Application Load Balancer (ALB)** to manage traffic efficiently.  
Separate environments are created for **Home**, **Laptop**, and **Mobile** users using **individual launch templates, auto scaling groups, target groups, and scaling policies**.

Each environment follows a different scaling strategy:
- **Home** → Dynamic Scaling
- **Laptop** → Scheduled Scaling
- **Mobile** → Static Scaling


##  Architecture Overview
- 3 Launch Templates (Home, Laptop, Mobile)
- 3 Auto Scaling Groups
- 3 Target Groups
- 1 Application Load Balancer
- Apache Web Server installed using user data scripts
- Path-based routing via ALB


##  Scaling Strategy Details

### Home – Dynamic Scaling
- Automatically scales EC2 instances based on CPU utilization
- Suitable for unpredictable traffic patterns

### Laptop – Scheduled Scaling
- Instances scale up and down at fixed times
- Suitable for predictable workloads

### Mobile – Static Scaling
- Fixed number of EC2 instances
- Suitable for constant traffic load

---

##  AWS Services Used
- Amazon EC2
- Launch Templates
- Auto Scaling Groups
- Application Load Balancer
- Target Groups
- Amazon CloudWatch

---

##  Step-by-Step Implementation

### Step 1: Create Launch Templates
Create three launch templates using Amazon Linux AMI:
- Home Launch Template
- Laptop Launch Template
- Mobile Launch Template

Attach the respective shell scripts in **User Data** and allow HTTP (port 80) in the security group.

[![Screenshot-2026-01-05-at-3-59-06-PM.png](https://i.postimg.cc/RFBc5fqW/Screenshot-2026-01-05-at-3-59-06-PM.png)](https://postimg.cc/5HsH8XBJ)

---

### Step 2: Create Auto Scaling Groups
Create three Auto Scaling Groups and attach them to their respective launch templates:
- Home ASG
- Laptop ASG
- Mobile ASG

[![Screenshot-2026-01-05-at-4-13-42-PM.png](https://i.postimg.cc/sDnZz9rk/Screenshot-2026-01-05-at-4-13-42-PM.png)](https://postimg.cc/jL7jQfCc)
---

### Step 3: Configure Scaling Policies
- **Home ASG**: Configure **Dynamic Scaling** using CPU utilization
- **Laptop ASG**: Configure **Scheduled Scaling** with predefined time intervals
- **Mobile ASG**: Configure **Static Scaling** with fixed desired capacity

[![Shedule-action2026-01-05-at-4-22-48-PM.png](https://i.postimg.cc/Nf7LG8vV/Shedule-action2026-01-05-at-4-22-48-PM.png)](https://postimg.cc/F7zhDLRg)
---

### Step 4: Create Target Groups
Create three target groups:
- Home Target Group
- Laptop Target Group
- Mobile Target Group

Attach each target group to its corresponding Auto Scaling Group.

---

### Step 5: Create Application Load Balancer
- Create an **Application Load Balancer**
- Configure listener on **HTTP (port 80)**
- Attach all target groups to the ALB

[![lb2026-01-05-at-4-46-59-PM.png](https://i.postimg.cc/hPfsmGpf/lb2026-01-05-at-4-46-59-PM.png)](https://postimg.cc/3dQ253MT)

---

### Step 6: Configure Listener Rules
Set path-based routing rules:
- `/` → Home Target Group
- `/laptop/*` → Laptop Target Group
- `/mobile/*` → Mobile Target Group

---

### Step 7: Test the Setup
Use the ALB DNS name:
- Home Page → `http://<ALB-DNS>/`
- Laptop Page → `http://<ALB-DNS>/laptop/`
- Mobile Page → `http://<ALB-DNS>/mobile/`

Each page displays the hostname, proving load balancing and scaling.

---

##  User Data Shell Scripts

### Home Launch Template
```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html
```

---

### Mobile Launch Template
```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>This is Mobile page $(hostname -f)</h1>" > /var/www/html/index.html
```

### Laptop Launch Template
```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mkdir /var/www/html/laptop
echo "<h1>This is laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```
---

### Key Features

- High availability and fault tolerance
- Automatic and scheduled scaling
- Efficient traffic distribution
- Device-based traffic management
- Cost-optimized infrastructure

---

### Future Enhancements

- Enable HTTPS with SSL certificates
- Add advanced CloudWatch monitoring
- Implement CI/CD pipeline
- Add health-based scaling policies

---

### Conclusion

This project demonstrates a real-world AWS architecture using **Auto Scaling Groups** with different scaling strategies and an **Application Load Balancer**. It ensures scalability, reliability, and efficient resource utilization for different traffic patterns.