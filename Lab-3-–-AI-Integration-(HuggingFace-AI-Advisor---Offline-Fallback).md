# 🤖 Software Engineering 2 – Laboratory Activity (3 Hours)
## Mental Health & Wellness Companion
### Lab 3 – AI Integration (Groq AI Advisor + Offline Fallback)

**Duration:** 3 Hours  
**Prerequisite:** Lab 2 (Vue project structure & routing)

---

# 🎯 Learning Objectives

By the end of this lab, students should be able to:

- Understand how to integrate AI into a web application
- Call a public AI API from JavaScript
- Create a service layer for AI requests
- Display AI-generated messages in Vue
- Implement a fallback solution when AI API is blocked
- Handle loading states and errors gracefully

---

# 🧠 Project Context

The **Mental Health & Wellness Companion** will include an:

> 🧠 **AI Mood Support Page**

This page allows users to:
- Describe how they feel
- Receive a **short, supportive, calming message** from AI

⚠️ Important:
- This is for **awareness and encouragement only**
- NOT for diagnosis or medical advice

---

# 🌐 AI Source

Primary model (fast & free tier):
```
llama-3.1-8b-instant
```
Endpoint:
```
https://api.groq.com/openai/v1/chat/completions
```

⚠️ You will need a **free API Key** from [console.groq.com](https://console.groq.com).

---

# 🧪 3-Hour Lab Breakdown

## 🕐 Hour 1 — Prepare & Test (60 mins)

### ✅ Activity 1: Test Groq API (Optional if network allows) — 20 mins

Test in browser DevTools console or Node:


// 1. Get a key from console.groq.com
const API_KEY = "gsk_..."; 

const response = await fetch( "https://api.groq.com/openai/v1/chat/completions", { method: "POST", headers: { "Authorization": "Bearer API_KEY", "Content-Type": "application/json" }, body: JSON.stringify({ model: "llama-3.1-8b-instant", messages: [{ role: "user", content: "Give a short calming message for someone feeling stressed." }] }) } );

const response = await fetch(
  "https://api.groq.com/openai/v1/chat/completions",
  {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${API_KEY}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      model: "llama-3.1-8b-instant",
      messages: [{ 
        role: "user", 
        content: "Give a short calming message for someone feeling stressed." 
      }]
    })
  }
);

const result = await response.json();
console.log(result.choices[0].message.content);
```

**Windows (Command Prompt):**
```cmd
curl -X POST "https://api.groq.com/openai/v1/chat/completions" ^
  -H "Authorization: Bearer <YOUR_API_KEY>" ^
  -H "Content-Type: application/json" ^
  -d "{\"model\": \"llama-3.1-8b-instant\", \"messages\": [{\"role\": \"user\", \"content\": \"Give a short calming message for someone feeling stressed.\"}]}"
```

> **Windows (PowerShell):**
```powershell
$headers = @{
  "Authorization" = "Bearer <YOUR_API_KEY>"
  "Content-Type" = "application/json"
}
$body = @{
  model = "llama-3.1-8b-instant"
  messages = @(
    @{ role = "user"; content = "Give a short calming message for someone feeling stressed." }
  )
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://api.groq.com/openai/v1/chat/completions" -Method Post -Headers $headers -Body $body
```

If successful:
- Screenshot the output
- Save as: `ai_test_online.png`

---

### ⚠️ If AI Is BLOCKED by Network

Some school networks block:
- Groq API
- Public AI APIs
- Cloud inference endpoints

👉 We will use an **OFFLINE FALLBACK MODE** so the app still works.

---

### ✅ Activity 2: Create Local Fallback Messages — 20 mins

Create file:

```
src/services/fallbackMessages.js
```

```js
export const fallbackMessages = [
  "Take a deep breath. You are doing better than you think.",
  "It's okay to rest. You don't have to solve everything today.",
  "Small steps still move you forward.",
  "You matter. Your effort matters.",
  "Pause. Breathe. Continue when you're ready.",
  "Be kind to yourself. You're learning and growing.",
];
```

---

### ✅ Activity 3: Test Fallback Generator — 20 mins

Test in console:

```js
import { fallbackMessages } from './fallbackMessages'

const msg = fallbackMessages[Math.floor(Math.random() * fallbackMessages.length)]
console.log(msg)
```

Screenshot:
```
ai_test_fallback.png
```

---

## 🕑 Hour 2 — Create AI Service with Auto-Fallback (60 mins)

### ✅ Activity 4: Create AI Service Layer — 30 mins

Create file:

```
src/services/aiService.js
```

```js
import { fallbackMessages } from './fallbackMessages'

// ⚠️ In a real app, use environment variables (import.meta.env.VITE_GROQ_API_KEY)
const API_KEY = "gsk_..." // Replace with your Groq API Key

export async function getAiMessage(prompt) {
  try {
    const response = await fetch(
      "https://api.groq.com/openai/v1/chat/completions",
      {
        method: "POST",
        headers: {
          "Authorization": `Bearer ${API_KEY}`,
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          model: "llama3-8b-8192",
          messages: [
            { role: "system", content: "You are a supportive mental health companion." },
            { role: "user", content: prompt }
          ]
        })
      }
    )

    const result = await response.json()

    // Groq (OpenAI-compatible) response structure
    if (result.choices && result.choices[0]?.message?.content) {
      return result.choices[0].message.content
    }

    throw new Error("Invalid AI response")

  } catch (error) {
    console.warn("AI API failed, using fallback:", error)

    const random =
      fallbackMessages[Math.floor(Math.random() * fallbackMessages.length)]

    return random
  }
}
```

---

### ✅ Activity 5: Test Service — 30 mins

In `main.js` or temporary test:

```js
import { getAiMessage } from './services/aiService'

