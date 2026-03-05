# 🚀 Future CRM — Mini Lead Management System

A premium, modern **Lead Management System (Mini CRM)** built with **React**, **Node.js**, **Express**, and **MongoDB Atlas**.

---

## ✨ Features

- 📋 **Lead Management** — Add, search, and manage leads effortlessly
- 💬 **Message System** — Store and view messages directly from leads
- 🎨 **Glassmorphism Design** — State-of-the-art UI with smooth gradients and micro-animations
- 📊 **Interactive Dashboard** — Real-time stats and visual feedback
- ⚡ **Scalable Architecture** — Clean separation between frontend and backend

---

## 🛠️ Tech Stack

| Layer      | Technology                                 |
|------------|--------------------------------------------|
| Frontend   | React (Vite), Axios, Lucide React, Framer Motion |
| Backend    | Node.js, Express.js                        |
| Database   | MongoDB Atlas (Mongoose)                   |
| Styling    | Vanilla CSS with Glassmorphism system      |

---

## 📦 Prerequisites

Before running the project, make sure you have the following installed:

- [Node.js](https://nodejs.org/) **v14 or higher**
- [Git](https://git-scm.com/)
- A **MongoDB Atlas** account (or a local MongoDB instance)

---

## 🚀 How to Run the Server (Step-by-Step)

### Step 1 — Clone the Repository

```bash
git clone https://github.com/srikavya/future_fs_02.git
cd future_fs_02
```

---

### Step 2 — Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder:

```bash
# backend/.env
PORT=5000
MONGODB_URI=your_mongodb_connection_string_here
```

> 💡 Replace `your_mongodb_connection_string_here` with your actual MongoDB Atlas URI.
> Example: `mongodb+srv://<username>:<password>@cluster.mongodb.net/mini-crm?retryWrites=true&w=majority`

Start the backend server:

```bash
node server.js
```

✅ You should see:
```
✅ Connected to MongoDB Atlas
✨ Server is running on http://localhost:5000
```

---

### Step 3 — Set Up the Frontend

Open a **new terminal** and run:

```bash
cd frontend
npm install
npm run dev
```

✅ You should see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

---

### Step 4 — Open the App

Open your browser and navigate to:

```
http://localhost:5173
```

The frontend will communicate with the backend running at `http://localhost:5000`.

---

## ⚡ Run Both Frontend & Backend Together (Shortcut)

From the **root** project folder, run:

```bash
npm install
npm run dev
```

This uses `concurrently` to start both the backend and frontend simultaneously.

---

## 📁 Project Structure

```
future_fs_02/
├── backend/
│   ├── models/         # Mongoose data models
│   ├── routes/         # Express API routes
│   ├── server.js       # Main Express server
│   └── .env            # Environment variables (not committed)
├── frontend/
│   ├── src/            # React source files
│   ├── public/         # Static assets
│   └── index.html      # App entry point
├── package.json        # Root scripts (concurrently)
└── README.md
```

---

## 🌐 API Endpoints

| Method | Endpoint       | Description          |
|--------|---------------|----------------------|
| GET    | /api/leads    | Get all leads        |
| POST   | /api/leads    | Add a new lead       |
| DELETE | /api/leads/:id | Delete a lead       |

---

## 🔒 Environment Variables

Create a `backend/.env` file with:

```env
PORT=5000
MONGODB_URI=your_mongodb_atlas_connection_string
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

Built with ❤️ by **Nagisetti Jhansi Sri Kavya**
