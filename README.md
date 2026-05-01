# postman-api-testing

# 📦 MERN CRUD – Students Portal

This project demonstrates a basic **MERN (MongoDB, Express, React, Node.js)** CRUD application for managing student data. It also includes API testing using Postman and process management with PM2.

---

## 🚀 Project Setup & Installation

### 1️⃣ Clone or Create Project Folder

```bash
mkdir MERN_CURD
cd MERN_CURD
```

---

## ⚙️ Backend Setup

```bash
cd backend
npm install cors mongoose express
npm install
npm install -g pm2
```

### ▶️ Start Backend Server with PM2

```bash
pm2 start server --name "Students Portal"
```

---

## 💻 Frontend Setup

```bash
cd frontend
npm install sweetalert2
npm start
```

---

## 🔌 API Testing with Postman

Use Postman to test your APIs.

---

### 📥 GET All Students

* Method: **GET**
* URL:

```bash
http://localhost:5000/students
```

* Click **Send**

---

### ➕ Add New Student

* Method: **POST**
* URL:

```bash
http://localhost:5000/students/add
```

* Go to **Body → raw → JSON**
* Paste:

```json
{
  "name": "Bhagat Varun",
  "email": "bhagatvarun@gmail.com",
  "course": "Cloud & Application Development"
}
```

* Click **Send**
* ✅ Response: `201 Created`

---

### 🔄 Update Student

* Method: **PUT**
* URL:

```bash
http://localhost:5000/students/update/<STUDENT_ID>
```

📌 Example:

```bash
http://localhost:5000/students/update/69f094484dd7d3e71c2264c0
```

* Click **Send**
* ✅ Response: `200 OK`

---

### ❌ Delete Student

* Method: **DELETE**
* URL:

```bash
http://localhost:5000/students/delete/<STUDENT_ID>
```

📌 Example:

```bash
http://localhost:5000/students/delete/69f094484dd7d3e71c2264c0
```

* Click **Send**
* ✅ Response: `200 OK`

---

## 🗄️ Database Connection

Use **MongoDB Compass**:

* Connection URL:

```bash
mongodb://localhost:27017
```

* View and manage student records
* Copy **ObjectId** for Update/Delete operations

---

## 🔄 Final Steps

* After any operation (POST/PUT/DELETE):

  * Refresh **Frontend UI**
  * Refresh **MongoDB Compass**
  
---

---
