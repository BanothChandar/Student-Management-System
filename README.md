# 🎓 Student Management System (MERN Stack)

A full-stack Student Management System built with MongoDB, Express, React, and Node.js. Includes user authentication (register/login) and full CRUD (Create, Read, Update, Delete) for student records.

## Features

- 🔐 User registration & login (JWT-based authentication)
- 📋 View all students in a searchable table
- ➕ Add new students
- ✏️ Edit existing student records
- 🗑️ Delete students
- 🔒 Protected routes (only logged-in users can manage students)

## Tech Stack

- **Frontend:** React, React Router, Axios
- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT (JSON Web Tokens), bcrypt for password hashing

## Project Structure

```
student-management-system/
├── backend/
│   ├── config/db.js
│   ├── models/User.js
│   ├── models/Student.js
│   ├── middleware/auth.js
│   ├── routes/authRoutes.js
│   ├── routes/studentRoutes.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── public/index.html
    ├── src/
    │   ├── api/api.js
    │   ├── context/AuthContext.js
    │   ├── components/Navbar.jsx
    │   ├── components/PrivateRoute.jsx
    │   ├── pages/Login.jsx
    │   ├── pages/Register.jsx
    │   ├── pages/Dashboard.jsx
    │   ├── pages/StudentForm.jsx
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## Setup Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- MongoDB installed locally, OR a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` folder (copy from `.env.example`):

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/student_management
JWT_SECRET=your_own_random_secret_key
```

> If using MongoDB Atlas, replace `MONGO_URI` with your Atlas connection string.

Start the backend server:

```bash
npm start
```

You should see:
```
MongoDB connected successfully
Server running on port 5000
```

### 2. Frontend Setup

Open a **new terminal window**:

```bash
cd frontend
npm install
npm start
```

This will open the app at `http://localhost:3000`.

### 3. Using the App

1. Go to `http://localhost:3000` — you'll be redirected to the login page.
2. Click **Register here** to create an account.
3. After registering, you'll be logged in automatically and taken to the Dashboard.
4. Use **+ Add Student** to add students, and **Edit**/**Delete** to manage them.

## Notes

- Make sure MongoDB is running locally before starting the backend (run `mongod` in a terminal, or ensure the MongoDB service is running).
- If you don't want to install MongoDB locally, sign up for a free MongoDB Atlas cluster and paste its connection string into `MONGO_URI`.
- Never commit your real `.env` file to GitHub — only `.env.example` should be committed (a `.gitignore` is already set up for this).

## License

This project is open source and available under the MIT License.
