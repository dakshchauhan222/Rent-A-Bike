# 🚲 Rent-A-Bike System

A full-stack Bike Rental Management System built using the MERN Stack that enables users to browse available bikes, make bookings, and manage rentals online while providing administrators with a centralized dashboard to manage bikes, bookings, and users efficiently.

---

## 📖 Overview

The Rent-A-Bike System is designed to digitize and simplify the bike rental process. Instead of relying on traditional manual rental methods, users can easily explore available bikes, view rental details, and reserve bikes through an intuitive web interface.

The platform also includes an administrative dashboard that allows administrators to manage bike inventory, monitor bookings, update availability, and oversee customer activities in real time.

This project demonstrates the implementation of a complete full-stack web application using modern technologies including MongoDB, Express.js, React.js, and Node.js.

---

## 🎯 Problem Statement

Traditional bike rental services often require customers to visit rental locations physically or rely on manual booking systems. This process can be time-consuming and inefficient.

The Rent-A-Bike System addresses these challenges by providing:

- Online bike browsing and booking
- Real-time bike availability management
- Centralized booking records
- Secure user authentication
- Efficient rental management for administrators

---

## ✨ Features

### 👤 User Features

- User Registration and Login
- Secure JWT Authentication
- Browse Available Bikes
- View Detailed Bike Information
- Search and Filter Bikes
- Book Bikes Online
- Manage Bookings
- View Rental History
- Profile Management
- Responsive User Interface

### 🔧 Admin Features

- Admin Dashboard
- Add New Bikes
- Update Bike Information
- Delete Bikes
- Manage Bookings
- Monitor User Activities
- Manage Bike Availability
- Rental Management System

---

## 🛠️ Tech Stack

### Frontend

- React.js
- React Router DOM
- Axios
- Tailwind CSS / Bootstrap
- HTML5
- CSS3
- JavaScript (ES6+)

### Backend

- Node.js
- Express.js

### Database

- MongoDB
- Mongoose

### Authentication & Security

- JSON Web Token (JWT)
- Bcrypt.js
- Protected Routes
- Role-Based Authorization

### Development Tools

- Git
- GitHub
- VS Code
- Postman

---

## 🏗️ System Architecture

```text
Frontend (React.js)
        │
        │ REST API Calls
        ▼
Backend (Node.js + Express.js)
        │
        │ Database Operations
        ▼
MongoDB Database
```

---

## 📂 Project Structure

```text
Rent-A-Bike/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   └── App.js
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── .env
├── package.json
└── README.md
```

---

## 🗄️ Database Design

### Users Collection

| Field | Type |
|---------|---------|
| Name | String |
| Email | String |
| Password | String |
| Role | String |
| CreatedAt | Date |

### Bikes Collection

| Field | Type |
|---------|---------|
| Bike Name | String |
| Brand | String |
| Model | String |
| Price Per Hour | Number |
| Availability | Boolean |
| Image | String |
| Description | String |

### Bookings Collection

| Field | Type |
|---------|---------|
| User ID | ObjectId |
| Bike ID | ObjectId |
| Booking Date | Date |
| Rental Duration | Number |
| Total Cost | Number |
| Status | String |

---

## 🔄 Application Workflow

### User Workflow

```text
Register/Login
      ↓
Browse Bikes
      ↓
View Bike Details
      ↓
Select Rental Duration
      ↓
Book Bike
      ↓
Booking Confirmation
      ↓
Rental History
```

### Admin Workflow

```text
Admin Login
      ↓
Dashboard
      ↓
Manage Bikes
      ↓
Manage Bookings
      ↓
Update Availability
      ↓
Monitor Rentals
```

---

## 🔒 Security Features

- Password Hashing using Bcrypt.js
- JWT-Based Authentication
- Protected Routes
- Secure API Endpoints
- Role-Based Access Control
- Input Validation
- Error Handling Middleware

---

## 📱 Responsive Design

The application is fully responsive and optimized for:

- Desktop Devices
- Tablets
- Mobile Phones

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Full-Stack Web Development
- RESTful API Development
- Authentication and Authorization
- MongoDB Database Management
- React State Management
- Frontend and Backend Integration
- Git and GitHub Workflow
- Project Deployment Strategies

---

## 📈 Project Highlights

- MERN Stack Architecture
- JWT Authentication System
- Role-Based Access Control
- Responsive UI Design
- RESTful API Integration
- CRUD Operations
- Secure Data Handling
- Real-Time Rental Management

⭐ If you found this project useful, consider giving it a star on GitHub.