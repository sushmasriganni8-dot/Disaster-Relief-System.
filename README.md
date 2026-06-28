# Disaster Relief Management System

A web-based platform designed to coordinate and manage disaster relief efforts. It helps register donors, track available resources, coordinate volunteers, log distributions, and manage administrators.

## 🚀 Features

- **User Authentication**: Secure signup and login for system administrators using `bcrypt`.
- **Donor Management**: Register donors and track their contributions.
- **Resource Tracking**: Manage critical relief items (food, water, medicine, shelter, etc.) with quantities and statuses.
- **Volunteer Management**: Coordinate volunteers, track their skills, availability, and contact information.
- **Distribution Logs**: Track where and how resources are distributed to affected areas.
- **Modern UI**: An interactive dashboard styled with CSS and vanilla JavaScript.

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (Fetch API)
- **Backend**: Node.js, Express.js
- **Database**: MongoDB (via Mongoose)

---

## 📦 Prerequisites

Before running the application, make sure you have:
- [Node.js](https://nodejs.org/) (v16 or higher)
- [MongoDB](https://www.mongodb.com/) (installed locally or a MongoDB Atlas URI)

---

## ⚙️ How to Setup & Run Locally

1. **Install Dependencies**:
   ```bash
   npm install
   Start MongoDB: Make sure your local MongoDB server is running on mongodb://127.0.0.1:27017/.

Run the Server:

bash


node server.js
Access the App: Open your browser and navigate to http://localhost:5000.

🌐 API Endpoints
Auth: /auth/register, /auth/login
Donors: /donors/ (GET, POST, DELETE)
Resources: /resources/ (GET, POST, DELETE)
Volunteers: /volunteers/ (GET, POST, DELETE)
Distribution: /distribution/ (GET, POST, DELETE)
☁️ Deployment (Render + MongoDB Atlas)
Database: Create a free cluster on MongoDB Atlas and copy the connection string.
Platform: Create a new Web Service on Render.
Settings:
Build Command: npm install
Start Command: node server.js
Environment Variables: Add MONGODB_URI with your MongoDB Atlas connection string.
