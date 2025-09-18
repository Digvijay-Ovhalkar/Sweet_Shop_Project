# 🍬 Sweet Shop Management System

A **full-stack web application** for managing sweets inventory, purchases, and user authentication.
Built with **React, Node.js, Express, PostgreSQL, and Prisma**.

---

## 🚀 Features

* 🔑 User authentication (JWT login & registration)
* 👤 Role-based access (**user & admin**)
* 🍭 Manage sweets (add, update, delete – admin only)
* 🛒 Purchase sweets (stock decreases automatically)
* 🔍 Search & filter by name, category, or price
* 📊 Admin dashboard with stock management

---

## 🛠 Tech Stack

* **Frontend:** React + Vite + TypeScript
* **Backend:** Node.js + Express + Prisma ORM
* **Database:** PostgreSQL
* **Auth:** JWT + Bcrypt
* **Testing:** Jest (backend), Vitest (frontend)

---

## ⚡ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/sweet-shop.git
cd sweet-shop
```

### 2️⃣ Setup Environment

Create `.env` file:

```
DATABASE_URL="postgresql://postgres:password@localhost:5432/sweets_db?schema=public"
JWT_SECRET=supersecret
PORT=4000
VITE_API_URL=http://localhost:4000
```

### 3️⃣ Run Backend

```bash
cd backend
npm install
npx prisma migrate dev --name init
npm run dev
```

👉 Runs at: [http://localhost:4000](http://localhost:4000)

### 4️⃣ Run Frontend

```bash
cd frontend
npm install
npm run dev
```

👉 Runs at: [http://localhost:5173](http://localhost:5173)

---

## 📸 Screenshots (Optional)

* Dashboard with sweets list
* Purchase flow
* Admin panel

---

## 👨‍💻 Author
Digvijay Ovhalkar
[digvijayovhalkar21@gmail.com](mailto: digvijayovhalkar21@gmail.com)
[Sweet Shop Project](https://github.com/Digvijay-Ovhalkar/Sweet_Shop_Project.git)

