🚀 Finance Data Processing & Access Control Backend

A Flask-based backend system for managing financial records with Role-Based Access Control (RBAC), JWT authentication, and dashboard analytics APIs.

This project demonstrates clean backend architecture, API design, data modeling, and access control in a scalable and maintainable way.

📌 Features
🔐 JWT-based Authentication
🧑‍💼 Role-Based Access Control (Admin / Analyst / Viewer)
💰 Financial Records CRUD (Income & Expense)
🔍 Filtering (date, category, transaction type)
📊 Dashboard APIs (totals, trends, category breakdowns)
🗑 Soft Delete Support (data retention)
⚠️ Input Validation & Error Handling
🗄 SQLite + SQLAlchemy ORM
🧪 End-to-End API Testing Script
🏗️ Tech Stack
Backend: Flask (Python)
Database: SQLite
ORM: SQLAlchemy
Authentication: JWT (PyJWT)
🧠 Architecture

The project follows a layered architecture:

Route → Service → Model → Database
Routes: Handle HTTP requests/responses
Services: Business logic and validation
Models: Database schema
Auth: JWT authentication and RBAC decorators

This separation ensures maintainability, testability, and scalability.


📊 API Overview:

👤 Users

POST /api/users → Create user (Admin only)
GET /api/users → List users (Admin only)

💰 Financial Records

POST /api/records → Create record
GET /api/records → Get records (with filters)
PUT /api/records/<id> → Update record
DELETE /api/records/<id> → Soft delete

📈 Dashboard

GET /api/dashboard/summary → Income, expense, balance
GET /api/dashboard/categories → Category breakdown
GET /api/dashboard/trends → Monthly trends
GET /api/dashboard/recent → Recent activity

⭐ Final Note

This project is built as part of a backend engineering assessment to demonstrate:

API design
Backend architecture
RBAC implementation
Data modeling & processing
Clean, maintainable code


