# Service Report Management System

A web-based Service Report Management System designed to simplify service operations, employee reporting, report submission, and administrative management.

## 🚀 Project Overview

The Service Report Management System allows employees to create and submit service reports digitally. Administrators can manage employees, review submitted reports, and download PDF reports from a centralized dashboard.

The application provides a simple and organized way to manage service activities and maintain digital records.

## ✨ Features

### Admin Module
- Admin Login Authentication
- Admin Dashboard
- View All Employee Reports
- Manage Employee Records
- View and Download PDF Reports
- Manage Service Reports
- Centralized Report Management

### Employee Module
- Employee Login
- Employee Dashboard
- Create Service Reports
- Submit Reports to Admin
- View Own Submitted Reports
- Download Own PDF Reports
- Digital Report Management

### PDF Management
- Generate PDF Service Reports
- Download PDF Reports
- Store Reports on the Server
- Access Previously Submitted Reports

## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST API

### Database
- PostgreSQL

### Other Tools & Technologies
- Git & GitHub
- PDFKit
- Express Session
- bcrypt
- NPM

## 🏗️ Project Architecture

```text
Service-Report-App/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── uploads/
│   ├── routes/
│   ├── package.json
│   └── server.js
│
└── README.md
```

*Note: Update the folder structure above if your actual project structure is different.*

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/abhiwanare/Service-Report-App.git
```

### 2. Navigate to Project

```bash
cd Service-Report-App
```

### 3. Backend Setup

```bash
cd backend
npm install
```

Configure your backend `.env` file with your PostgreSQL database credentials and required application settings.

Example:

```env
PORT=4000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
```

Use the actual environment variables required by your backend code. Never upload real credentials or secrets to GitHub.

Start Backend:

```bash
npm start
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🗄️ Database

The application uses PostgreSQL for storing application data, including:

- Employee Information
- Service Reports
- Service Call Details
- Company Information
- Challan Records
- User Sessions

## 🔐 Security

- Password hashing using bcrypt
- Session-based authentication
- Admin and Employee role separation
- Environment variables for sensitive configuration
- Protected application routes

## 📄 Report Management Workflow

1. Employee logs into the application.
2. Employee creates a service report.
3. Employee submits the report to Admin.
4. Admin views the submitted report.
5. Admin can download the PDF report.
6. Employee can also view and download their own submitted report.

## ☁️ Deployment

The application can be deployed on cloud infrastructure using:

- AWS EC2
- Ubuntu Linux
- Nginx Reverse Proxy
- Node.js
- PostgreSQL
- PM2 Process Manager

## 🎯 Project Objective

The main objective of this project is to digitize service report management, reduce manual paperwork, simplify employee reporting, and provide administrators with centralized access to service records.

## 👨‍💻 Developer

**Abhishek Wanare**

Cloud & DevOps Enthusiast

GitHub: [@abhiwanare](https://github.com/abhiwanare)

---

⭐ If you find this project useful, consider giving it a star on GitHub.
