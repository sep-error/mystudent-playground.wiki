# 🧑‍💻 Lab Activity – CRUD API with Swagger (3 Hours)

## 🎯 Learning Objectives
- Understand RESTful API basics.  
- Build a simple CRUD API in JavaScript (Node.js + Express).  
- Document API endpoints using Swagger UI.  
- Test the API with Swagger and Postman.  

---

## ⏱ Time Breakdown (3 hours)
1. **Setup & Introduction** – 20 mins  
2. **Build CRUD API** – 70 mins  
3. **Add Swagger Documentation** – 50 mins  
4. **Wrap-up & Reflection** – 20 mins  

---

## Part 1 – Setup & Introduction (20 mins)
1. Make sure you have **Node.js** installed (`node -v`, `npm -v`).  
2. Create a new project folder or download the initial files here https://limewire.com/d/FT4Vw#T2aI7UWAxx:  
   ```bash
   mkdir crud-api-lab && cd crud-api-lab
   npm init -y
   npm install express swagger-ui-express swagger-jsdoc
   ```
3. Create a file named `server.js` inside the folder.  

---

## Part 2 – Build CRUD API (70 mins)
Copy the following into `server.js`:  

```javascript
import express from 'express';

const app = express();
app.use(express.json());

let students = []; // in-memory database
let idCounter = 1;

// CREATE
app.post('/students', (req, res) => {
  const student = { id: idCounter++, ...req.body };
  students.push(student);
  res.status(201).json(student);
});

// READ ALL
app.get('/students', (req, res) => {
  res.json(students);
});

// READ ONE
app.get('/students/:id', (req, res) => {
  const student = students.find(s => s.id == req.params.id);
  student ? res.json(student) : res.status(404).send('Not Found');
});

// UPDATE
app.put('/students/:id', (req, res) => {
  const index = students.findIndex(s => s.id == req.params.id);
  if (index !== -1) {
    students[index] = { id: parseInt(req.params.id), ...req.body };
    res.json(students[index]);
  } else {
    res.status(404).send('Not Found');
  }
});

// DELETE
app.delete('/students/:id', (req, res) => {
  students = students.filter(s => s.id != req.params.id);
  res.sendStatus(204);
});

app.listen(3000, () => console.log('API running on http://localhost:3000'));
```

Run the server:  
```bash
node server.js
```

Test with Postman or browser:  
- `POST http://localhost:3000/students` with body `{ "name": "Alice" }`  
- `GET http://localhost:3000/students`  

---

## Part 3 – Add Swagger Documentation (50 mins)
Install Swagger UI & JSDoc (already installed earlier). Add the following in `server.js`:  

```javascript
import swaggerUi from 'swagger-ui-express';
import swaggerJsdoc from 'swagger-jsdoc';

const options = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'Student CRUD API',
      version: '1.0.0',
    },
  },
  apis: ['./server.js'], // path to files with JSDoc comments
};

const swaggerSpec = swaggerJsdoc(options);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));
```

### Add Swagger Comments Above Routes
Example for GET all students:  
```javascript
/**
 * @swagger
 * /students:
 *   get:
 *     summary: Get all students
 *     responses:
 *       200:
 *         description: List of students
 */
```

Do this for **POST, GET by ID, PUT, DELETE** as well.  

Run again:  
```bash
node server.js
```
Visit [http://localhost:3000/api-docs](http://localhost:3000/api-docs) 🎉  

---
## ⚠️ Important Notes

- **Do not push the `node_modules` folder** to GitHub.  
  - `node_modules` contains all the libraries installed with `npm install`.  
  - It is **very large** and can cause problems in your repository.  
  - Instead, always include your `package.json` and `package-lock.json` files.  
  - Other developers (or your instructor) can run:
    ```bash
    npm install
    ```
    to restore all dependencies.  
---

- Always double-check your **.gitignore** file to make sure `node_modules/` is listed.  
  Example `.gitignore`:

## Part 4 – Wrap-up & Reflection (20 mins)
- Take a **screenshot of your Swagger UI** showing all CRUD endpoints.  
- Submit your `server.js` and screenshot to the instructor.  
- Discuss: Why is API documentation important in real projects?  

---

## 📊 Deliverables
- `server.js` with CRUD + Swagger documentation.  
- Screenshot of Swagger UI page.  
- Working CRUD operations tested in Swagger or Postman.  

# 📖 Key Concepts: CRUD & REST APIs  

### 🔄 CRUD  
**Definition:**  
CRUD stands for **Create, Read, Update, Delete**, the four basic operations for managing data.  

**When to use:**  
Whenever you need to store, retrieve, and manage data in an application (e.g., student records, product catalog, employee database).  

**Why important:**  
- Provides a consistent way to interact with data.  
- Forms the backbone of most applications.  
- Easy to map into database operations (SQL or NoSQL).  

**Best Practices:**  
- Keep endpoints intuitive (e.g., `/students` for collection, `/students/1` for a single record).  
- Validate input before creating or updating.  
- Return meaningful status codes (e.g., `201 Created` for POST, `404 Not Found` if record doesn’t exist).  

---

### 🌐 HTTP Methods & When to Use Them  

- **POST**  
  - *Use when:* Creating new resources.  
  - *Why:* POST sends data to the server to create something new.  
  - *Best practice:* Always return the new resource with an ID and use `201 Created`.  

- **GET**  
  - *Use when:* Reading data without modifying it.  
  - *Why:* It’s safe and repeatable; does not change server state.  
  - *Best practice:* Use query parameters for filtering (e.g., `/students?name=Alice`).  

- **PUT**  
  - *Use when:* Updating or replacing an existing resource.  
  - *Why:* Ensures the resource is fully updated in one request.  
  - *Best practice:* Provide all fields of the resource, even if unchanged.  

- **PATCH** *(optional advanced)*  
  - *Use when:* Partially updating an existing resource.  
  - *Why:* More efficient if only a few fields need updating.  
  - *Best practice:* Keep changes small and targeted.  

- **DELETE**  
  - *Use when:* Removing a resource.  
  - *Why:* Makes the system consistent by cleaning up data.  
  - *Best practice:* Return `204 No Content` to indicate success.  

---

### 📑 API (Application Programming Interface)  
**Definition:** Rules and endpoints that allow different systems or apps to talk to each other.  

**Why important:**  
- Enables modularity (frontend and backend can evolve independently).  
- Makes integration with other apps or services easier.  

**Best Practice:**  
- Follow REST conventions so developers know what to expect.  
- Keep endpoints plural nouns (`/students` not `/studentList`).  

---

### 📖 Swagger  
**Definition:** A tool that automatically generates documentation and testing UI for your API.  

**When to use:**  
- During development to test endpoints easily.  
- For teams to communicate API contracts.  

**Why important:**  
- Prevents miscommunication between frontend and backend.  
- Acts as a “living” documentation.  

**Best Practice:**  
- Always keep Swagger docs updated with your API code.  
- Include examples for request/response to help future developers.  