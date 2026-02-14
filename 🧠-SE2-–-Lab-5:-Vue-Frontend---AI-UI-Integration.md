# 🧠 SE2 – Lab 5: Vue Frontend + AI UI Integration (3 Hours)

## 📌 Overview
In this lab, students will build a **Vue.js frontend** that connects to:
- CRUD API (Lab 4)
- AI Advisor endpoint
- MySQL-backed mental health & wellness system

---

## 🎯 Learning Objectives
- Build Vue components
- Integrate backend APIs
- Display AI-generated wellness responses
- Apply basic UI/UX principles

---

## ⏱️ Time Breakdown
- Setup & Review: 30 mins
- Core Development: 90 mins
- Enhancements: 45 mins
- Submission: 15 mins

---

## 🏗️ Part 1 – Create Vue Project

```bash
npm create vue@latest mental-health-ui
cd mental-health-ui
npm install
npm run dev
```

📸 Screenshot required

---

## 🌐 Part 2 – API Service Setup

```bash
npm install axios
```

Create `src/services/api.js`:

```js
import axios from 'axios';

export default axios.create({
  baseURL: 'http://localhost:3000'
});
```

📸 Screenshot required

---

## 🧍 Part 3 – Mood Input Component

Create `src/components/MoodForm.vue`:

```vue
<template>
  <div>
    <h2>Mood Check-in</h2>
    <input v-model="name" placeholder="Your name" />
    <textarea v-model="mood" placeholder="How are you feeling today?"></textarea>
    <button @click="submitMood">Submit</button>
    <p v-if="aiMessage">AI Advisor: {{ aiMessage }}</p>
  </div>
</template>

<script>
import api from '../services/api';

export default {
  data() {
    return { name: '', mood: '', aiMessage: '' };
  },
  async submitMood() {
    const res = await api.post('/mood', {
      full_name: this.name,
      mood_text: this.mood
    });
    this.aiMessage = res.data.ai_message;
  }
};
</script>
```

📸 Screenshot required

---

## 🖥️ Part 4 – App Integration

Edit `src/App.vue`:

```vue
<template>
  <MoodForm />
</template>

<script>
import MoodForm from './components/MoodForm.vue';
export default { components: { MoodForm } };
</script>
```

📸 Screenshot required

---

## ⭐ Extra Credit
- Loading spinner
- Mood history list
- Error handling UI

📸 Screenshot required

---

## 📤 Submission
Email all screenshots to:
**seperror@gmail.com**

Subject:
SE2 Lab 5 – Full Name

---

## 📊 Grading Rubric
Vue Setup – 15  
API Integration – 25  
AI Display – 25  
UI/UX – 15  
Screenshots – 10  
Extra Credit – +10

---

## ⚠️ Notes
🚫 Do not push node_modules or API keys.
