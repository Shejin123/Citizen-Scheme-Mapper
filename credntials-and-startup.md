# Citizen Scheme Mapper — Credentials & Startup Guide

---

## Prerequisites

- **Node.js** (v18 or above)
- **MongoDB** running locally on `mongodb://localhost:27017`
- **Cerebras API Key** (free) — get one at https://cloud.cerebras.ai → set it in `backend/.env` as `CEREBRAS_API_KEY`

---

## How to Start

### 1. Backend

```bash
cd backend
npm install
npm run seed      # Seeds the database with sample data (run once)
npm run dev       # Starts backend on http://localhost:5000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev       # Starts frontend on http://localhost:3000
```

---

## Login Credentials

### Admin

| Field    | Value            |
| -------- | ---------------- |
| Email    | admin@gov.in     |
| Password | admin123         |
| URL      | /admin/login     |

### Officers

| Officer         | Email                      | Password    | Department |
| --------------- | -------------------------- | ----------- | ---------- |
| Health Officer   | officer.health@gov.in     | officer123  | Health     |
| Education Officer| officer.education@gov.in  | officer123  | Education  |
| Welfare Officer  | officer.welfare@gov.in    | officer123  | Welfare    |

Officer login URL: `/officer/login`

### Citizen

| Field    | Value                  |
| -------- | ---------------------- |
| Email    | ramu.sharma@email.com  |
| Password | citizen123             |
| URL      | /citizen/login         |

> Citizens can also register a new account at `/citizen/register`.

---

## URLs Summary

| Page               | URL                    |
| ------------------ | ---------------------- |
| Landing Page       | /                      |
| Citizen Login      | /citizen/login         |
| Citizen Register   | /citizen/register      |
| Citizen Dashboard  | /citizen/dashboard     |
| Citizen Profile    | /citizen/profile       |
| Grievance Page     | /citizen/grievance     |
| Scheme Comparison  | /citizen/compare       |
| AI Assistant       | /citizen/ai-assistant  |
| Citizen Feedback   | /citizen/feedback      |
| Officer Login      | /officer/login         |
| Officer Dashboard  | /officer/dashboard     |
| Application Review | /officer/applications  |
| Admin Login        | /admin/login           |
| Admin Dashboard    | /admin/dashboard       |
| Scheme Management  | /admin/schemes         |
| User Management    | /admin/users           |
| Reports & Analytics| /admin/reports         |
| Password Reset     | /reset-password        |
