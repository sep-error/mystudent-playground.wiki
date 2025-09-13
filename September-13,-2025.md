# 🧪 JavaScript for Agile Teams Lab (3 Hours)

This file contains the detailed steps you need to follow for the lab.

---

## ⏱️ Time Allocation
- JS Fundamentals: **45 minutes**
- Modular Programming: **45 minutes**
- Debugging & Testing: **1 hour**
- Submission & Reflection: **30 minutes**

---

## Part 1: JavaScript Fundamentals (45 minutes)

### Task A: Variables & Functions
1. Create a file **`mathUtils.js`** inside `modules/` folder.
2. Write functions:
```javascript
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```
3. Create **`index.js`** and test:
```javascript
import { add, multiply } from './modules/mathUtils.js';

console.log("Add:", add(2, 3));          // 5
console.log("Multiply:", multiply(4, 2)); // 8
```
4. **Run the code:**
   - If using **VS Code**:
     - Open terminal inside VS Code (**View → Terminal**).
     - Run:
       ```bash
       node index.js
       ```
   - If you get an error with `import/export`, update **`package.json`** to include:
     ```json
     {
       "type": "module"
     }
     ```

---

### Task B: Arrays & Objects
1. Create **`students.js`** inside `modules/`.
2. Define an array of student objects:
```javascript
export const students = [
  { name: "Alice", language: "JavaScript" },
  { name: "Bob", language: "Python" },
  { name: "Charlie", language: "Java" }
];
```
3. In **`index.js`**, loop through and print:
```javascript
import { students } from './modules/students.js';

students.forEach(s => {
  console.log(`${s.name} loves ${s.language}`);
});
```
4. **Run the code:**
   - In **VS Code terminal**:
     ```bash
     node index.js
     ```
   - You should see:
     ```
     Alice loves JavaScript
     Bob loves Python
     Charlie loves Java
     ```

---

## Part 2: Modular Programming (45 minutes)

### Task A: Organizing Modules
1. Inside `modules/`, create **`team.js`**:
```javascript
import { students } from './students.js';

export function getRandomLeader() {
  const index = Math.floor(Math.random() * students.length);
  return students[index];
}
```
2. Update `index.js` to import from all modules.

---

### Task B: Collaboration (Agile)
- Work in **pairs**: each student creates one additional module (e.g., `tasks.js`, `grades.js`).
- Merge all modules into `index.js`.
- Commit changes to Git.

---

## Part 3: Debugging & Testing Basics (1 hour)

### Task A: Debugging
- Introduce a bug in `mathUtils.js`:
```javascript
export function divide(a, b) {
  return a / c; // Wrong variable name!
}
```
- Run the code and debug using:
  - `console.log()`
  - Browser DevTools breakpoints

---

### Task B: Testing with Assertions
1. Create **`test.js`**.
2. Write simple tests:
```javascript
import { add, multiply } from './modules/mathUtils.js';

console.assert(add(2, 3) === 5, "Add failed!");
console.assert(multiply(2, 4) === 8, "Multiply failed!");
console.log("All tests passed!");
```
3. Run with Node:
```bash
node test.js
```

---

## Part 4: Submission (30 minutes)

1. Push your code to your Git branch (`feature-yourname`).
2. Open a Pull Request with your lab work.
3. Create a file **`reflection.md`** and answer the reflection questions.

---

## Deliverables
- `index.js`, `modules/` folder, `test.js`
- Screenshot of debugging session
- `reflection.md` file

---

## Reflection Questions
1. How did modular programming make your code more organized?
2. What debugging strategy helped you the most?
3. Why is testing important in Agile teams?

---

🎉 Congratulations! You completed the JavaScript for Agile Teams lab!
