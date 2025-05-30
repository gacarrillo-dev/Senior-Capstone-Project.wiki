# 📘 Project Proposal – Carrillo Solutions

## 👥 Team Name
**Carrillo Solutions**

## 👤 Team Member's Name
**Gabriel Carrillo**

---

## 🧩 Business Opportunity/Problem

Many small to medium-sized businesses struggle with accurately tracking inventory due to outdated systems or manual processes. Inaccurate inventory data leads to stockouts, overstocking, and financial loss. Moreover, many businesses do not implement regular cycle counts or ABC analysis to maintain accurate inventory levels.

**This project addresses the need for a lightweight, modern inventory management solution that automates cycle count scheduling using ABC classification.**

---

## 👨‍💼 Describe Who Your Users Will Be

The primary users will be:
- **Inventory managers**
- **Warehouse staff**
- **Small business owners**

These users will:
- View, schedule, and perform inventory cycle counts
- Monitor inventory performance over time
- Admin users will manage product data, users, and ABC classification settings

---

## 📋 High-Level User Requirements

- Secure login and authentication  
- Inventory management by SKU, quantity, location, and ABC classification  
- Cost tracking per unit  
- Cycle count task scheduling and submission  
- Auto-generation of cycle count tasks based on ABC rules  
- Variance tracking between expected and actual counts  
- Schedule count totals reporting  
- View reports and analytics on count accuracy and scheduling  

---

## 🛠 Technology That Will Be Used

- **Frontend:** Next.js, TypeScript, Tailwind CSS  
- **Backend:** Supabase (PostgreSQL, Auth, Edge Functions)  
- **State Management & Data Fetching:** React Query  
- **Form Handling & Validation:** React Hook Form + Zod  
- **Version Control:** GitHub  

---

## 🗃 High-Level Database Architecture

### `Users`
- id  
- name  
- email  
- role  
- created_at  

### `Products`
- id  
- sku  
- name  
- category  
- location  
- abc_class  
- inventory_qty  
- cost_per_unit  
- last_counted  
- created_at  

### `CycleCounts`
- id  
- product_id  
- scheduled_date  
- actual_count  
- counted_by  
- variance  
- status  
- created_at  

### `Schedules`
- id  
- abc_class  
- frequency_in_days  

### `ScheduleCountTotals`
- id  
- schedule_id  
- cycle_count_id  
- total_expected  
- total_actual  
- total_variance  
- created_at  

---

## 💡 Proposed Solution

### 🔧 Technical Approach
- Use Supabase for database, authentication, and scheduled edge functions  
- Apply RLS (Row-Level Security) policies to protect data by role (admin, staff)  
- Implement logic for ABC-based cycle count scheduling  
- Build a modern, user-friendly interface with Next.js and Tailwind CSS  
- Handle form submissions and validation with React Hook Form and Zod  
- Include dashboards and reporting with visual components (Recharts)  

### 🧠 Non-Technical Approach
- Leverage 7 years of inventory management knowledge using inventory software and creating cycle counts  
- Design an intuitive, responsive interface with minimal training required  
- Provide documentation and in-app guidance for onboarding  
