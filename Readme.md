# 🔐 Authentication System

A simple authentication system built using Node.js, Express.js, PostgreSQL, EJS, and bcrypt.

This project demonstrates user registration, login authentication, password hashing, and database integration.

---

## 🚀 Features

- User Registration
- User Login
- Password Hashing with bcrypt
- PostgreSQL Database Integration
- EJS Templating
- Express.js Backend
- Secure Password Storage

---

## 🛠️ Tech Stack

### Backend
- Node.js
- Express.js

### Database
- PostgreSQL

### Authentication
- bcrypt

### Frontend
- EJS
- Bootstrap

---

## 📂 Project Structure

```text
authentication-system/
│
├── public/
│   └── css/
│
├── views/
│   ├── partials/
│   ├── home.ejs
│   ├── login.ejs
│   ├── register.ejs
│   └── secrets.ejs
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/sanjay7978/authentication-system.git
```

### 2. Navigate to the project directory

```bash
cd authentication-system
```

### 3. Install dependencies

```bash
npm install
```

### 4. Create a PostgreSQL database

Create a database named:

```sql
secrets
```

Create a users table:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

### 5. Configure environment variables

Create a `.env` file in the root directory:

```env
DB_USER=postgres
DB_HOST=localhost
DB_NAME=secrets
DB_PASSWORD=your_password
DB_PORT=5432
```

### 6. Start the server

```bash
node server.js
```

Server will run on:

```text
http://localhost:3000
```

---

## 📸 Screenshots

### Home Page

_Add screenshot here_

### Register Page

_Add screenshot here_

### Login Page

_Add screenshot here_

### Secret Page

_Add screenshot here_

---

## 🎯 Learning Outcomes

Through this project I learned:

- Express.js routing
- PostgreSQL database integration
- Password hashing using bcrypt
- Authentication workflows
- EJS templating
- Backend development fundamentals
- Environment variable management

---

## 🔒 Security

Passwords are never stored in plain text.

User passwords are hashed using bcrypt before being stored in the PostgreSQL database.

---

## 🚧 Future Improvements

- Express Sessions
- Passport.js Authentication
- Google OAuth Login
- User Dashboard
- Logout Functionality
- Flash Messages
- Improved UI/UX

---

## 👨‍💻 Author

Sanjay Repaka

B.Tech CSE Student | Full Stack Development | DSA | AI/ML

GitHub: https://github.com/yourusername