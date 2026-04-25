# AWS Route 53 Failover Routing (Disaster Recovery)

## Project Overview

This project demonstrates how to implement **failover routing using AWS Route 53** to achieve disaster recovery.

Traffic is automatically redirected to a secondary server when the primary server becomes unavailable.

---

## Project Goal

* Implement automatic failover
* Ensure high availability across regions
* Handle real-world server failures
* Learn DNS-based disaster recovery

---

##  Architecture

User → Route 53 → Primary EC2 (Mumbai)
              ↓ (Failure)
      Secondary EC2 (Singapore)

---

## Technologies Used

* AWS EC2
* AWS Route 53
* Nginx
* DNS

---

## Implementation Steps

### 1️) Launch EC2 Instances

* Primary: Mumbai (ap-south-1)
* Secondary: Singapore (ap-southeast-1)

---

### 2️) Configure Web Servers

#### Primary Server

```bash id="1v2wbo"
echo "Hi i am from mumbai server" | sudo tee /usr/share/nginx/html/index.html
```

<img width="1074" height="302" alt="Screenshot 2026-04-25 071153" src="https://github.com/user-attachments/assets/4b7491e9-050a-4b13-b3d5-9ff64b4231c9" />


#### Secondary Server

```bash id="pdwpxb"
echo "Hi i am from Singapore" | sudo tee /usr/share/nginx/html/index.html
```
<img width="1309" height="316" alt="Screenshot 2026-04-25 071202" src="https://github.com/user-attachments/assets/a32e4438-e548-4c46-ada0-101e5d42b8a2" />

---

### 3️) Create Health Check

* Endpoint: Primary EC2 Public IP
* Protocol: HTTP
* Path: `/`

<img width="1881" height="487" alt="Screenshot 2026-04-25 071908" src="https://github.com/user-attachments/assets/680c9aed-2b71-439c-bfa5-88f53965add0" />

---

### 4️) Create Failover Records

#### Primary Record

* Type: A
* Value: Primary EC2 IP
* Routing Policy: Failover
* Failover Type: PRIMARY
* Attach Health Check

#### Secondary Record

* Type: A
* Value: Secondary EC2 IP
* Routing Policy: Failover
* Failover Type: SECONDARY

<img width="982" height="754" alt="Screenshot 2026-04-25 071757" src="https://github.com/user-attachments/assets/60e6e059-ee90-4d91-9f7a-dbaea029291e" />

---

### 5️) Test Normal Flow

```id="d8e2fc"
http://yourdomain.com
```

Output:
PRIMARY SERVER 
<img width="731" height="328" alt="Screenshot 2026-04-25 071839" src="https://github.com/user-attachments/assets/a47e3392-afda-46f1-b034-f8f005c2e70a" />

---

### 6️) Simulate Failure

* Stop Primary EC2 instance
* Wait 30–60 seconds

---

### 7️) Test Failover

```id="iwfcn2"
http://yourdomain.com
```

Output:
SECONDARY SERVER
<img width="982" height="325" alt="Screenshot 2026-04-25 072456" src="https://github.com/user-attachments/assets/72398025-f40a-4a7c-8898-f61debbeaf05" />

---

## Key Learnings

* Route 53 health checks
* Failover routing policy
* Disaster recovery strategy
* Multi-region architecture

---


## Common Mistakes

* Incorrect health check path
* Security group blocking HTTP
* Not waiting for health check failure
* Deploying both servers in same region

---


## 👨‍💻 Author

Dhinakar M
