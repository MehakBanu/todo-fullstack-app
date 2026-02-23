
# 🚀 README.md (Professional Version)


# 📝 Todo Full-Stack Application

A full-stack Todo application built using:

- ⚙️ **Spring Boot** (Backend)
- 🗄 **H2 Database**
- ⚛️ **React + Vite** (Frontend)
- 🔗 **Axios** for API communication

---

## 📌 Features

### ✅ Backend (Spring Boot)

- Create Todo
- Get All Todos (Optional filter by completed status)
- Update Todo
- Delete Todo
- RESTful API structure
- Layered architecture (Controller → Service → Repository)
- H2 in-memory database
- CORS configuration for frontend integration

---

### ✅ Frontend (React)

- Display list of todos
- Add new todo
- Mark todo as complete/incomplete
- Delete todo
- Real-time updates after API calls
- Clean functional components using React Hooks

---

## 🏗 Project Structure

```

todo-fullstack-app/
│
├── todo-backend-app/
│   ├── src/
│   ├── pom.xml
│
└── todo-frontend/
├── src/
├── package.json

````

---

# 🚀 How to Run the Application



## 🔹 1️⃣ Run Backend (Spring Boot)

### Step 1:
Navigate to backend folder:

```bash
cd todo-backend-app
````

### Step 2:

Run application:

```bash
mvn spring-boot:run
```

Backend runs at:

```
http://localhost:8080
```

API Endpoint:

```
http://localhost:8080/api/todos
```

---

## 🔹 2️⃣ Run Frontend (React + Vite)

### Step 1:

Navigate to frontend folder:

```bash
cd todo-frontend
```

### Step 2:

Install dependencies:

```bash
npm install
```

### Step 3:

Start development server:

```bash
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# 🔧 Technologies Used

| Technology      | Purpose              |
| --------------- | -------------------- |
| Spring Boot     | Backend Framework    |
| Spring Data JPA | Database interaction |
| H2 Database     | In-memory database   |
| React           | Frontend UI          |
| Vite            | Frontend build tool  |
| Axios           | HTTP client          |

---

# ⚠️ Important Notes

* Ensure backend is running before starting frontend.
* CORS is configured to allow frontend (localhost:5173).
* `node_modules`, `target`, and `dist` folders are excluded from repository.

---

# 🎯 Learning Outcome

This project demonstrates:

* Full-stack development
* REST API design
* React state management with hooks
* API integration using Axios
* Handling CORS issues
* Debugging using browser DevTools

---

# 👩‍💻 Author

Mehak Banu

---

# ⭐ If you found this project helpful, feel free to star the repository!

