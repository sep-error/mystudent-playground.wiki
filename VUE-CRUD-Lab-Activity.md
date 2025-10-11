# 🧩 Lab Activity – Vue.js Frontend for Student CRUD API (3 Hours)

## 🎯 Learning Objectives
- Connect a Vue.js frontend to a REST API.  
- Perform CRUD operations (Create, Read, Update, Delete) from the browser.  
- Use `fetch()` or `axios` to call API endpoints.  
- Practice integrating frontend and backend projects.  

---

## ⏱ Time Breakdown (3 hours)

| Time | Topic | Description |
|------|--------|-------------|
| 0:00–0:20 | Setup | Create Vue project and install dependencies |
| 0:20–1:20 | CRUD UI | Build UI components (list, add form, edit, delete) |
| 1:20–2:20 | Connect API | Integrate with backend CRUD API |
| 2:20–3:00 | Test & Wrap-up | Run end-to-end tests, reflection, and screenshots |

---

## 🧱 Part 1 – Setup (20 mins)

1. Open a terminal and create a Vue project:  
   ```bash
   npm create vue@latest student-crud-vue
   cd student-crud-vue
   npm install axios
   npm run dev
   ```
2. Open the app in your browser (default: [http://localhost:5173](http://localhost:5173)).

3. Inside `src/`, create a new folder:
   ```
   src/components/
   └── StudentManager.vue
   ```

---

## 🧩 Part 2 – Build the Student Manager Component (60 mins)

**`src/components/StudentManager.vue`**

```vue
<template>
  <div class="container">
    <h2>👩‍🎓 Student Manager</h2>

    <!-- Add Form -->
    <form @submit.prevent="addStudent">
      <input v-model="newStudent.name" placeholder="Name" required />
      <input v-model.number="newStudent.age" placeholder="Age" required />
      <button type="submit">Add</button>
    </form>

    <hr />

    <!-- Student List -->
    <ul>
      <li v-for="s in students" :key="s.id">
        <input v-model="s.name" />
        <input v-model.number="s.age" />
        <button @click="updateStudent(s)">Update</button>
        <button @click="deleteStudent(s.id)">Delete</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const students = ref([])
const newStudent = ref({ name: '', age: null })
const apiBase = 'http://localhost:3000/students'

// Fetch all students
const fetchStudents = async () => {
  const res = await axios.get(apiBase)
  students.value = res.data
}

// Add new student
const addStudent = async () => {
  await axios.post(apiBase, newStudent.value)
  newStudent.value = { name: '', age: null }
  fetchStudents()
}

// Update student
const updateStudent = async (student) => {
  await axios.put(`${apiBase}/${student.id}`, student)
  fetchStudents()
}

// Delete student
const deleteStudent = async (id) => {
  await axios.delete(`${apiBase}/${id}`)
  fetchStudents()
}

onMounted(fetchStudents)
</script>

<style scoped>
.container {
  max-width: 500px;
  margin: 2rem auto;
  font-family: sans-serif;
}
input {
  margin: 0.2rem;
  padding: 0.4rem;
}
button {
  margin: 0.2rem;
  padding: 0.4rem 0.8rem;
}
</style>
```

---

## 🔗 Part 3 – Connect to Backend API (60 mins)

1. Make sure your **Node.js CRUD API** from the previous lab is **running on port 3000**.  
   ```bash
   node server.js
   ```

2. Open another terminal for Vue:
   ```bash
   npm run dev
   ```

3. You should be able to:  
   - Add a new student  
   - Edit a student’s name or age  
   - Delete a student  
   - See updates instantly  

---

## 📸 Part 4 – Deliverables & Wrap-up (20 mins)

- Screenshot of working app showing at least **three students** listed.  
- Screenshot of successful **POST, PUT, and DELETE** operations from Swagger or Postman.  
- Reflection: In 2–3 sentences, describe how Vue connects to the API using `axios`.

---

## 🧠 Notes & Best Practices

- Always **run the backend first** before launching the Vue app.  
- Keep your API URL (`http://localhost:3000`) consistent.  
- **Do not push the `node_modules` folder** for either Vue or API projects.  
- Always include a `.gitignore` file with:  
  ```
  node_modules/
  ```
- If you get CORS errors, add this in your API before routes:
  ```javascript
  import cors from 'cors'
  app.use(cors())
  ```

---

✅ This activity connects your Vue frontend with your backend CRUD API, completing the full-stack workflow.

---

## ⚙️ Troubleshooting: CORS (Cross-Origin Resource Sharing)

### ❓ What is CORS?
CORS (Cross-Origin Resource Sharing) is a browser security feature that blocks requests between **different origins**.  
For example:
- Your **Vue app** runs at `http://localhost:5173`
- Your **API server** runs at `http://localhost:3000`

Since these are **different ports**, the browser blocks the requests unless the backend explicitly allows them.

---

### 🚑 Quick Fix (Recommended for Development)
Add the **CORS middleware** to your Node.js API.

1. Open your API project folder.
2. Install CORS:
   ```bash
   npm install cors

In your server.js, add this at the top before routes:
import cors from 'cors';

`const corsOptions = {
  origin: 'http://localhost:5173',  // your Vue app origin
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type'],
};`

app.use(cors(corsOptions));