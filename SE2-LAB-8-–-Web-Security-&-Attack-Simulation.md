## 🧠 Purpose of This Laboratory

This laboratory introduces students to **web application security** by simulating common attacks and implementing basic defenses.

In real-world systems, security is **not optional**. Developers must understand how attacks work in order to **prevent vulnerabilities**.

---

## ⏱️ Estimated Time
**3 Hours**

---

## 🎯 Learning Objectives

- Understand common web vulnerabilities
- Perform SQL Injection testing
- Perform XSS testing
- Understand CORS issues
- Apply basic security fixes

---

## ⚠️ IMPORTANT RULE

- Perform attacks ONLY on your own system
- DO NOT attack real websites

---

## 🧩 System Overview

```
[ Vue Frontend ]
       ↓
[ Node.js API ]
       ↓
[ MySQL Database ]
```

---

# PART 1 – SQL Injection

## Attack Input

```
' OR 1=1 --
```

## Vulnerable Code

```javascript
const query = "SELECT * FROM users WHERE email = '" + email + "'";
```

## Fix

```javascript
db.query("SELECT * FROM users WHERE email = ?", [email]);
```

📸 Screenshot required

---

# PART 2 – XSS Attack

## Attack Input

```html
<script>alert("XSS")</script>
```

## Fix

- Sanitize input
- Use safe rendering

📸 Screenshot required

---

# PART 3 – CORS Fix

## Bad

```javascript
app.use(cors({ origin: "*" }));
```

## Good

```javascript
app.use(cors({ origin: "http://localhost:5173" }));
```

📸 Screenshot required

---

# PART 4 – Environment Variables

## Bad

```javascript
const password = "root123";
```

## Good

```javascript
process.env.DB_PASSWORD
```

📸 Screenshot required

---

# PART 5 – Security Headers

Install:

```
npm install helmet
```

Add:

```javascript
app.use(require("helmet")());
```

📸 Screenshot required

---

# PART 6 – Rate Limiting

Install:

```
npm install express-rate-limit
```

Add:

```javascript
const rateLimit = require("express-rate-limit");

app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
}));
```

📸 Screenshot required

---

# 📤 Submission

Send screenshots to:

seperror@gmail.com

Subject:

SE2 LAB 8 – Full Name

---

# 📊 Grading

| Task | Points |
|------|--------|
| SQL Injection | 20 |
| XSS | 20 |
| CORS | 15 |
| Env Vars | 15 |
| Headers | 15 |
| Rate Limit | 10 |
| Docs | 5 |

---

# 🎯 Recitation

- What is SQL Injection?
- What is XSS?
- Why is CORS needed?
- What is Helmet?
- What is rate limiting?

---

# 🧠 Why This Matters

Security failures can expose data and break systems.

This lab prepares you to build **secure applications**.
