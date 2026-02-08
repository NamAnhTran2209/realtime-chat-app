# 💬 Realtime Chat Application

A fullstack realtime chat application built with **ReactJS**, **NodeJS**, **Express**, and **Socket.io** that allows multiple users to communicate instantly over the internet.

This project demonstrates how to build a modern realtime messaging system using WebSocket technology with a clean and scalable architecture.

---

## 🚀 Live Features

* 💬 Realtime messaging with Socket.io
* 👥 Multiple users chat simultaneously
* 🟢 Online user detection
* ⚡ Instant message delivery without page reload
* 📱 Responsive UI
* 🔐 Authentication ready structure (can be extended with JWT)

---

## 🛠️ Tech Stack

### Frontend

* ReactJS
* Axios
* Socket.io Client
* CSS / TailwindCSS

### Backend

* NodeJS
* ExpressJS
* Socket.io
* MongoDB (optional for message storage)

---

## 📂 Project Structure

```
realtime-chat-app/
│
├── frontend/        # React application
├── backend/         # NodeJS + Express server
│
└── README.md
```

---

## ⚙️ Installation Guide

### 1️⃣ Clone the repository

```bash
git clone https://github.com/NamAnhTran2209/realtime-chat-app.git
cd realtime-chat-app
```

### 2️⃣ Setup Backend

```bash
cd backend
npm install
npm run dev
```

Server will run at:

```
http://localhost:5000
```

### 3️⃣ Setup Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

Frontend will run at:

```
http://localhost:3000
```

---

## 🔌 How Realtime Chat Works

1. Client connects to the server using Socket.io
2. When a user sends a message:

   * Message is emitted to the server
   * Server broadcasts it to other connected users
3. All users receive messages instantly without refreshing

---

## 🌱 Learning Objectives

This project helps practice:

* Fullstack development with React & NodeJS
* Building realtime applications using WebSocket
* REST API integration
* Project structure organization
* Git workflow & collaboration

---

## 📈 Future Improvements

* 🔐 JWT Authentication (Login/Register)
* 🧑‍🤝‍🧑 Private chat & group chat
* 📎 Send images/files
* 🔔 Notifications
* 🌙 Dark mode UI
* 🗂️ Store messages in MongoDB

---

## 👨‍💻 Author

**Nam Anh Tran**

* GitHub: [https://github.com/NamAnhTran2209](https://github.com/NamAnhTran2209)

---

## ⭐ Support

If you find this project helpful, please give it a ⭐ on GitHub to support the development.
