# 📊 Expense Tracker Web Application

A full-stack Expense Tracking Web Application developed using the MERN stack (MongoDB, Express.js, React, Node.js).
This project allows users to record, view, and manage financial transactions through a clean and responsive web interface.

## 1. Project Overview

The Expense Tracker application is designed to help users track income and expenses in a structured and user-friendly way. It provides real-time updates of financial data and stores transaction information securely in a MongoDB database.

The application follows a client–server architecture, where the frontend handles user interaction and the backend manages data processing and storage.

## 2. Features

Add income and expense transactions

View total balance dynamically

Display transaction history

Persistent data storage using MongoDB

Responsive user interface

Input validation and error handling

## 3. Technology Stack
### Frontend

React (JavaScript)

HTML5 / CSS3

Axios (for API requests)

### Backend

Node.js

Express.js

### Database

MongoDB (MongoDB Atlas)

### Tools & Libraries

Mongoose (ODM)

dotenv (environment variables)

Nodemon (development server)

## 4. Installation and Setup
### Prerequisites

Ensure the following are installed:

Node.js (v16 or later)

npm (Node Package Manager)

MongoDB Atlas account or local MongoDB

### Step 1: Clone the Repository
git clone <your-repository-url>

cd expense-tracker-mern

### Step 2: Install Backend Dependencies
cd server

npm install

### Step 3: Configure Environment Variables

Create a .env file inside the server directory:

MONGO_URI=your_mongodb_connection_string

PORT=5000

### Step 4: Install Frontend Dependencies
cd ../client

npm install

### Step 5: Run the Application

Open two terminals:

#### Terminal 1 (Backend):
cd server

npm start

#### Terminal 2 (Frontend):
cd client

npm start

#### The application will run at:

http://localhost:3000

## 5. Security and Data Handling

Input validation is applied on both frontend and backend.

Sensitive configuration values are stored in environment variables.

Direct database access is restricted to the backend server.

Data is transferred securely using HTTP protocols.

## 6. Future Enhancements

User authentication and authorization

Expense categories and filters

Data visualization using charts

Monthly and yearly financial reports

Mobile-responsive UI enhancements
