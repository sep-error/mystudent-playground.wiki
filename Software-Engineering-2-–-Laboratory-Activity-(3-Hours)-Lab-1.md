# 🧠 Software Engineering 2 – Laboratory Activity (3 Hours)
## Mental Health & Wellness Companion Website (With Free AI Integration)
### Lab 1 – Requirements, Architecture, and Prototype Planning  
**Duration:** 3 Hours  
**Goal:** Begin the foundation of the final project with proper engineering documentation and initial AI testing.

---

# 🎯 Learning Objectives
By the end of this 3-hour lab, students should be able to:

- Understand the scope of the Mental Health & Wellness project  
- Write effective user stories with acceptance criteria  
- Create a use case diagram or data flow diagram  
- Draft the system architecture and UI wireframes  
- Test a free AI model using HuggingFace API  
- Document everything and push it to GitHub  

This project promotes mental health awareness while practicing engineering discipline.

---

# 🧠 Project Background
The **Mental Health & Wellness Companion** is a static informational website designed to promote:

- Healthy habits  
- Relaxation techniques  
- Stress reduction  
- Breathing exercises  
- Daily positivity  
- Mental health awareness  

It will also include **AI-generated supportive messages** using a **free HuggingFace model** (no API key required).

No login, no CRUD — purely informational + AI assistance.

---

# 🧪 3-Hour Lab Breakdown

---

# 🕐 Hour 1 — Requirements Engineering (60 mins)

## ✅ Activity 1: Define the Vision (10 mins)
Each team must answer:

1. Who are the users?  
2. What core value does this site provide?  
3. What important wellness topics should be included? (at least 4)  

Save as `project_overview.md`.

---

## ✅ Activity 2: Write 10 User Stories (30 mins)

User story format:

```
As a <user>,
I want <feature>,
so that <benefit>.
```

5 must include acceptance criteria using Gherkin:

```
Given ...
When ...
Then ...
```

Save as `user_stories.md`.

---

## ✅ Activity 3: Prioritize Using MoSCoW Method (20 mins)

Table:

| Priority | Features |
|----------|----------|
| MUST | Daily messages, Breathing guide, AI support |
| SHOULD | Relaxation tips |
| COULD | Dark mode |
| WON'T | Accounts, login |

Save as `moscow.md`.

---

# 🕑 Hour 2 — Architecture & Diagramming (50 mins)

## ✅ Activity 4: System Architecture Diagram (25 mins)

Minimum components:
- Browser  
- Vue frontend  
- HuggingFace API  
- GitHub Pages hosting  

Save as `architecture.png`.

---

## ✅ Activity 5: Use Case OR Data Flow Diagram (25 mins)

Choose one:
- **Use Case Diagram**
- **Data Flow Diagram**

Save as `usecase.png` or `dfd.png`.

---

# 🕒 Hour 3 — UI Planning + AI Test (60 mins)

## ✅ Activity 6: Wireframes (30 mins)

Pages required:
- Home  
- Breathing Exercises  
- AI Support Page  

Save inside:

```
/wireframes
   home.png
   breathing.png
   ai_support.png
```

---

## ✅ Activity 7: AI Test (15 mins)

Run:

```js
const response = await fetch(
  "https://api-inference.huggingface.co/models/google/flan-t5-large",
  {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      inputs: "Give a short calming message for someone feeling stressed."
    })
  }
);

const result = await response.json();
console.log(result[0].generated_text);
```

Save screenshot as `ai_test_output.png`.

---

## ✅ Activity 8: Push to GitHub (15 mins)

Repo name: `mental-health-lab1`

Structure:

```
project_overview.md
user_stories.md
moscow.md
architecture.png
usecase.png / dfd.png
wireframes/
ai_test_output.png
README.md
```

---

# 📤 Final Deliverables Checklist

- [ ] Project overview  
- [ ] User stories  
- [ ] MoSCoW analysis  
- [ ] Architecture diagram  
- [ ] Use case or DFD  
- [ ] Wireframes  
- [ ] AI test screenshot  
- [ ] GitHub repo  

---

# ✔ End of Lab 1
Students are ready for development in the next session.
