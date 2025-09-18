# Project Overview – Freelance Marketplace Platform

## 1. Introduction
The Freelance Marketplace is a web-based platform that connects **clients** who need work done with **freelancers** who can perform the work.  
It will provide a secure environment for job posting, bidding, communication, and payments.  
The project is built using **Django** (backend) and **Django REST Framework** (for APIs), with flexibility to add a frontend (React/Next.js) later.

---

## 2. Objectives
- Enable clients to **post jobs** and hire freelancers.  
- Allow freelancers to **bid/apply for jobs**.  
- Provide **secure escrow payments** to protect both parties.  
- Enable **messaging/chat** between clients and freelancers.  
- Provide an **admin dashboard** for platform management.

---

## 3. Key Features
### For Clients
- Post jobs with description, budget, and deadline.  
- Review freelancer applications.  
- Manage ongoing contracts.  
- Release escrow payments after job completion.

### For Freelancers
- Create profile with skills, portfolio, and rates.  
- Browse and apply to jobs.  
- Receive payments securely through escrow.  
- Communicate with clients via chat.

### For Admin
- Manage users (clients & freelancers).  
- Oversee job postings and disputes.  
- Monitor payments and commissions.  
- Access platform analytics.

---

## 4. User Roles
- **Admin** – full control of the system.  
- **Client** – posts jobs and hires freelancers.  
- **Freelancer** – applies for jobs and delivers work.

---

## 5. Tech Stack
- **Backend:** Django, Django REST Framework  
- **Database:** PostgreSQL  
- **Authentication:** JWT (JSON Web Tokens)  
- **Payments:** Stripe (Escrow model)  
- **Frontend (optional future):** React/Next.js  
- **Deployment:** AWS / Docker

---

## 6. Future Scope
- Add **ratings & reviews** system.  
- Build a **mobile app** for iOS & Android.  
- Integrate **AI-based job recommendations**.  
- Enable **multi-currency support** for global freelancers.

