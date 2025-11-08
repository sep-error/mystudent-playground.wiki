# 🏫 Final Project – CHCCI High School Department Information Website

## 🎯 Objective
Develop a **responsive, informative, and visually appealing website** 
Department** using **Vue.js + Tailwind CSS + PrimeVue**, and host it publicly on **GitHub Pages**.

This project showcases teamwork, design, content organization, and proper use of version control in GitHub.

---

## 👥 Team Structure
Each team will act as a **Scrum Team**:
- **Product Owner (PO):** The Chairperson of the School Department (consult for details and content).  
- **Scrum Master:** Oversees progress, ensures collaboration.  
- **Developers (3–5):** Responsible for frontend design, routing, and content integration.

---

## 🧩 Project Requirements

### 🔹 Core Pages
Each team must design the following pages (no backend or CRUD required):

1. **Home Page**
   - Welcome message from CHCCI High School Department.  
   - Hero section with banner or carousel.  
   - Short school overview.

2. **About Page**
   - Mission, Vision, and Core Values.  
   - History of CHCCI or short description of the institution.  
   - Faculty and staff listing with profile cards.

3. **Programs Page**
   - List of high school tracks (e.g., STEM, ABM, HUMSS, TVL).  
   - Include images, descriptions, and unique features.

4. **Events Page**
   - Upcoming and past school activities or announcements.  
   - Can use simple static data (JSON or array in Vue).

5. **Contact Page**
   - School address, phone, email, and embedded Google Map.  
   - Include a simple (non-functional) contact form.

---

## 🎨 Design Guidelines
- Use **Tailwind CSS** for layout and responsiveness.  
- Use **PrimeVue** components (e.g., `Card`, `Button`, `Menubar`, `Carousel`, `Dialog`).  
- Include **school colors and logo** (ask PO for official color palette).  
- Ensure the design is professional and mobile-friendly.

---

## 🧠 Technical Requirements
- Vue 3 + Vite project structure.  
- Component-based architecture (`/components`, `/views`).  
- Routing via **Vue Router** (`/home`, `/about`, `/programs`, `/events`, `/contact`).  
- Hosted via **GitHub Pages**.  
- Repository should include a **README.md** with:
  - Team members  
  - Features summary  
  - Live site link

---

## 🪄 Suggested Timeline (3 Weeks)

| Week | Goal | Output |
|------|------|--------|
| 1 | Project setup, mockup, and routing | Basic page structure |
| 2 | Styling and content integration | Responsive layout with Tailwind + PrimeVue |
| 3 | Testing and deployment | Deployed GitHub Pages site with all pages |

---

## 🧾 Submission Requirements
- Public **GitHub repository link**.  
- **Live site link** (GitHub Pages).  
- 1–2 minute **video walkthrough** or demo.  
- **README.md** must include:
  - Team members & roles  
  - Product Owner (Chairperson consulted)  
  - Description of contributions per member

---

## 🏁 Evaluation Criteria

| Criteria | Description | Points |
|----------|--------------|--------|
| Design & Creativity | Layout, color scheme, consistency | 30 |
| Functionality | Navigation, responsiveness, usability | 25 |
| Team Collaboration | Version control, commit messages, coordination | 20 |
| Content & Accuracy | Quality of text/images from PO or official info | 15 |
| Presentation & Documentation | README and final demo video | 10 |
| **Total** |  | **100** |

---

## 🧭 Hosting Instructions (GitHub Pages)

1. Create a public repository (e.g., `chcci-hs-info-site`).  
2. Push your Vue project.  
3. Add `vite.config.js` base path (matching repo name):  
   ```js
   export default defineConfig({
     plugins: [vue()],
     base: '/chcci-hs-info-site/',
   })
   ```
4. Install the GitHub Pages deploy tool:  
   ```bash
   npm install gh-pages --save-dev
   ```
5. Add deployment script in `package.json`:  
   ```json
   "scripts": {
     "build": "vite build",
     "deploy": "npm run build && gh-pages -d dist"
   }
   ```
6. Deploy your project:  
   ```bash
   npm run deploy
   ```
7. Enable GitHub Pages in the repository settings → Pages → `gh-pages` branch.  
8. Share your **live site link** in your README and submission.

---

✅ **End Goal:**  
A creative, visually appealing, and informative that represents the school professionally — developed, version-controlled, and hosted by your team using **Vue.js + Tailwind CSS + PrimeVue + GitHub Pages**.
