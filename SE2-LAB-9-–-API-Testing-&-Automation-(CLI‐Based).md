## 🧠 Purpose of This Laboratory

This laboratory introduces students to **API testing and automation**.

In real-world software development, testing ensures that systems:

- work correctly
- handle errors properly
- remain stable over time

Instead of manually checking everything, engineers use **automated tests**.

---

## ⏱️ Estimated Time
**3 Hours**

---

## 🎯 Learning Objectives

- Test APIs using terminal (curl)
- Validate API responses
- Perform edge case testing
- Write automated test scripts
- Understand QA workflows

---

## ⚠️ Important Rule

Test your **own API only**.

---

## 🧩 System Overview

```
[ CLI / Terminal ]
        ↓
[ Node.js API ]
        ↓
[ MySQL Database ]
```

---

# 🔍 TESTING REQUIREMENT

For each test include:

1. Command used
2. Response
3. Expected result
4. Screenshot proof

---

# PART 1 – Manual Testing

## GET Request

```bash
curl http://localhost:3000/moods
```

📸 Screenshot required

---

## POST Request

```bash
curl -X POST http://localhost:3000/mood \
-H "Content-Type: application/json" \
-d '{"mood":"happy"}'
```

📸 Screenshot required

---

# PART 2 – Edge Cases

## Empty Input

```bash
-d '{"mood":""}'
```

📸 Screenshot required

---

## Long Input

```bash
-d '{"mood":"aaaaaaaaaaaaaaaaaaaaaaaaaaaa"}'
```

📸 Screenshot required

---

# PART 3 – Negative Testing

```bash
curl http://localhost:3000/invalid
```

📸 Screenshot required

---

# PART 4 – Automated Script

Create file:

test-api.js

```javascript
const fetch = require("node-fetch");

async function runTests() {
  console.log("Running API Tests...");

  const res1 = await fetch("http://localhost:3000/moods");
  console.log("GET:", res1.status);

  const res2 = await fetch("http://localhost:3000/mood", {
    method: "POST",
    headers: {"Content-Type": "application/json"},
    body: JSON.stringify({ mood: "test" })
  });

  console.log("POST:", res2.status);
}

runTests();
```

Install:

```bash
npm install node-fetch
```

Run:

```bash
node test-api.js
```

📸 Screenshot required

---

# PART 5 – Validation

```javascript
if (res1.status !== 200) {
  console.error("GET FAILED");
} else {
  console.log("GET PASSED");
}
```

📸 Screenshot required

---

# PART 6 – Error Handling

Modify API:

```javascript
throw new Error("Test error");
```

Run test again.

📸 Screenshot required

---

# 📤 Submission

Send screenshots to:

seperror@gmail.com

Subject:
SE2 LAB 9 – Full Name

---

# 📊 Grading

| Task | Points |
|------|--------|
| Manual Testing | 20 |
| Edge Cases | 15 |
| Negative Testing | 15 |
| Automation | 20 |
| Validation | 15 |
| Error Handling | 10 |
| Proof | 5 |

---

# 🎯 Recitation

- What is API testing?
- Manual vs automated testing?
- What is edge case?
- What is negative testing?
- Why automation matters?

---

# 🧠 Why This Matters

Testing ensures system reliability and prevents failures in production.
