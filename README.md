# 🚀 RentEase – Peer-to-Peer Rental Management Platform

RentEase is a full-stack MERN application that enables users to rent, lend, and manage items through a secure and structured rental ecosystem. The platform provides role-based access, booking workflows, item management, and administrative controls to ensure a transparent and trustworthy rental experience.

## 🌟 Overview

The sharing economy is growing rapidly, but renting personal items often lacks trust, organization, and security. RentEase addresses these challenges by providing a centralized platform where users can:

* List items for rent
* Browse available items
* Submit rental requests
* Manage bookings and approvals
* Track rental status
* Verify user identities
* Resolve disputes through administrative oversight

The system is designed with scalability and maintainability in mind, allowing future integration of cloud storage, payment gateways, notifications, and real-time communication.

---

## ✨ Features

### 🔐 Authentication & Authorization

* JWT-based authentication
* Secure password hashing using Bcrypt
* Role-based access control
* User verification workflow
* Protected routes and middleware

### 📦 Item Management

* Create, update, and delete listings
* Upload item images
* Set rental pricing and availability
* Manage item inventory

### 📅 Rental Workflow

* Request rental bookings
* Owner approval/rejection system
* Rental lifecycle tracking
* Booking status management
* Rental history records

### 👤 User Dashboard

* View listed items
* Track active rentals
* Manage booking requests
* Update profile information

### 🛡️ Admin Dashboard

* User verification management
* Complaint handling
* Platform monitoring
* Content moderation

### 📁 File Upload System

* Image uploads using Multer
* Local file storage architecture
* Cloud migration ready (AWS S3 / Cloudinary)

---

## 🏗️ System Architecture

```text
User
 │
 ▼
React Frontend
 │
 ▼
Express REST API
 │
 ├── Authentication Layer
 ├── Booking Management
 ├── Item Management
 ├── User Management
 └── Admin Services
 │
 ▼
MongoDB Database
```

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Axios
* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose ODM

### Authentication & Security

* JWT (JSON Web Token)
* Bcrypt

### File Handling

* Multer

### Additional Tools

* Nodemailer
* Git
* GitHub

---

## 📂 Project Structure

```text
RENTEASE
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── app.js
│
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   ├── stores/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
│
├── uploads/
│
├── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

---

## 📌 Core Functionalities

### User Module

* Registration
* Login
* Profile Management
* Identity Verification

### Item Module

* Add Listings
* Edit Listings
* Remove Listings
* Upload Images

### Booking Module

* Create Booking Requests
* Approve or Reject Requests
* Track Rental Progress
* Complete Transactions

### Admin Module

* Verify Users
* Manage Complaints
* Monitor Platform Activity

---

## ⚙️ Installation Guide

### Prerequisites

Ensure the following software is installed:

* Node.js (v16+)
* MongoDB
* Git
* npm or yarn

---

### Clone Repository

```bash
git clone https://github.com/yourusername/rentease.git
cd rentease
```

---

### Install Dependencies

#### Backend

```bash
cd server
npm install
```

#### Frontend

```bash
cd ..
npm install
```

---

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb://localhost:27017/rentease

NODE_ENV=development

JWT_SECRET=your_secret_key

PORT=5000

FRONTEND_URL=http://localhost:5173

UPLOAD_PATH=./uploads

MAX_FILE_SIZE=5242880
```

---

### Start Backend

```bash
node server.js
```

Backend runs at:

```text
http://localhost:5000
```

---

### Start Frontend

```bash
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

---

## 🔄 Rental Lifecycle

```text
Item Listed
      │
      ▼
Rental Request
      │
      ▼
Owner Approval
      │
      ▼
Item Pickup
      │
      ▼
Active Rental
      │
      ▼
Item Return
      │
      ▼