getAiMessage("I feel tired and stressed").then(console.log)
```

Screenshot:
```
ai_service_test.png
```

---

## 🕒 Hour 3 — Build AI Support Page UI (60 mins)

### ✅ Activity 6: Create AI Support Page — 40 mins

File:
```
src/views/AiSupport.vue
```

```vue
<script setup>
import { ref } from 'vue'
import { getAiMessage } from '../services/aiService'

const mood = ref("")
const aiMessage = ref("")
const loading = ref(false)

const askAI = async () => {
  loading.value = true
  aiMessage.value = await getAiMessage(
    "Give a supportive message for someone who feels: " + mood.value
  )
  loading.value = false
}
</script>

<template>
  <div class="p-6 max-w-xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">AI Mood Support</h1>

    <textarea
      v-model="mood"
      class="border p-2 w-full rounded"
      rows="3"
      placeholder="Describe how you feel..."
    ></textarea>

    <button
      @click="askAI"
      class="mt-4 bg-blue-600 text-white px-4 py-2 rounded"
    >
      Get Support Message
    </button>

    <div class="mt-6 p-4 bg-green-50 rounded shadow">
      <p v-if="loading">AI is thinking...</p>
      <p v-else>{{ aiMessage }}</p>
    </div>

    <p class="text-xs text-gray-500 mt-4">
      ⚠️ This is not medical advice. For serious concerns, please consult a professional.
    </p>
  </div>
</template>
```

---

### ✅ Activity 7: Test in Browser — 20 mins

```bash
npm run dev
```

Go to:
```
/ai-support
```

Screenshot:
```
ai_page_working.png
```

---

# 📤 Deliverables

Commit:

- `src/services/aiService.js`
- `src/services/fallbackMessages.js`
- `src/views/AiSupport.vue`
- Screenshots:
  - `ai_test_online.png` (if available)
  - `ai_test_fallback.png`
  - `ai_service_test.png`
  - `ai_page_working.png`

---

# 📊 Grading Rubric (100 pts)

| Item | Points |
|------|--------|
| Fallback messages implemented | 15 |
| AI service with try/catch | 20 |
| Vue AI page works | 25 |
| UI shows loading & result | 10 |
| Screenshots provided | 10 |
| Git commit & push | 10 |
| Code cleanliness | 10 |
| **TOTAL** | **100** |

---

# 🧑‍🏫 Simplified Path

If you are struggling:

- Skip Groq online test
- Only use `fallbackMessages.js`
- Make `getAiMessage()` return random fallback message
- Make the Vue page display messages correctly

👉 You can still get **up to 70%** with this version.

---

# 🚀 Challenge Tasks

Choose any:

- Add mood categories (stress, sad, tired, anxious)
- Add message history list
- Add emoji reaction buttons
- Add character limit + validation
- Add retry button
- Add switch: "Online AI / Offline Mode"

---

# ⚠️ Important Rules

- ❌ Do NOT claim this is medical AI
- ❌ Do NOT generate diagnosis
- ✅ Only supportive, general wellness messages
- ✅ Must work even if AI API is blocked

---

# 🏁 End of Lab 3

Next Lab:

> 🎨 **Lab 4 – Styling with Tailwind + PrimeVue**
