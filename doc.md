# Project System Design
## 1.Peoject Overview 
this project aims to design and implement a scalable e-commerce platform that provides users with a seamless shopping experience while leveraging artificial intelligence for personalized product recommendations
## 2.Project Requirements
### 2.1 Functional Requirements :
- User Authentication
- Product Management
- Order / Payment Processing
- recommendation System using Ai
- (Optionally) Chat System
### 2.2 Non Functional Requirements :
- Scalable System 
- High Availability : **99.9%**
- Low latency (<=**300ms**)
- High Security
- Observability
## 3.Back of the Envolop Calculations :
### User Base & Growth

- User base has ~**10,000,000** Users  
- **Sellers = 2%** → **10,000,000 × 2% = 200,000 Sellers**  
- Expected user growth = **0.5% monthly** → **50,000 new Users/month → 600,000 new Users/year**  
- Daily Active Users (DAU): **2,000,000**  
- Each DAU makes ~**200 RPD** → **2,000,000 × 200 = 400,000,000 RPD ≈ 5K RPS (10K peak)**  

###  Products & Orders

- Product base: **1,000,000** Products  
- **10% of Sellers add 10 products/month** → **200,000 × 10% × 10 = 200,000/month → 2.4M/year**  
- **5% of DAU make 2 orders/month** → **2M × 5% × 2 = 200,000/month → 2.4M orders/year**  

---

###  Record Sizes (Assumptions)

| Record Type | Size | Description |
|--------------|------|--------------|
| User | **1 KB** | Profile info, settings |
| Product | **2 KB** | Description, variants, metadata |
| Order | **1 KB** | Order info |
| Payment | **1 KB** | Payment details |
| Profile Image | **100 KB** | One per user |
| Product Images | **900 KB** | 3 photos × 300 KB |

---

### Database (Raw Data Size)

| Data Type | Base Data | New/Year | Total/Year |
|------------|------------|-----------|-------------|
| Users | 10 M × 1 KB = **10.0 GB** | 600 K × 1 KB = **0.6 GB** | **10.6 GB** |
| Products | 1 M × 2 KB = **2.0 GB** | 2.4 M × 2 KB = **4.8 GB** | **6.8 GB** |
| Orders | — | 2.4 M × 1 KB = **2.4 GB** | **2.4 GB** |
| Payments | — | 2.4 M × 1 KB = **2.4 GB** | **2.4 GB** |

**Total Raw DB = 22.2 GB**

---

### Image Storage (Original Files)

| Image Type | Base | New/Year | Total/Year |
|-------------|-------|-----------|-------------|
| Profile Images | 10 M × 100 KB = **1.00 TB** | 600 K × 100 KB = **60 GB** | **1.06 TB** |
| Product Images | 1 M × 900 KB = **900 GB** | 2.4 M × 900 KB = **2.16 TB** | **3.06 TB** |

**Total Original Images = 4.12 TB**

---

### Database Overheads

| Scenario | Components | Multiplier | Final DB Size |
|-----------|-------------|-------------|----------------|
| **Minimal** | Index (30%) + 1 replica | × 2.6 | **22.2 GB × 2.6 = 57.7 GB** |
| **Typical** | Index (30%) + 1 replica + backups (50%) | × 3.9 | **22.2 GB × 3.9 = 86.6 GB** |
| **Conservative** | Index (30%) + 2 replicas + backup | × 7.8 | **22.2 GB × 7.8 = 173.2 GB** |

---

### Image Overheads (Derivatives + Cross-Region)

| Scenario | Components | Final Image Size |
|-----------|-------------|------------------|
| **Minimal** | Derivatives only (+20% users, +50% products) | **5.86 TB** |
| **Typical** | Derivatives + cross-region replication × 2 | **11.72 TB** |
| **Heavy** | Derivatives + replication + long retention | **~17 TB** |

---

### Final Totals

| Scenario | DB | Images | **Grand Total** |
|-----------|----|--------|-----------------|
| **Raw (no overheads)** | 22.2 GB | 4.12 TB | **≈ 4.14 TB** |
| **Typical Production** | 86.6 GB (0.085 TB) | 11.72 TB | **≈ 11.8 TB** |
| **Optimized (WebP/AVIF)** | 86.6 GB (0.085 TB) | ~5.86 TB | **≈ 5.95 TB** |

