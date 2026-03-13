## 🧠 Purpose of This Laboratory

In real software engineering environments, developers spend more time debugging and diagnosing problems than writing new code. This laboratory focuses on establishing **Observability** through logging and practicing professional troubleshooting techniques.

The goal of this lab is to train you to:

* Establish system visibility using logs.
* Identify and fix intentional system failures across the stack.
* Analyze network requests and API failures.
* Detect and mitigate basic security vulnerabilities.

---

## ⏱️ Estimated Time

**3 Hours**

---

## 🧩 System Architecture Review

Problems can occur in any of these layers. Your job is to locate the source of the problem.

```
[ Vue Frontend ]  <-->  [ Node.js API ]  <-->  [ MySQL Database ]

```

---

# PART 0 – Initial Logging Setup (Required Before Debugging)

Before debugging, we must add **logging to both the UI and API**. Logging allows engineers to track what the system is doing internally; without it, you are "flying blind".

## 0.1 Add Logging in the Vue UI

Open your Vue component responsible for submitting the mood (e.g., `src/components/MoodForm.vue`) and modify the submit function.

```javascript
async submitMood() {
  console.log("User clicked submit button"); // Log the event
  console.log("Mood value entered:", this.mood); // Log the input data

  const response = await fetch("http://localhost:3000/mood", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ mood: this.mood })
  });

  console.log("API response status:", response.status); // Log the server response status
}

```

📸 **Screenshot Required:** Show the Vue console logs in the browser's Developer Tools demonstrating a successful submission.

## 0.2 Add Logging in the API

Open your backend file (e.g., `server.js`) and add logging inside the POST route.

```javascript
app.post("/mood", async (req, res) => {
  console.log("POST /mood request received");
  console.log("Request body:", req.body);

  const mood = req.body.mood;
  const result = await db.query(
    "INSERT INTO mood_log (mood) VALUES (?)",
    [mood]
  );

  console.log("Database insert result:", result);
  res.json({ message: "Mood saved successfully" });
});

```

📸 **Screenshot Required:** Show your terminal logs displaying the request body and the database insertion result.

---

# PART 1 – Intentional Debugging Challenges

Real engineers rarely receive perfect systems. You must now intentionally break the system to observe how errors manifest in logs and consoles.

### 🔴 Bug #1 – Undefined Variable (Frontend)

Inside your Vue code, insert this incorrect line:
`console.log("User mood value:", moodValue);`

* **Problem:** `moodValue` is not defined anywhere.
* **The Error:** `ReferenceError: moodValue is not defined`.
* **Your Task:** Locate the error in the console, identify the undefined variable, and replace it with the correct variable (`this.mood`).

📸 **Screenshot Required:** Show the red `ReferenceError` in the console before you fix it.

### 🔴 Bug #2 – Incorrect Database Credentials (Backend)

In your API configuration, temporarily modify the database password to `wrongpassword`.

* **Problem:** The API cannot connect to the database infrastructure.
* **The Error:** `Access denied for user 'root'`.
* **Your Task:** Observe the crash in the terminal, identify the authentication failure, and correct the password.

📸 **Screenshot Required:** Capture the database connection error message in your terminal.

### 🔴 Bug #3 – Incorrect Table Name (SQL Logic)

Inside your API route, modify the query to use an incorrect table name (e.g., `SELECT * FROM mood_logs`).

* **Problem:** The real table name is `mood_log`.
* **The Error:** `Table 'mood_logs' doesn't exist`.
* **Your Task:** Locate the SQL error in your API logs and fix the query.

📸 **Screenshot Required:** Show the SQL error message in your terminal.

---

# PART 2 – Network & Infrastructure Analysis

## Step 1 – Analyze Network Requests

Open the **Network tab** in Developer Tools. Perform an action (like fetching mood history) and inspect the request.

* **Status Code:** Is it 200 (OK), 404 (Not Found), or 500 (Server Error)?
* **Payload/Response:** Does the API actually return the JSON data you expected?

📸 **Screenshot Required:** Show the Network request and its status code.

---

# PART 3 – Basic Security Testing

## Test 1 – SQL Injection

Try entering the following input into your form field:
`' OR 1=1 --`

* **Goal:** Determine if your API is vulnerable to unauthorized data access.
* **Solution:** Ensure you are using **parameterized queries** (e.g., `db.query("... WHERE id = ?", [id])`).

## Test 2 – Environment Variables

Ensure sensitive credentials like database passwords are not hardcoded in your `server.js`.

* **Requirement:** Use a `.env` file and access variables via `process.env.DB_PASSWORD`.

📸 **Screenshot Required:** Show your `.env` file usage in your backend code.

---

# PART 4 – System Health Check

Create a simple **API health endpoint** to verify connectivity without requiring complex logic.

```javascript
app.get("/health", (req, res) => {
  res.json({
    status: "OK",
    message: "API running"
  });
});

```

📸 **Screenshot Required:** Show the health endpoint response in your browser.

---

# 📊 Grading Rubric (100 Points)

| Component | Points | Description |
| --- | --- | --- |
| **Initial Logging Setup** | 10 | Correct implementation of logs in UI and API. |
| **Intentional Bugs** | 30 | 10 points per bug (Screenshot of error + fix). |
| **Network Analysis** | 15 | Accurate inspection of status codes and payloads. |
| **Database Debugging** | 15 | Diagnosis of SQL errors and table logic. |
| **Security Testing** | 15 | SQL Injection test and `.env` implementation. |
| **Health Endpoint** | 10 | Functional health check route. |
| **Documentation** | 5 | All screenshots included, labeled, and organized. |

---

# 📤 Submission Instructions

Submit all screenshots as proof of completion to: **seperror@gmail.com**.

**Subject:** `SE2 LAB 7 – [Your Full Name] – Debugging Lab`

---

# ⭐ Extra Credit (Advanced)

* **Rate Limiting:** Implement `express-rate-limit` to prevent API abuse.
* **Request Logging:** Use `morgan` for automated, professional-grade logging.

---

### 🧠 Why This Improvement Makes Lab 7 Stronger

By following this diagnostic flow, you are tracing the full **Failure Chain**:

1. **UI Console** (Variable/Syntax errors)
2. **Network Tab** (API connection/CORS errors)
3. **API Logs** (Logic and Credential errors)
4. **Database Logs** (Query and Schema errors)

This is exactly how debugging happens in real companies.
