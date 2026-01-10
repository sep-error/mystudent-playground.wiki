🧠 Software Engineering 2 – Laboratory Activity (3 Hours)

Mental Health & Wellness Companion

Lab 2 – Project Setup, Team Workflow & Architecture Implementation

Duration: 3 Hours
Prerequisite: Lab 1 (Requirements, Diagrams, Wireframes) must be completed.

⸻

🎯 Learning Objectives

By the end of this lab, you should be able to:
	•	Convert requirements and wireframes into a real Vue project
	•	Set up a proper frontend project structure
	•	Configure Vue Router
	•	Set up GitHub collaboration workflow
	•	Map user stories → pages → components
	•	Push a clean project structure to GitHub

⸻

🧠 Project Context

You are now starting the actual development phase of your:

🧠 Mental Health & Wellness Companion Website

Features will include:
	•	Home page
	•	Breathing exercises page
	•	Wellness tips page
	•	AI support page (next lab)

Today’s focus: Foundation & Structure, not full features yet.

⸻

🧪 3-Hour Lab Breakdown

⸻

🕐 Hour 1 — Project & Git Workflow Setup (60 mins)

⸻

✅ Activity 1: Create Team GitHub Repository (15 mins)
	1.	One member creates a GitHub repo:

mental-health-wellness-app

	2.	Add collaborators (teammates).
	3.	Clone the repo:

git clone https://github.com/ORG/mental-health-wellness-app.git
cd mental-health-wellness-app


⸻

✅ Activity 2: Create Vue Project Using Vite (30 mins)

npm create vue@latest .
npm install
npm run dev

Choose:
	•	Vue Router: ✅ YES
	•	TypeScript: ❌ NO (unless you want)
	•	ESLint/Prettier: optional

Confirm it runs at:

http://localhost:5173


⸻

✅ Activity 3: First Commit (15 mins)

git add .
git commit -m "Initial Vue project setup"
git push


⸻

🕑 Hour 2 — Project Structure & Routing (60 mins)

⸻

✅ Activity 4: Create Folder Structure (20 mins)

Inside src/:

src/
  components/
    Navbar.vue
    Footer.vue
  views/
    Home.vue
    Breathing.vue
    Wellness.vue
    AiSupport.vue
  services/
  assets/


⸻

✅ Activity 5: Configure Vue Router (25 mins)

Edit src/router/index.js:

import { createRouter, createWebHistory } from 'vue-router'

import Home from '../views/Home.vue'
import Breathing from '../views/Breathing.vue'
import Wellness from '../views/Wellness.vue'
import AiSupport from '../views/AiSupport.vue'

const routes = [
  { path: '/', component: Home },
  { path: '/breathing', component: Breathing },
  { path: '/wellness', component: Wellness },
  { path: '/ai-support', component: AiSupport },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router


⸻

✅ Activity 6: Create Page Placeholders (15 mins)

Example Home.vue:

<template>
  <div class="p-6">
    <h1 class="text-3xl font-bold">Mental Health & Wellness</h1>
    <p>Welcome to your wellness companion.</p>
  </div>
</template>

Do similar for:
	•	Breathing.vue
	•	Wellness.vue
	•	AiSupport.vue

⸻

🕒 Hour 3 — Layout, Navigation & Requirements Mapping (60 mins)

⸻

✅ Activity 7: Create Layout Components (20 mins)

Navbar.vue

<template>
  <nav class="p-4 bg-blue-600 text-white flex gap-4">
    <RouterLink to="/">Home</RouterLink>
    <RouterLink to="/breathing">Breathing</RouterLink>
    <RouterLink to="/wellness">Wellness</RouterLink>
    <RouterLink to="/ai-support">AI Support</RouterLink>
  </nav>
</template>

Use in App.vue:

<template>
  <Navbar />
  <RouterView />
  <Footer />
</template>


⸻

✅ Activity 8: Map User Stories to Pages (20 mins)

Create file:

docs/requirements_mapping.md

Example:

# Requirements Mapping

| User Story | Page | Component |
|------------|------|-----------|
| View breathing exercises | Breathing Page | BreathingGuide.vue |
| Get AI support | AI Support Page | AiChatBox.vue |
| Read wellness tips | Wellness Page | TipsList.vue |


⸻

✅ Activity 9: Update README (10 mins)

Minimum content:

# Mental Health & Wellness Companion

## Team Members
- Name 1 – Role
- Name 2 – Role

## Project Description
A wellness awareness website with AI-powered supportive messages.

## Pages
- Home
- Breathing
- Wellness
- AI Support


⸻

✅ Activity 10: Commit & Push (10 mins)

git add .
git commit -m "Added project structure, routing, and layout"
git push


⸻

📤 Final Deliverables (Checked in GitHub)
	•	Vue project runs
	•	Router works for all pages
	•	Navbar & layout present
	•	Proper folder structure
	•	requirements_mapping.md
	•	Clean README.md
	•	Proper commits

⸻

📝 Rules
	•	❌ Do NOT commit node_modules
	•	❌ Do NOT commit .env files
	•	✅ Use meaningful commit messages

⸻

🏁 End of Lab 2

Next Lab:

🤖 Lab 3 – AI Integration (HuggingFace AI Advisor)
