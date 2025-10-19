# E-commerce Website with Ai recommendation
## 1.Project Overview
this project aims to design and implement a scalable e-commerce platform that provides users with a seamless shopping experience while leveraging artificial intelligence for personalized product recommendations
# 2.Project Requirements
## Functional Requirements
- User login/Signup/Logout
- Product management 
- order and payment processing
- recommendation system
- (Optional) chat system between Seller and buyer
## Non-Functional Requirements
- High availability : 99.9%
- Scalable system
- Obsevability (loging , metrics)
- security and data Privacy
- low latency (<=300ms)
# 3.Back of the envolpe calculations
- We have **5 million** active users with a **1~2 million** daily active users
- each user makes **150 requests** per day so ~**1.5million** * **150 RPD** = **225 million RPD** = **2.6k RPS** (in Peak Hours lets say **5k RPS**)
- for orders, **10%** of users place 1 order/month so **5million** * 0.1 = **500k** orders per month
- Our App is Read heavy so **70% Reads and 30% Writes**
- for Users data lets say a username , email , password , profile image ~ **1kb** so **5 million** * **1kb** = **5 million** kb = **5GB** for Users
- for Products data , lets say for the product , decription , and variants ~ **5kb** so **1 million** * **5kb** = **5GB** for Products
- for Orders size lets say **1kb** per row so **500k monthly** * 12 * 1kb = **6GB/Year**
- for Payments size lets say **0.5kb** per row so **500k** * 12 * 0.5kb = **3GB/Year**
- for Product Images lets say each product has 3 images and each image ~ **300kb** so **1 million * 3 * 300kb** = **900GB** for Images
- Total raw storage = **5GB (Users) + 5GB (Products) + 6GB (Orders) + 3GB (Payments) + 900GB (Images) = 919GB (~0.9TB)**
- Add indexes and metadata +30% → 919GB * 1.3 = **1.19TB**
- Add Replication factor (x3) → 1.19TB * 3 = **3.57TB**
- Add Backups and Snapshots (+50%) → **3.57TB** * 1.5 = **5.35TB** Total
-  Final Estimated Storage (including overheads): ~**5.4TB** total for year 1
-  Average Load: **2.6k RPS** — Peak Load: **5k RPS**
-  Read/Write Ratio: **70% Reads / 30% Writes**
-  Databases:
- **PostgreSQL** → Users, Orders, Payments
- **MongoDB** → Products
- **Object Storage** (S3) → Product Images
- **Graph DB** → Recommendation System
- # 4.High Level Architecture