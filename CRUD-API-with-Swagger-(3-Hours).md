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

## Part 4 – Wrap-up & Reflection (20 mins)
- Take a **screenshot of your Swagger UI** showing all CRUD endpoints.  
- Submit your `server.js` and screenshot to the instructor.  
- Discuss: Why is API documentation important in real projects?  

---

## 📊 Deliverables
- `server.js` with CRUD + Swagger documentation.  
- Screenshot of Swagger UI page.  
- Working CRUD operations tested in Swagger or Postman.  
