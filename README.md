# StepUp Fullstack E-Commerce

A full-stack e-commerce web application built with **Angular**, **Node.js**, **Express**, **MongoDB**, and **Docker**.
It includes user shopping features, admin management, and analytics dashboard.

---

## 🚀 Features

### 👤 User Features

* User authentication (signup/signin)
* Browse products
* Add to cart
* Checkout with shipping address
* Place orders
* View order history
* Generate invoice

### 🛠️ Admin Features

* Admin dashboard analytics
* Product management (CRUD)
* Order management
* User management
* Order status updates
* Shipping label generation

### 📊 Dashboard

* Total revenue
* Sales analytics
* Order status breakdown
* Monthly statistics
* Revenue trend charts

---

## 🏗️ Tech Stack

**Frontend**

* Angular 16
* RxJS
* TypeScript
* Nginx (production)

**Backend**

* Node.js
* Express.js
* MongoDB (Mongoose)
* JWT Authentication

**DevOps**

* Docker
* Docker Compose

---

## 📁 Project Structure

```
stepup-fullstack/
├── StepUp-frontend/   # Angular app
├── StepUp-backend/    # Node/Express API
└── docker-compose.yml
```

---

## ⚙️ Environment Variables

Create `.env` inside **StepUp-backend**:

```
PORT=5000
MONGO_URI=mongodb://mongo:27017/stepUp
JWT_KEY=supersecretkey

ADMIN_NAME=Super Admin
ADMIN_EMAIL=admin@stepup.com
ADMIN_PASSWORD=123123
```

---

## 🐳 Run with Docker (Recommended)

### 1️⃣ Build and start

```bash
docker compose up --build
```

### 2️⃣ Access app

* Frontend: http://localhost:4200
* Backend API: http://localhost:5000
* MongoDB: mongodb://localhost:27017

---

## 💻 Run Locally (Without Docker)

### Backend

```bash
cd StepUp-backend
npm install
npm run dev
```

### Frontend

```bash
cd StepUp-frontend
npm install
ng serve
```

---

## 🔐 Default Admin Login

```
Email: admin@stepup.com
Password: 123123
```

---

## 📸 Key Modules

* Authentication module
* Cart & Checkout
* Orders system
* Admin analytics dashboard
* Product management
* User management

---

## 🚀 Future Improvements

* Online payment integration
* Email notifications
* Advanced analytics (Mongo aggregation)
* WebSocket real-time updates
* CI/CD pipeline
* Kubernetes deployment

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is for educational purposes.