Booking Completed
```

---

## 🚧 Future Enhancements

* AWS S3 Integration
* Cloudinary Media Storage
* Razorpay / Stripe Payments
* Security Deposit System
* Real-Time Chat
* Push Notifications
* Rental Analytics Dashboard
* Email Notifications
* Mobile Application

---

## 📈 Key Learning Outcomes

Through RentEase, I gained hands-on experience in:

* Full-Stack MERN Development
* REST API Design
* Authentication & Authorization
* MongoDB Data Modeling
* File Upload Handling# 🚀 RentEase – Peer-to-Peer Rental Management Platform

RentEase is a full-stack MERN application that enables users to rent, lend, and manage items through a secure and structured rental ecosystem. The platform provides role-based access, booking workflows, item management, and administrative controls to ensure a transparent and trustworthy rental experience.

## 🌟 Overview

The sharing economy is growing rapidly, but renting personal items often lacks trust, organization, and security. RentEase addresses these challenges by providing a centralized platform where users can:

* List items for rent
* Browse available items
* Submit rental requests
* Manage bookings and approvals
* Track rental status
* Verify user identities
* Resolve disputes through administrative oversight

The system is designed with scalability and maintainability in mind, allowing future integration of cloud storage, payment gateways, notifications, and real-time communication.

---

## ✨ Features

### 🔐 Authentication & Authorization

* JWT-based authentication
* Secure password hashing using Bcrypt
* Role-based access control
* User verification workflow
* Protected routes and middleware

### 📦 Item Management

* Create, update, and delete listings
* Upload item images
* Set rental pricing and availability
* Manage item inventory

### 📅 Rental Workflow

* Request rental bookings
* Owner approval/rejection system
* Rental lifecycle tracking
* Booking status management
* Rental history records

### 👤 User Dashboard

* View listed items
* Track active rentals
* Manage booking requests
* Update profile information

### 🛡️ Admin Dashboard

* User verification management
* Complaint handling
* Platform monitoring
* Content moderation

### 📁 File Upload System

* Image uploads using Multer
* Local file storage architecture
* Cloud migration ready (AWS S3 / Cloudinary)

---

## 🏗️ System Architecture

```text
User
 │
 ▼
React Frontend
 │
 ▼
Express REST API
 │
 ├── Authentication Layer
 ├── Booking Management
 ├── Item Management
 ├── User Management
 └── Admin Services
 │
 ▼
MongoDB Database
```

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Axios
* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose ODM

### Authentication & Security

* JWT (JSON Web Token)
* Bcrypt

### File Handling

* Multer

### Additional Tools

* Nodemailer
* Git
* GitHub

---

## 📂 Project Structure

```text
RENTEASE
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── app.js
│
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   ├── stores/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
│
├── uploads/
│
├── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

---

## 📌 Core Functionalities

### User Module

* Registration
* Login
* Profile Management
* Identity Verification

### Item Module

* Add Listings
* Edit Listings
* Remove Listings
* Upload Images

### Booking Module

* Create Booking Requests
* Approve or Reject Requests
* Track Rental Progress
* Complete Transactions

### Admin Module

* Verify Users
* Manage Complaints
* Monitor Platform Activity

---

## ⚙️ Installation Guide

### Prerequisites

Ensure the following software is installed:

* Node.js (v16+)
* MongoDB
* Git
* npm or yarn

---

### Clone Repository

```bash
git clone https://github.com/yourusername/rentease.git
cd rentease
```

---

### Install Dependencies

#### Backend

```bash
cd server
npm install
```

#### Frontend

```bash
cd ..
npm install
```

---

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb://localhost:27017/rentease

NODE_ENV=development

JWT_SECRET=your_secret_key

PORT=5000

FRONTEND_URL=http://localhost:5173

UPLOAD_PATH=./uploads

MAX_FILE_SIZE=5242880
```

---

### Start Backend

```bash
node server.js
```

Backend runs at:

```text
http://localhost:5000
```

---

### Start Frontend

```bash
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

---

## 🔄 Rental Lifecycle

```text
Item Listed
      │
      ▼
Rental Request
      │
      ▼
Owner Approval
      │
      ▼
Item Pickup
      │
      ▼
Active Rental
      │
      ▼
Item Return
      │
      ▼
Booking Completed
```

---

## 🚧 Future Enhancements

* AWS S3 Integration
* Cloudinary Media Storage
* Razorpay / Stripe Payments
* Security Deposit System
* Real-Time Chat
* Push Notifications
* Rental Analytics Dashboard
* Email Notifications
* Mobile Application

---

## 📈 Key Learning Outcomes

Through RentEase, I gained hands-on experience in:

* Full-Stack MERN Development
* REST API Design
* Authentication & Authorization
* MongoDB Data Modeling
* File Upload Handling
* Role-Based Access Control
* Software Architecture Design
* Version Control with Git

---

## 👨‍💻 Author

**Naman Mittal**

Computer Science Engineering Student

GitHub: https://github.com/Naman112004

Email: [namanmittal1104@gmail.com](mailto:namanmittal1104@gmail.com)

---

⭐ If you found this project useful, consider giving it a star on GitHub!

* Role-Based Access Control
* Software Architecture Design
* Version Control with Git

---

## 👨‍💻 Author

**Naman Mittal**

Computer Science Engineering Student

GitHub: https://github.com/Naman112004

Email: [namanmittal1104@gmail.com](mailto:namanmittal1104@gmail.com)

---

⭐ If you found this project useful, consider giving it a star on GitHub!
