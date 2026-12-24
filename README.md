# shopkart-backend 🛒

> **Customer accounts API for ShopKart: register, log in, profile and password change.**

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-Backend-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![Database](https://img.shields.io/badge/Database-MongoDB_/_Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## 📖 Overview

`shopkart-backend` is a small REST API for customer accounts, built with Express and MongoDB. It was the first step of the ShopKart project and covers authentication only. It has no products, cart or orders.

Work continued in **[mern-starter](https://github.com/satyamshh967/mern-starter)**, which has the full store: products, cart, wishlist, orders and payments.

---

## ✨ Features

| Method | Endpoint | Purpose | Login needed |
|---|---|---|---|
| `POST` | `/customers/register` | Create an account | No |
| `POST` | `/customers/login` | Log in | No |
| `GET` | `/customers/me` | Get your profile | Yes |
| `POST` | `/customers/logout` | Log out | Yes |
| `PATCH` | `/customers/change-password` | Change your password | Yes |

- Passwords are hashed with `bcrypt`.
- Sessions use a `JWT` in an HttpOnly cookie, valid for 7 days.

---

## 📁 Project Structure

```text
├── controllers/    # Customer account logic
├── middlewares/    # Login check for protected routes
├── models/         # Customer schema
├── routes/         # /customers routes
├── utils/          # JWT creation
├── server.js       # Entry point and database connection
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js (v18+)**
- **MongoDB** (local instance or MongoDB Atlas)

### Setup & Run
```bash
# Clone the repository
git clone https://github.com/satyamshh967/shopkart-backend.git
cd shopkart-backend

# Install dependencies
npm install

# Configure environment variables, then set MONGO_URI and JWT_SECRET in .env
cp .env.example .env

# Start the server on http://localhost:5000
node server.js
```

---

## 👤 Author
- **Satyam Sharma** - [@satyamshh967](https://github.com/satyamshh967)
