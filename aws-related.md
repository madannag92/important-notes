# ☁️ AWS Architecture, Networking & Security Guide

A structured reference covering AWS 3-tier architecture, load balancing, VPC security, private S3 connectivity, IAM policies, and interview Q&As.

## 📑 Table of Contents

- [📜 Recommended Resource: AWS Shell Scripting](#-recommended-resource-aws-shell-scripting)
- [🏗️ AWS 3-Tier Architecture](#%EF%B8%8F-aws-3-tier-architecture)
- [⚖️ Load Balancing & Microservices Routing](#%EF%B8%8F-load-balancing--microservices-routing)
  - [Load Balancer vs. Cloud NAT Gateway](#load-balancer-vs-cloud-nat-gateway)
  - [Load Balancing Across 2 Availability Zones](#load-balancing-across-2-availability-zones)
  - [ALB vs. NLB Feature Comparison](#alb-vs-nlb-feature-comparison)
  - [ALB vs. API Gateway + ALB for Microservices](#alb-vs-api-gateway--alb-for-microservices)
  - [AWS Load Balancer Interview Questions (Top 10)](#aws-load-balancer-interview-questions-top-10)
- [🛡️ VPC Networking & S3 Security](#%EF%B8%8F-vpc-networking--s3-security)
  - [Security Groups vs. Network ACLs (NACLs)](#security-groups-vs-network-acls-nacls)
  - [Private VPC-to-S3 Communication (VPC Endpoints)](#private-vpc-to-s3-communication-vpc-endpoints)
  - [Sample S3 Bucket Policy: Restrict to a VPC Endpoint](#sample-s3-bucket-policy-restrict-to-a-vpc-endpoint)
- [🔐 AWS IAM: Inline vs. Managed Policies](#-aws-iam-inline-vs-managed-policies)

---

## 📜 Recommended Resource: AWS Shell Scripting

| Repository | Focus |
| :--- | :--- |
| **[swoodford/aws](https://github.com/swoodford/aws)** | Practical shell (`sh`) scripting examples and automation utilities for managing AWS resources via the CLI. |

---

## 🏗️ AWS 3-Tier Architecture

3-Tier Architecture is a classic cloud design pattern that separates an application into three logical layers—each with distinct responsibilities—to improve scalability, security, and maintainability.

### 1. Presentation Layer (Front-End)
* **Purpose:** Handles the user interface and client-side logic.
* **AWS Services:**
  * **Amazon S3:** Static website hosting.
  * **Amazon CloudFront:** Content Delivery Network (CDN) for low-latency global delivery.
  * **Elastic Load Balancer (ELB):** Distributes incoming traffic across web servers.
  * **Amazon EC2 / AWS Elastic Beanstalk:** Hosts dynamic web applications.
* **Architecture & Security Practices:**
  * **Public Subnet:** Place load balancers or public-facing web servers in public subnets.
  * **AWS WAF:** Protect against common web exploits such as SQL injection and Cross-Site Scripting (XSS).
  * **TLS/SSL:** Provision and attach certificates via **AWS Certificate Manager (ACM)** to enforce HTTPS.

### 2. Application Layer (Business Logic)
* **Purpose:** Processes incoming requests, executes business rules, and communicates with the database.
* **AWS Services:**
  * **Amazon EC2:** Compute instances running application servers.
  * **AWS Lambda:** Event-driven serverless compute for backend logic.
  * **AWS Elastic Beanstalk:** Managed application deployment and scaling.
* **Architecture & Security Practices:**
  * **Private Subnet:** Isolate application servers from direct internet access.
  * **Security Groups:** Allow inbound traffic exclusively from the Presentation Layer (e.g., the ELB Security Group).
  * **IAM Roles:** Assign least-privilege roles so compute instances can securely access required AWS services without hardcoded credentials.

### 3. Data Layer (Database)
* **Purpose:** Stores, manages, and retrieves persistent application data.
* **AWS Services:**
  * **Amazon RDS:** Managed relational databases (MySQL, PostgreSQL, SQL Server, etc.).
  * **Amazon Aurora:** High-performance, cloud-native relational database.
  * **Amazon DynamoDB:** Serverless NoSQL key-value and document database.
  * **Amazon ElastiCache:** In-memory caching (Redis/Memcached) to reduce database load and latency.
* **Architecture & Security Practices:**
  * **Private Subnet:** Never place databases in a public subnet.
  * **Security Groups:** Allow inbound traffic strictly from the Application Layer.
  * **Encryption:** Enable encryption at rest (AWS KMS) and TLS encryption in transit.
  * **Backup & Recovery:** Configure RDS automated backups, Multi-AZ failover, and manual snapshots.

---

## ⚖️ Load Balancing & Microservices Routing

### Load Balancer vs. Cloud NAT Gateway

| Feature | Elastic Load Balancer (ELB) | Cloud NAT Gateway |
| :--- | :--- | :--- |
| **Traffic Direction** | **Inbound** (distributes external/internal client requests to targets) | **Outbound** (enables private instances to initiate internet requests) |
| **Primary Purpose** | Traffic distribution, redundancy, and high availability | Secure internet access for updates/patches without exposing instances |
| **Network Layer** | Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS) | Network Address Translation (Layer 3/4) |
| **Inbound Exposure** | Exposes endpoints to receive traffic | Blocks unsolicited inbound connections from the internet |

---

### Load Balancing Across 2 Availability Zones

Both **Application Load Balancer (ALB)** and **Network Load Balancer (NLB)** support Multi-AZ deployments and distribute traffic across two or more Availability Zones for high availability. Choose based on workload requirements:

* **Application Load Balancer (ALB):** Preferred for web applications, microservices, and HTTP/HTTPS traffic requiring content-based routing.
* **Network Load Balancer (NLB):** Preferred for TCP/UDP traffic, static IP requirements, and ultra-low-latency, high-throughput workloads.

---

### ALB vs. NLB Feature Comparison

| Feature | ALB (Application Load Balancer) | NLB (Network Load Balancer) |
| :--- | :--- | :--- |
| **OSI Layer** | Layer 7 (Application) | Layer 4 (Transport) |
| **Protocols Supported** | HTTP, HTTPS, gRPC | TCP, UDP, TLS |
| **Routing Capabilities** | Host, path, and HTTP header-based routing | IP and port-based routing (no packet inspection) |
| **Target Types** | EC2 instances, IP addresses, AWS Lambda | EC2 instances, IP addresses, ALB |
| **Static IP Support** | No (can place an NLB in front of an ALB for static IPs) | Yes (supports Elastic IPs per AZ) |
| **Latency** | Low (ideal for standard web and API workloads) | Ultra-low (built for millions of requests/sec) |
| **TLS Termination** | Yes | Yes |
| **WebSocket / gRPC** | Native support | TCP passthrough only |
| **Client IP Preservation** | Via `X-Forwarded-For` HTTP header | Native source IP preservation |
| **AWS WAF Integration** | Yes | No |
| **Built-in Authentication** | Yes (OIDC, SAML, Amazon Cognito) | No |
| **Ideal Use Cases** | Microservices, REST/gRPC APIs, complex web apps | Real-time gaming, IoT, financial/TCP workloads |
| **Pricing Model** | Higher base/LCU cost due to Layer 7 features | Lower base cost; scales by connection/bandwidth |

---

### ALB vs. API Gateway + ALB for Microservices

In a microservices architecture, an **ALB** routes traffic to services based on URL paths. Adding **Amazon API Gateway** in front of the ALB depends on who consumes your APIs:

#### 🔒 Internal Microservices (VPC / Account Only)
If your APIs are consumed strictly by internal services within your VPC or AWS account, **use ALB alone** via its internal DNS endpoint.
* **Cost-Efficient:** Avoids per-request API Gateway charges and extra infrastructure layers.
* **Lower Latency:** Eliminates an extra network hop between internal services.
* **Simpler Architecture:** Reduces configuration overhead for internal traffic.

#### 🌍 External Microservices (Public / Partners / Mobile Apps)
If you expose APIs to external consumers, **combine API Gateway + ALB** to gain managed edge capabilities:
* **Security:** Built-in authentication and authorization (IAM, Cognito, Lambda authorizers, API keys).
* **Traffic Management:** Rate limiting, burst throttling, and usage quotas.
* **Transformation:** Request/response payload mapping and validation.
* **Observability:** Centralized per-stage logging, tracing, and CloudWatch metrics.

> **Key Takeaway:** Avoid API Gateway for purely internal microservice communication to save cost and latency; use API Gateway + ALB when exposing APIs externally that require throttling, auth, and quota management.

---

### AWS Load Balancer Interview Questions (Top 10)

**1. What are the different types of Load Balancers provided by AWS?**
* **Application Load Balancer (ALB):** Layer 7 load balancer for HTTP/HTTPS traffic with advanced routing.
* **Network Load Balancer (NLB):** Layer 4 load balancer for TCP/UDP traffic with ultra-low latency.
* **Classic Load Balancer (CLB):** Legacy generation load balancer for basic EC2-Classic workloads.

**2. When would you choose ALB over NLB or CLB?**
* Choose **ALB** when you need path-based or host-based HTTP routing, WebSockets, gRPC, AWS WAF integration, or AWS Lambda targets.
* Choose **NLB** when handling non-HTTP protocols (TCP/UDP), static IP requirements, or millions of concurrent connections with extreme low latency.

**3. What is a Target Group in ALB/NLB, and how does it work?**
* A **Target Group** is a logical grouping of backend resources (EC2 instances, ECS tasks, IP addresses, or Lambda functions) that receive traffic from a load balancer.
* **ALB** forwards requests to target groups based on Layer 7 listener rules (e.g., `/api/*`).
* **NLB** forwards connections to target groups based on IP protocol and port without inspecting application payloads.

**4. What is Cross-Zone Load Balancing?**
* Cross-Zone Load Balancing distributes incoming traffic evenly across all registered targets in **all enabled Availability Zones**, regardless of which AZ's load balancer node received the request. This prevents uneven traffic distribution when AZs have different numbers of healthy targets.

**5. What is SSL/TLS Termination, and how is it implemented in AWS ELB?**
* **SSL/TLS Termination** offloads encryption and decryption from backend application servers onto the load balancer, reducing backend CPU overhead.
* **Implementation:** Provision or import an SSL/TLS certificate in **AWS Certificate Manager (ACM)** and attach it to an HTTPS/TLS listener on the load balancer.

**6. How does AWS Auto Scaling integrate with Elastic Load Balancing (ELB)?**
* Auto Scaling groups attach directly to ELB Target Groups. When traffic spikes or drops, Auto Scaling launches or terminates EC2 instances and automatically registers or deregisters them with the Target Group—routing traffic only once health checks pass.

**7. How does path-based routing work in an Application Load Balancer?**
* ALB inspects the URL path in incoming HTTP/HTTPS requests and routes them to different Target Groups based on listener rules:
  * `/app1/*` → **Target Group 1**
  * `/app2/*` → **Target Group 2**

**8. How can you secure your Load Balancer?**
* Enforce **HTTPS** using ACM SSL/TLS certificates and redirect HTTP (port 80) to HTTPS (port 443).
* Restrict inbound traffic using **Security Groups** (for ALB).
* Attach **AWS WAF** to block SQL injection, XSS, and malicious bots.
* Place internal load balancers in **private subnets** with an internal scheme.

**9. What are health checks in Elastic Load Balancer, and how do they work?**
* ELB periodically sends test requests (e.g., `HTTP GET /health` or TCP handshakes) to each registered target. If a target fails consecutive checks, ELB marks it **unhealthy** and stops routing traffic to it until it passes health checks again.

**10. How do you monitor and troubleshoot issues with an AWS Load Balancer?**
* **Amazon CloudWatch:** Monitor metrics such as `RequestCount`, `TargetResponseTime`, `HealthyHostCount`, and `HTTPCode_ELB_5XX_Count`.
* **Access Logs:** Enable S3 access logging to inspect client IPs, request paths, latency, and status codes.
* **Target Health:** Check Target Group health status and Security Group/NACL rules when troubleshooting `502 Bad Gateway` or `504 Gateway Timeout` errors.

---

## 🛡️ VPC Networking & S3 Security

### Security Groups vs. Network ACLs (NACLs)

* **Security Groups** act as **stateful** virtual firewalls at the instance/ENI level—when inbound traffic is allowed, return outbound traffic is automatically permitted. They support **allow** rules only, and all rules are evaluated together.
* **Network ACLs (NACLs)** act as **stateless** firewalls at the subnet level—both inbound and outbound rules must be explicitly configured. They support both **allow** and **deny** rules and are evaluated sequentially by rule number (lowest to highest, first match wins).

| Feature | Security Group | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Level of Operation** | Instance / Elastic Network Interface (ENI) | Subnet |
| **Supported Rules** | Allow rules only | Both Allow and Deny rules |
| **Statefulness** | **Stateful** (return traffic auto-allowed) | **Stateless** (return traffic must be explicitly allowed) |
| **Rule Evaluation** | All rules evaluated before deciding | Processed in order by rule number (lowest first) |
| **Default Behavior** | Denies all inbound; allows all outbound | Allows all inbound & outbound (default NACL) |
| **Association** | Multiple SGs can attach to one instance | Only one NACL per subnet at a time |

---

### Private VPC-to-S3 Communication (VPC Endpoints)

To allow VPC resources (such as EC2 instances or Lambda functions in private subnets) to access Amazon S3 without traversing the public internet:

* Deploy an **AWS Gateway VPC Endpoint** for Amazon S3 inside your VPC and associate it with your private subnet route tables.
* Traffic between your VPC and S3 stays entirely on the **AWS private backbone network**—eliminating the need for an Internet Gateway, NAT Gateway, or public IP addresses.
* Combine **VPC Endpoint Policies** and **S3 Bucket Policies** to enforce least-privilege access.

---

### Sample S3 Bucket Policy: Restrict to a VPC Endpoint

Use the `aws:SourceVpce` condition key in your S3 bucket policy to deny all requests unless they originate from your specific VPC endpoint (replace `vpce-1a2b3c4d` and `your-bucket-name` with your actual values):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAccessUnlessFromSpecificVPCEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::your-bucket-name",
        "arn:aws:s3:::your-bucket-name/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-1a2b3c4d"
        }
      }
    }
  ]
}
```

---

## 🔐 AWS IAM: Inline vs. Managed Policies

### Inline Policies
* Embedded directly into a **single** IAM identity (user, group, or role).
* **Not reusable:** Cannot be shared across multiple identities; deleted automatically if the parent identity is deleted.
* **Best For:** Strict one-to-one permissions (e.g., granting a single role access to one dedicated S3 bucket).

### Managed Policies
Standalone policies that can be attached to multiple IAM identities:
1. **AWS Managed Policies:** Created, maintained, and updated automatically by AWS (e.g., `AmazonS3ReadOnlyAccess`).
2. **Customer Managed Policies:** Created and maintained by you, offering full customization and version rollback.

| Feature | Inline Policy | Managed Policy |
| :--- | :--- | :--- |
| **Attachment** | Single IAM identity only | Multiple users, groups, or roles |
| **Reusability** | ❌ No | ✅ Yes |
| **Management** | Embedded inside the identity | Standalone, centralized policy |
| **Version Control** | ❌ No | ✅ Yes (up to 5 versions for Customer Managed) |
| **Lifecycle** | Deleted when the identity is deleted | Exists independently of identities |
| **Best For** | Strict, tightly scoped 1:1 permissions | Standardized, reusable role permissions |
