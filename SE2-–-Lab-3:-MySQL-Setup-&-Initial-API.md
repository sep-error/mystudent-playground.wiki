# 🧪 SE2 – Lab 3: MySQL Setup & Initial API Preparation (Windows)

## 🎯 Objective

By the end of this lab, students will be able to:
- Install and run MySQL on Windows
- Create a database and tables using Command Prompt / PowerShell
- Insert and retrieve data using SQL
- Understand how this database will be used in Lab 4 (API + AI + CRUD)

**⏱️ Time:** 3 hours
**🖥️ Platform:** Windows OS
**📦 Tools:** MySQL Server, Command Prompt / PowerShell

---

## 🪟 Part 1 – Install MySQL on Windows

### Step 1: Download MySQL Installer
1. Go to: [https://dev.mysql.com/downloads/installer/](https://dev.mysql.com/downloads/installer/)
2. Download: **✅ mysql-installer-community**

---

### Step 2: Run the Installer
1. Open the installer
2. Choose setup type: **✅ Developer Default**
3. Click Next and install:
   - MySQL Server
   - MySQL Workbench (optional, not required today)
   - MySQL Shell

---

### Step 3: MySQL Server Configuration
During setup:
- **Config Type:** Development Computer
- **Port:** 3306
- **Authentication:** Use Strong Password Encryption
- **Set root password** (REMEMBER IT)

Finish installation.

---

## ✅ Part 2 – Verify MySQL Installation (Command Line)

1. Open Command Prompt or PowerShell
   - Press `Windows + R`, type `cmd` or `powershell`, press `Enter`.

2. Run:
   ```bash
   mysql --version
   ```

   If not recognized, use:
   ```bash
   "C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" --version
   ```

**📸 Screenshot required**

---

## 🔐 Part 3 – Login to MySQL (CLI Only)

Run:
```bash
mysql -u root -p
```

Enter your MySQL root password.

You should see:
```
mysql>
```

**📸 Screenshot required**

---

## 🗄️ Part 4 – Create Database

Inside the MySQL prompt:

```sql
CREATE DATABASE mental_health_db;
USE mental_health_db;
```

Expected output:
```text
Database changed
```

**📸 Screenshot required**

---

## 🧱 Part 5 – Create Tables (CLI)

### `users` table
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  full_name VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### `mood_entries` table
```sql
CREATE TABLE mood_entries (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  mood_text TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### `ai_responses` table
```sql
CREATE TABLE ai_responses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  mood_entry_id INT,
  ai_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (mood_entry_id) REFERENCES mood_entries(id)
);
```

---

## 🔍 Part 6 – Verify Tables

```sql
SHOW TABLES;
```

Expected output:
```text
users
mood_entries
ai_responses
```

**📸 Screenshot required**

---

## ✏️ Part 7 – Insert Sample Data

### Insert User
```sql
INSERT INTO users (full_name)
VALUES ('YOUR FULLNAME');
```

---

### Insert Mood Entry
```sql
INSERT INTO mood_entries (user_id, mood_text)
VALUES (1, 'Feeling anxious about deadlines');
```

---

### Insert AI Response
```sql
INSERT INTO ai_responses (mood_entry_id, ai_message)
VALUES (1, 'It is okay to feel overwhelmed. Take one step at a time.');
```

---

## 📄 Part 8 – Read Data (JOIN)

```sql
SELECT u.full_name, m.mood_text, a.ai_message
FROM users u
JOIN mood_entries m ON u.id = m.user_id
JOIN ai_responses a ON m.id = a.mood_entry_id;
```

**📸 Screenshot required**

---

## 🚪 Part 9 – Exit MySQL

```sql
exit
```

---

## 🌐 Part 10 – Initial API Setup (Preparation for Lab 4)

⚠️ **No CRUD yet — connection only**

### Create Project Folder
```bash
mkdir api-server
cd api-server
npm init -y
```

---

### Install Dependencies
```bash
npm install express mysql2 cors dotenv
```

---

### Create `.env` file
```ini
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=mental_health_db
PORT=3000
```
🚫 **DO NOT PUSH .env TO GITHUB**

Add to `.gitignore`:
```text
node_modules/
.env
```

---

### Create Database Connection (`db.js`)
```javascript
import mysql from "mysql2/promise";

export const db = await mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
});
```

---

### Simple Server Test (`server.js`)
```javascript
import express from "express";
import dotenv from "dotenv";
import { db } from "./db.js";

dotenv.config();

const app = express();

app.get("/test-db", async (req, res) => {
  const [rows] = await db.query("SELECT 1");
  res.json({ status: "DB Connected", rows });
});

app.listen(process.env.PORT, () => {
  console.log("Server running on port", process.env.PORT);
});
```

Run:
```bash
node server.js
```

Open browser:
[http://localhost:3000/test-db](http://localhost:3000/test-db)

**📸 Screenshot required**

---

## 🧠 ERD Explanation (Conceptual)
- `users` → one user
- `mood_entries` → many moods per user
- `ai_responses` → one AI response per mood

**Relationships:**
- `users` (1) → `mood_entries` (many)
- `mood_entries` (1) → `ai_responses` (1)

This structure will be used in Lab 4 for CRUD + AI.

---

## 📊 Grading Rubric (Lab 3 – 100 pts)

| Task | Points |
| :--- | :--- |
| MySQL install & login | 20 |
| Database & tables created | 20 |
| Sample inserts | 20 |
| SELECT with JOIN | 20 |
| API DB connection test | 20 |

---

## 📤 Submission Instructions

📧 **Email screenshots to:** seperror@gmail.com

**Required screenshots:**
1. MySQL login
2. Database created
3. Tables list
4. SELECT result
5. API `/test-db` response

---

## ⚠️ Important Notes

🚫 **Do NOT push:**
- `.env`
- database passwords
- `node_modules`

✅ **Use .gitignore**

---

## 🔜 What’s Next

**Lab 4 – CRUD API + MySQL + AI**
- Create REST endpoints
- Store moods
- Save AI responses
- Connect Vue frontend