---

### Summary

- **Users DB:** 10 M + 600 K/year ≈ **10.6 GB/year**  
- **Products DB:** 1 M + 2.4 M/year ≈ **6.8 GB/year**  
- **Orders DB:** **2.4 GB/year**  
- **Payments DB:** **2.4 GB/year**  
- **Images:** Profiles ≈ 1.06 TB + Products ≈ 3.06 TB = **4.12 TB (originals)**  
- **Typical Prod Total (with overheads): ≈ 11.8 TB**  
- **Using compression:** ≈ **6 TB**
## 4. High level Design 
This section describes the high-level architecture of the **E-commerce Platform**.  
The system is designed to support millions of users, provide scalability, and ensure fault tolerance through a microservices-based architecture.

---
![System Architecture](high.png)

##  Overview

The system consists of multiple layers — from users accessing the application through web or mobile clients, to backend services and databases communicating asynchronously.

---

## Architecture Flow

1. **Users (Web or Mobile)**  
   - The users access the system using web or mobile clients.

2. **DNS (Domain Name System)**  
   - Resolves the domain name into an IP address, directing the client request to the appropriate server.

3. **CDN (Content Delivery Network)**  
   - Serves static content such as images, HTML, CSS, and JavaScript files from geographically distributed edge servers.
   - The CDN is connected to **Object Storage (AWS S3)** that stores images and other static assets.

4. **API Gateway (Load Balancer / Reverse Proxy)**  
   - The entry point for all client requests.  
   - Responsible for:
     - **Authentication & Authorization**
     - **SSL Termination**
     - **Request Routing** to backend services
     - **Load Balancing** between service instances

5. **Microservices Layer**  
   Each microservice is responsible for a specific domain in the system:

   - **User Service**
     - Handles user registration, authentication, and profile management.
     - **Database:** MongoDB (Document Database)
     - **Reason:** Flexible document structure suitable for user profiles.
     - **Cache:** Redis (for quick user profile lookups)

   - **Product Service**
     - Manages products, variants, and product metadata.
     - **Database:** MongoDB
     - **Reason:** Flexible schema ideal for products with variable attributes (size, color, material, etc.)
     - **Cache:** Redis (for frequently accessed product data)

   - **Order / Payment Service**
     - Handles order creation, checkout, and payment processing.
     - **Database:** PostgreSQL
     - **Reason:** Strong ACID compliance required for financial transactions.
     - **Cache:** Redis (for order summaries and temporary session data)

   - **Recommendation System Service**
     - Provides personalized product recommendations using AI.
     - **Database:** Vector Database
     - **Reason:** Optimized for similarity search and vector-based recommendations.
     - **Cache:** Redis (for user recommendation results)

6. **Databases and Replication**  
   - Each service manages its own database instance.  
   - Uses a **Master with Two Slave Replicas** pattern to handle high read workloads.  
     - **1 Primary Node:** Handles writes.  
     - **2 Replica Nodes:** Handle read operations.  
   - Ensures high availability and scalability for read-heavy workloads.

7. **Message Broker**  
   - Enables asynchronous communication between microservices.  
   - Handles message routing, validation, and delivery between services.  
   - Allows services to be decoupled and independently scalable.

   **Example use cases:**
   - The **Order Service** publishes events like `order_created`.  
   - The **Recommendation Service** consumes user activity events for AI training.  
   - The **Product Service** listens for inventory updates.

8. **Cache Layer**  
   - Each microservice has its own **Redis cache** to reduce latency and database load.  
   - Common caching strategies include:
     - User sessions  
     - Frequently accessed product data  
     - Order summaries  
     - Recommendation results  

---

## Summary of Technologies

| Component | Technology | Purpose |
|------------|-------------|----------|
| CDN | Cloudflare / AWS CloudFront | Static content delivery |
| Object Storage | AWS S3 / MinIO | Image & file storage |
| API Gateway | Nginx / Kong / AWS API Gateway | Routing, Auth, SSL |
| User Service | MongoDB | User profiles |
| Product Service | MongoDB | Product catalog |
| Order/Payment Service | PostgreSQL | Orders & transactions |
| Recommendation Service | Vector DB (e.g., Milvus) | AI recommendations |
| Cache | Redis | High-speed data caching |
| Message Broker | Kafka / RabbitMQ | Service communication |

---

