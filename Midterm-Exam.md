# 📝 Midterm Exam – Software Engineering (Git + JavaScript)

⏱️ **Duration:** 2 hours  
📂 **Format:** Part A (Written) + Part B (Practical)  

---

## ✍️ Part A: Written Exam (40 points)

### Section 1 – Git (30 pts)
1. What is the difference between `git clone` and `git pull`? (5 pts)  
2. Write the command to create a new branch named `feature-login`. (5 pts)  
3. What does `git status` show? (5 pts)  
4. Explain what a Pull Request (PR) is and why teams use it. (5 pts)  
5. Explain the purpose of `git add` and `git commit`. (10 pts)  

---

### Section 2 – JavaScript Fundamentals (20 pts)
5. Write the output of the following code:  
   ```javascript
   let x = 5;
   let y = "5";
   console.log(x == y);
   console.log(x === y);
   ```  
   (5 pts)  

---

## 💻 Part B: Practical Exam (60 points)

### Section 1 – Git (30 pts)
1. Clone the instructor’s provided repository. (5 pts)  
2. Create a new branch named `midterm-yournamefullname`. (5 pts)  
3. Add a file `answers-yourfullname.md` and write your name inside. (5 pts)  
4. Commit the changes with message: `"Add midterm exam answers"`. (5 pts)  
5. Push your branch and open a Pull Request on GitHub. (10 pts)  

---
### Section 2 – JavaScript Fundamentals (30 pts)

Create a folder named **`midterm-js-fullname/`** in your repository (replace *fullname* with your actual full name). Inside this folder, complete the following tasks:  

#### Task A – Math Utilities (15 pts)  
1. Inside `midterm-js-fullname/`, create a file named **`mathUtils.js`**.  
2. Write and export two functions:  
   ```javascript
   export function add(a, b) { 
     return a + b; 
   }

   export function multiply(a, b) { 
     return a * b; 
   }
   ```  
3. Create another file named **`index.js`**.  
4. Import the functions from `mathUtils.js` into `index.js`.  
   ```javascript
   import { add, multiply } from './mathUtils.js';

   console.log("Add:", add(2, 3));        // 5
   console.log("Multiply:", multiply(4, 2)); // 8
   ```  
5. Run the file in VS Code terminal using:  
   ```bash
   node index.js
   ```  
   (Make sure you have `"type": "module"` in your **package.json** if you get an import/export error.)  

---

#### Task B – Student List (15 pts)  
1. Create another file in the same folder called **`students.js`**.  
2. Export an array of student objects like this:  
   ```javascript
   export const students = [
     { name: "Alice", language: "JavaScript" },
     { name: "Bob", language: "Python" }
   ];
   ```  
3. In **`index.js`**, import the array from `students.js`.  
   ```javascript
   import { students } from './students.js';
   ```  
4. Loop through the array and print each student’s name with their favorite language:  
   ```javascript
   students.forEach(s => {
     console.log(`${s.name} loves ${s.language}`);
   });
   ```  
5. Run the file again in VS Code terminal:  
   ```bash
   node index.js
   ```  
6. Expected output:  
   ```
   Add: 5
   Multiply: 8
   Alice loves JavaScript
   Bob loves Python
   ```
---
