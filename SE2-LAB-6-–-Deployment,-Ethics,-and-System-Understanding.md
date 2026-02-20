# SE2 LAB 6 – Deployment, Ethics, and System Understanding

## Overview
This lab focuses on real-world deployment, system architecture understanding, and ethical reflection.
Students will deploy:
- Vue Frontend → GitHub Pages
- Node.js API → Render
- MySQL Database → Cloud Provider

---

## Part 1 – Frontend Deployment (Vue → GitHub Pages)

### Steps
1. Ensure your Vue app works locally
2. Update API base URL to cloud API
3. Build production files:
npm run build

4. Install gh-pages:
npm install gh-pages --save-dev

5. Add to package.json:
"homepage": "https://<username>.github.io/<repo-name>"
"scripts": { "deploy": "gh-pages -d dist" }

6. Deploy:
npm run deploy

Screenshot required: Live GitHub Pages URL

---

## Part 2 – Backend Deployment (Node API → Render)

1. Push backend to GitHub
2. Go to https://render.com
3. Create New Web Service
4. Connect GitHub repo
5. Build: npm install
6. Start: node server.js
7. Add environment variables (DB_HOST, DB_USER, DB_PASSWORD, DB_NAME)

Screenshot required: Render service running

---

## Part 3 – Database (Cloud MySQL)

- Use Railway or PlanetScale
- Import schema from Lab 3
- Test connection

Screenshot required: DB connection success

---

## Part 4 – System Verification

1. Open deployed Vue app
2. Submit mood entry
3. Confirm AI response
4. Verify DB insert

Screenshot required: Full system working

---

## Ethics Reflection

Answer:
1. Why is mental health data sensitive?
2. Ethical risks of AI wellness apps
3. How to protect user data
4. Improvements for production

---

## Submission

Send screenshots to seperror@gmail.com
Subject: SE2 LAB 6 – Full Name

---

## Grading Rubric (100 pts)

Frontend Deployment – 20  
Backend Deployment – 25  
Database Integration – 20  
System Verification – 15  
Ethics Reflection – 10  
Documentation – 10  

---

## Graded Recitation – Question Bank

1. Why separate frontend/backend?
2. Why not GitHub Pages for API?
3. Purpose of env variables?
4. AI workflow explanation
5. Ethics in AI wellness apps

---

## Extra Credit

- HTTPS enforcement
- Rate limiting
- Consent checkbox
- Error logging

## 🧠 Purpose of This Laboratory (Important – Read Carefully)

This laboratory activity is **not just about deployment**.

Its main purpose is to help you understand how **real-world software systems are built, deployed, and connected** using modern tools and practices.

In industry, applications are **never deployed as a single system**. Instead, they are divided into:

- **Frontend (UI)** – what users see  
  *(Vue, hosted on GitHub Pages)*

- **Backend (API)** – business logic and processing  
  *(Node.js, hosted on Render)*

- **Database** – persistent storage  
  *(MySQL, hosted in the cloud)*

By completing this lab, you practiced the **same architecture used by professional software engineers**.

---

## 🔗 Why We Did NOT Deploy Everything to GitHub

GitHub Pages can only host **static websites** (HTML, CSS, JavaScript).

It **cannot**:

- Run Node.js servers
- Host APIs
- Store databases
- Execute backend logic

Because of this limitation, we used:

- **GitHub Pages** → Frontend (Vue)
- **Cloud platform (Render)** → Backend API
- **Cloud MySQL** → Database

This separation is **intentional** and reflects **industry best practices**.

---

## 🤖 Why This Matters for AI + Mental Health Systems

Applications that involve **AI and mental health data** require:

- Secure data handling
- Proper separation of concerns
- Scalable deployment
- Ethical awareness

By deploying the system properly, you learned:

- Why APIs should **not** be exposed directly
- Why databases must be **protected**
- Why **environment variables** are critical
- Why frontend and backend must be **decoupled**

These concepts are **essential for responsible software engineering**.

---

## 🎯 How This Laboratory Prepares You for Graded Recitation

Your **graded recitation** will focus on **understanding**, not memorization.

You should be able to explain:

1. Why frontend, backend, and database are deployed separately
2. Why GitHub Pages cannot host APIs
3. How your Vue app communicates with the API
4. How the API communicates with the database
5. What problems you encountered during deployment
6. How you fixed those problems
7. Ethical considerations when building AI-powered wellness systems

> **Understanding is more important than memorization.**

---

## 🗣️ Sample Recitation Questions (Practice These)

- Why did you deploy the frontend and backend separately?
- What happens if the API goes down?
- Why is `.env` not pushed to GitHub?
- How does your system protect user mental health data?
- What would you improve if this were a real production system?
