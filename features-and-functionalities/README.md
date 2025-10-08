# Airbnb Clone – Backend Features and Functionalities

## Overview
This document outlines the key features and functionalities of the **Airbnb Clone Backend** project.  
It serves as the foundation for the system’s architecture and guides backend development.

---

## 1. Core Features

### 🧑‍💻 User Management
- User registration and authentication (sign up, login, logout)
- Password hashing and JWT-based authentication
- Profile management (update email, name, profile picture)

### 🏠 Property Management
- Create, read, update, and delete (CRUD) property listings
- Upload property images
- Set pricing, location, and availability
- View property details and host information

### 📅 Booking System
- Search for available properties by date and location
- Create and manage bookings
- Cancel or modify existing reservations
- Track booking history per user

### 💳 Payments
- Integrate secure payment gateways (e.g., Stripe)
- Handle transactions and refunds
- Generate booking receipts

### 🗨️ Reviews & Ratings
- Allow guests to rate and review properties
- Aggregate average ratings per property
- Enable hosts to reply to reviews

### 🔐 Authentication & Authorization
- Role-based access control (Host vs Guest)
- Token verification for protected routes
- Session management

### ⚙️ Admin Dashboard
- Manage users, properties, and transactions
- Monitor system analytics

---

## 2. System Diagram

Below is a conceptual **feature diagram** showing the main system components and interactions.

![Airbnb Backend Features Diagram](../assets/features-diagram.png)

> *(Export your Draw.io diagram as `features-diagram.png` and place it inside an `assets/` folder at the root of your repository.)*

---

## 3. Tools & Technologies
- **Node.js & Express.js** – for REST API development  
- **PostgreSQL** – relational database  
- **JWT** – authentication tokens  
- **Stripe API** – for payments  
- **Draw.io / Diagrams.net** – for visual diagrams  

---

## 4. Author
**George Ibuchi**  
Backend Developer | ALX Backend Program  
