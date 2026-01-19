# 🎓 Student Records Management System

A robust, modern student information dashboard built for the **GitHub Weekly Commit Challenge (Week 3)**. This project demonstrates the transition from basic database connectivity to a clean, production-ready UI/UX.

---

## 🚀 Key Features

- **⚡ High-Performance Rendering:** Efficient MySQL fetching with clean PHP loops.
- **🎨 Professional UI:** Built with **Tailwind CSS**, featuring a mobile-responsive layout and hover-state interactions.
- **📊 Insightful Analytics:** Auto-calculation of student totals and average academic performance metrics.
- **🛡️ Security Mindset:** Transitioning toward prepared statements to prevent SQL Injection (SQLi).
- **📱 Fully Responsive:** Optimized for viewing on desktops, tablets, and mobile devices.

---

## 🛠️ Tech Stack & Tools

| Category        | Technology              | Usage                                  |
| --------------- | ----------------------- | -------------------------------------- |
| **Backend**     | PHP 8.x (Core)          | Server-side logic & DB connectivity    |
| **Database**    | MySQL                   | Relational data storage                |
| **Frontend**    | Tailwind CSS 3.0        | Utility-first styling & responsiveness |
| **Icons**       | Heroicons / FontAwesome | Visual enhancements                    |
| **Environment** | XAMPP                   | Local Apache & MariaDB server          |

---

## 📂 Architecture

```text
students-records/
├── config/
│   └── db.php          # Centralized Database connection
├── assets/
│   └── css/            # Custom styles (if any)
├── StudentsInfo.php    # Main dashboard view
├── students.sql        # Database schema export
└── README.md           # Documentation

```

---

## ⚙️ Quick Start Guide

### 1. Prerequisites

Ensure you have **XAMPP** or **WAMP** installed and running.

### 2. Database Setup

1. Access **phpMyAdmin** (`http://localhost/phpmyadmin`).
2. Create a database named `Students`.
3. Import `students.sql` located in the root directory.

### 3. Deployment

1. Clone the repository into your local server directory:

```bash
git clone https://github.com/YOUR_USERNAME/student-records.git

```

2. Move the folder to `C:/xampp/htdocs/`.
3. Navigate to: `http://localhost/student-records/StudentsInfo.php`.

---

## 📈 Roadmap & Future Enhancements

- [ ] **Phase 1:** Implement Full CRUD (Add, Edit, Delete students).
- [ ] **Phase 2:** Integrate **PDO (PHP Data Objects)** for enhanced security.
- [ ] **Phase 3:** Add "Export to PDF" functionality for student report cards.
- [ ] **Phase 4:** User Authentication (Login system for Faculty).

---

## 👨‍💻 Author

**Samarth Birajdar**
_Final Year BCA Student | Solapur_

> Part of the **GitHub Weekly Commit Challenge**.

---

⭐ **If you find this project helpful, please consider giving it a star!**

---
