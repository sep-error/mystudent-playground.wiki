# SE2 – Lab 4: CRUD API + MySQL + AI Integration

⏱ **Time:** 3 Hours  
🎯 **Difficulty:** Medium → Hard  
🌟 **Extra Credit Available**

---

## 🎯 Lab Objectives

By the end of this lab, students must demonstrate:

- Working CRUD API using Node.js + Express
- MySQL integration (from Lab 3)
- AI-generated response integration
- Terminal-based API testing
- Proper evidence via screenshots

📌 **ALL tasks require screenshots as proof of completion.**

---

## 📸 IMPORTANT SUBMISSION RULE (READ FIRST)

📧 **ALL screenshots must be emailed to:**  
**seperror@gmail.com**

📂 Screenshots must clearly show:
- Student name
- Terminal or Command Prompt output
- API responses
- Database results

⚠️ Screenshots without visible output will NOT be graded.

---

## 📁 Part 1 – Project Setup (20 mins)

```bash
cd api-server
npm install express mysql2 cors dotenv axios
```

📸 Screenshot required:
- Terminal showing successful installation

---

## 📂 Required Folder Structure

```
api-server/
│
├── db.js
├── server.js
├── routes/
│   └── moods.js
├── services/
│   └── aiService.js
├── .env
└── .gitignore
```

📸 Screenshot required:
- Folder structure (VS Code or terminal)

---

## 🔌 Part 2 – Database Connection

### db.js

```js
import mysql from "mysql2/promise";

export const db = await mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
});
```

📸 Screenshot required:
- db.js open in editor

---

## 🌐 Part 3 – CRUD API

### Create routes and services folders

```bash
mkdir routes services
```

📸 Screenshot required

---

### routes/moods.js

```js
import express from "express";
import { db } from "../db.js";
import { getAIResponse } from "../services/aiService.js";

const router = express.Router();

router.post("/", async (req, res) => {
  const { user_id, mood_text } = req.body;

  const [result] = await db.query(
    "INSERT INTO mood_entries (user_id, mood_text) VALUES (?, ?)",
    [user_id, mood_text]
  );

  const aiMessage = await getAIResponse(mood_text);

  await db.query(
    "INSERT INTO ai_responses (mood_entry_id, ai_message) VALUES (?, ?)",
    [result.insertId, aiMessage]
  );

  res.json({ message: "Mood saved", aiMessage });
});

router.get("/", async (req, res) => {
  const [rows] = await db.query(`
    SELECT u.full_name, m.mood_text, a.ai_message
    FROM users u
    JOIN mood_entries m ON u.id = m.user_id
    JOIN ai_responses a ON m.id = a.mood_entry_id
  `);

  res.json(rows);
});

export default router;
```

📸 Screenshot required:
- Code visible

---

## 🚀 Update server.js

```js
import express from "express";
import cors from "cors";
import dotenv from "dotenv";
import moodRoutes from "./routes/moods.js";

dotenv.config();

const app = express();
app.use(cors());
app.use(express.json());

app.use("/api/moods", moodRoutes);

app.listen(process.env.PORT, () => {
  console.log("Server running on port", process.env.PORT);
});
```

📸 Screenshot required:
- Server running output

---

## 🤖 Part 4 – AI Integration

### services/aiService.js

```js
export async function getAIResponse(text) {
  try {
    return "Remember to pause, breathe, and take things one step at a time.";
  } catch {
    return "AI service unavailable. Please take care of yourself.";
  }
}
```

📸 Screenshot required

---

## 🧪 Part 5 – API Testing (Terminal)

### POST – Create Mood

```bash
curl -X POST http://localhost:3000/api/moods \
-H "Content-Type: application/json" \
-d "{\"user_id\":1,\"mood_text\":\"Feeling overwhelmed with exams\"}"
```

📸 Screenshot required

---

### GET – Read Moods

```bash
curl http://localhost:3000/api/moods
```

📸 Screenshot required

---

## 🗄️ Part 6 – Database Verification

```sql
SELECT * FROM mood_entries;
SELECT * FROM ai_responses;
```

📸 Screenshot required

---

## 🌟 Extra Credit Features

Choose at least one (+10 pts each):

- DELETE /api/moods/:id
- Input validation (reject empty mood)
- Add mood category field

📸 Screenshot required for each

---

## 🧠 ASCII ERD Diagram

```
USERS
+----+------------+
| id | full_name  |
+----+------------+
       |
MOOD_ENTRIES
+----+-----------+---------+
| id | user_id   | mood    |
+----+-----------+---------+
       |
AI_RESPONSES
+----+---------------+
| id | ai_message    |
+----+---------------+
```

📸 Screenshot required

---

## 📊 Grading Rubric (100 pts)

| Task | Points |
|----|----|
| Setup & Server Run | 15 |
| CRUD POST & GET | 25 |
| MySQL Integration | 20 |
| AI Integration | 15 |
| Terminal Testing | 10 |
| Code Quality | 5 |
| Extra Credit | +20 |

---

## 📤 Submission Instructions

Email **ALL screenshots** to:

📧 **seperror@gmail.com**

Subject:
```
SE2 Lab 4 – Full Name
```

Include:
- Screenshots
- GitHub repo link

---

## 🚫 Rules

- Do NOT push `.env`
- Do NOT push `node_modules`
- Missing screenshots = no credit

---

## 🔜 Next Lab

**Lab 5 – Vue Frontend + AI UI Integration**
