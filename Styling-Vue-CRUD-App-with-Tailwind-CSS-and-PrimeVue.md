# 🎨 Lab Activity – Styling Vue CRUD App with Tailwind CSS and PrimeVue (3 Hours)

## 🧠 Introduction & Review (20 mins)

Before we dive into styling, let’s review what you’ve built so far:

- ✅ **Backend:** A Node.js + Express API for managing students (CRUD: Create, Read, Update, Delete).  
- ✅ **Frontend:** A Vue.js app that connects to your API using `axios`.  
- ✅ **Features:** Students can add, update, and delete records dynamically.

Now, we’ll improve the **user interface (UI)** using:
- **Tailwind CSS** – for utility-based responsive styling.  
- **PrimeVue** – for prebuilt UI components like buttons, inputs, tables, and dialogs.

Our goal:  
> Transform your existing Student CRUD app into a polished, professional-looking web app.

---

## ⏱ Time Breakdown (3 hours)

| Time | Activity | Description |
|------|-----------|-------------|
| 0:00–0:20 | Review & Setup | Review previous CRUD and install Tailwind + PrimeVue |
| 0:20–1:20 | Apply Tailwind Styles | Add Tailwind classes for layout and colors |
| 1:20–2:20 | Add PrimeVue Components | Replace HTML elements with PrimeVue UI components |
| 2:20–3:00 | Test & Polish | Run, test, and take screenshots |

---

## 🧱 Part 1 – Setup Tailwind and PrimeVue (20 mins)

From your Vue project folder (`student-crud-vue`):

### 1️⃣ Install Tailwind CSS
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2️⃣ Configure Tailwind
Edit your `tailwind.config.js` file:
```js
export default {
  content: [
    "./index.html",
    "./src/**/*.{vue,js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Add Tailwind to your main CSS file (`src/assets/main.css` or similar):
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

### 3️⃣ Install PrimeVue and PrimeIcons
```bash
npm install primevue primeicons
```

In your `main.js`:
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import PrimeVue from 'primevue/config'
import 'primevue/resources/themes/lara-light-blue/theme.css'
import 'primeicons/primeicons.css'
import './assets/main.css'

const app = createApp(App)
app.use(PrimeVue)
app.mount('#app')
```

---

## 💅 Part 2 – Add Tailwind Styling (60 mins)

Open your `StudentManager.vue` and apply Tailwind classes.

Example changes:
```vue
<template>
  <div class="max-w-xl mx-auto mt-10 p-6 bg-white shadow-lg rounded-lg">
    <h2 class="text-2xl font-bold mb-4 text-center text-blue-700">👩‍🎓 Student Manager</h2>

    <!-- Add Form -->
    <form @submit.prevent="addStudent" class="flex gap-2 mb-4">
      <input v-model="newStudent.name" placeholder="Name" required
        class="border border-gray-300 rounded px-2 py-1 flex-1" />
      <input v-model.number="newStudent.age" placeholder="Age" required
        class="border border-gray-300 rounded px-2 py-1 w-20" />
      <button type="submit" class="bg-blue-600 text-white px-4 py-1 rounded hover:bg-blue-700">
        Add
      </button>
    </form>

    <!-- Student List -->
    <ul>
      <li v-for="s in students" :key="s.id" class="flex items-center gap-2 mb-2">
        <input v-model="s.name" class="border rounded px-2 py-1 flex-1" />
        <input v-model.number="s.age" class="border rounded px-2 py-1 w-20" />
        <button @click="updateStudent(s)" class="bg-green-500 text-white px-3 py-1 rounded hover:bg-green-600">
          Update
        </button>
        <button @click="deleteStudent(s.id)" class="bg-red-500 text-white px-3 py-1 rounded hover:bg-red-600">
          Delete
        </button>
      </li>
    </ul>
  </div>
</template>
```

✅ **Checkpoint:**  
Run your app with `npm run dev` — you should see a cleaner layout with spacing, colors, and consistent buttons.

---

## 🧩 Part 3 – Integrate PrimeVue Components (60 mins)

Let’s make it even better by using PrimeVue components.

Install extra packages:
```bash
npm install primeflex
```

Example updates:
```vue
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import Button from 'primevue/button'
import InputText from 'primevue/inputtext'
import Card from 'primevue/card'

const students = ref([])
const newStudent = ref({ name: '', age: null })
const apiBase = 'http://localhost:3000/students'

const fetchStudents = async () => {
  const res = await axios.get(apiBase)
  students.value = res.data
}

const addStudent = async () => {
  await axios.post(apiBase, newStudent.value)
  newStudent.value = { name: '', age: null }
  fetchStudents()
}

const updateStudent = async (student) => {
  await axios.put(`${apiBase}/${student.id}`, student)
  fetchStudents()
}

const deleteStudent = async (id) => {
  await axios.delete(`${apiBase}/${id}`)
  fetchStudents()
}

onMounted(fetchStudents)
</script>

<template>
  <Card class="max-w-xl mx-auto mt-10">
    <template #title>Student Manager</template>

    <div class="flex gap-2 mb-4">
      <InputText v-model="newStudent.name" placeholder="Name" />
      <InputText v-model.number="newStudent.age" placeholder="Age" />
      <Button label="Add" icon="pi pi-plus" @click="addStudent" />
    </div>

    <ul>
      <li v-for="s in students" :key="s.id" class="flex gap-2 mb-2">
        <InputText v-model="s.name" />
        <InputText v-model.number="s.age" />
        <Button label="Update" icon="pi pi-check" severity="success" @click="updateStudent(s)" />
        <Button label="Delete" icon="pi pi-trash" severity="danger" @click="deleteStudent(s.id)" />
      </li>
    </ul>
  </Card>
</template>
```

✅ **Checkpoint:**  
Your CRUD app should now have clean PrimeVue buttons, styled inputs, and a card layout.

---

## 📸 Part 4 – Deliverables (20 mins)

**Submit via GitHub:**
1. Commit and push your changes.
2. Take a screenshot of:
   - Your styled CRUD interface.
   - Your running API console (Node.js server).
3. Include a short reflection in your README:
   - “What difference did Tailwind and PrimeVue make in the development experience?”

---

## 🧠 Notes & Best Practices

- Keep styling consistent (same color theme and spacing).  
- Avoid inline CSS; rely on Tailwind and PrimeVue classes.  
- Remember to commit often (e.g., after setup, after styling, after testing).  
- Don’t push `node_modules` — always use `.gitignore`.

---

## 🌟 Bonus Challenge (Optional for Fast Finishers)

- Add a **Dark Mode toggle** using Tailwind’s dark theme.  
- Show a **Toast notification** when a student is added, updated, or deleted.  
- Replace your list with a **PrimeVue DataTable** for sorting and pagination.  

---

✅ **End Goal:**  
A visually enhanced, user-friendly CRUD app combining **Vue + Tailwind + PrimeVue**, demonstrating how design frameworks improve usability and maintainability.
