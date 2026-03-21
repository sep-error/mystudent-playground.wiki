# SE2 LAB 8 – Web Security & Attack Simulation

## 🧠 Purpose of This Laboratory

This laboratory introduces students to **web application security** by simulating common attacks and implementing basic defenses.

In real-world systems, security is **not optional**. Developers must understand how attacks work in order to **prevent vulnerabilities**.

**Important shift:** This lab checks not only whether you write code, but whether you **prove** each vulnerability exists and that your fix works. Follow this pattern for every issue:

👉 **Show attack → Show result → Apply fix → Show secure result**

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
- **Document before/after behavior with evidence (screenshots)**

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

# 🔍 SECURITY TESTING REQUIREMENT (VERY IMPORTANT)

For every security issue in this lab, you must provide **BEFORE and AFTER proof**.

Each test must include:

1. Attack input
2. System response (before fix)
3. Code fix
4. System response (after fix)

📸 You must include screenshots showing BOTH:

- ❌ Vulnerable behavior (before fix)
- ✅ Secured behavior (after fix)

---

# PART 1 – SQL Injection (WITH TESTING)

## Step 1 – Perform Attack

**Input:**

```
' OR 1=1 --
```

### Test Procedure

1. Open your application
2. Enter the attack input in the form
3. Submit the request
4. Observe the result

---

## ❌ Expected Vulnerable Result

- All records are returned OR login bypass occurs

📸 **Screenshot Required:**

- Input field with attack
- Response showing incorrect behavior

---

## Step 2 – Apply Fix

```javascript
db.query("SELECT * FROM users WHERE email = ?", [email]);
```

*(Use parameterized queries; adjust table/column names to match your schema.)*

---

## Step 3 – Test Again

Repeat the same attack input.

---

## ✅ Expected Secure Result

- Query returns NO results OR error handled safely

📸 **Screenshot Required:**

- Same input used
- Secure response (no data leak)

---

# PART 2 – XSS Attack (WITH TESTING)

## Step 1 – Perform Attack

**Input:**

```html
<script>alert("XSS")</script>
```

---

## ❌ Expected Vulnerable Result

- Alert popup appears

📸 **Screenshot Required:**

- Input field
- Alert popup

---

## Step 2 – Apply Fix

- Sanitize input OR escape rendering

---

## Step 3 – Test Again

Repeat the same attack input.

---

## ✅ Expected Secure Result

- Script is displayed as text
- No popup appears

📸 **Screenshot Required:**

- Same input
- Safe output

---

# PART 3 – CORS Testing

## Step 1 – Simulate Cross-Origin Request

Use browser console:

```javascript
fetch("http://localhost:3000/moods");
```

---

## ❌ Expected Vulnerable Result

- Request succeeds from any origin

📸 **Screenshot Required:**

- Console showing successful request

---

## Step 2 – Apply Fix

```javascript
app.use(cors({
  origin: "http://localhost:5173"
}));
```

---

## Step 3 – Test Again

Run the same `fetch` from an unauthorized origin (e.g., a different port or `file://` if applicable to your setup).

---

## ✅ Expected Secure Result

- Request blocked if from unauthorized origin

📸 **Screenshot Required:**

- Error message in console

---

# PART 4 – Environment Variables (WITH PROOF)

## Step 1 – Show Insecure Code

📸 **Screenshot Required:**

- Hardcoded password in code

---

## Step 2 – Apply Fix

Use `.env`:

```
DB_PASSWORD=yourpassword
```

Load via `process.env` (and ensure `.env` is in `.gitignore`).

---

## Step 3 – Test Application

Run the system and confirm it still works.

---

## ✅ Expected Result

- App runs successfully
- No credentials in code

📸 **Screenshot Required:**

- `.env` file (redact real secrets if you paste publicly)
- Running app

---

# PART 5 – Security Headers (Helmet Testing)

## Step 1 – Run API WITHOUT Helmet

Open browser DevTools → Network → Headers

---

## ❌ Expected Result

- Missing security headers

---

## Step 2 – Add Helmet

```javascript
app.use(require("helmet")());
```

Install if needed: `npm install helmet`

---

## Step 3 – Test Again

Reload and inspect the same request’s response headers.

---

## ✅ Expected Result

Headers should include:

- `X-Content-Type-Options`
- `X-Frame-Options`

📸 **Screenshot Required:**

- Headers before and after

---

# PART 6 – Rate Limiting (WITH TEST)

## Step 1 – Send Multiple Requests

Use browser console:

```javascript
for (let i = 0; i < 120; i++) {
  fetch("http://localhost:3000/moods");
}
```

---

## ❌ Expected Vulnerable Result

- All requests succeed

---

## Step 2 – Apply Rate Limiting

Install:

```
npm install express-rate-limit
```

Example:

```javascript
const rateLimit = require("express-rate-limit");

app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
}));
```

---

## Step 3 – Test Again

Run the same loop.

---

## ✅ Expected Secure Result

- Requests start failing (`429 Too Many Requests`)

📸 **Screenshot Required:**

- Failed requests (e.g., network tab or console)

---

## Reference – Vulnerable vs. Fixed Snippets

### SQL Injection

**Vulnerable:**

```javascript
const query = "SELECT * FROM users WHERE email = '" + email + "'";
```

**Fix:** Use parameterized queries (see Part 1).

### XSS

**Fix:** Sanitize input; use safe rendering (see Part 2).

### CORS

**Bad:**

```javascript
app.use(cors({ origin: "*" }));
```

**Good:** Restrict `origin` (see Part 3).

### Environment Variables

**Bad:**

```javascript
const password = "root123";
```

**Good:**

```javascript
process.env.DB_PASSWORD
```

---

# 🎯 What You Are Being Graded On

You are **NOT** graded on code alone.

You are graded on your ability to:

- Simulate attacks
- Observe system behavior
- Apply fixes
- Verify security improvements

This is how real security engineers work.

---

# 📤 Submission

Send screenshots to:

seperror@gmail.com

**Subject:**

SE2 LAB 8 – Full Name

Include evidence for each part: before/after screenshots as specified above.

---

# 📊 Grading

| Task | Points |
|------|--------|
| SQL Injection (with proof) | 20 |
| XSS (with proof) | 20 |
| CORS (with proof) | 15 |
| Env Vars (with proof) | 15 |
| Headers (with proof) | 15 |
| Rate Limit (with proof) | 10 |
| Docs / clarity | 5 |

---

# 🧠 Why This Matters

Security failures can expose data and break systems.

This lab prepares you to build **secure applications**.

