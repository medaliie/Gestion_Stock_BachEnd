# 📦 StockManager - Intelligent Stock Management API

![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Powered-FF9900?style=for-the-badge&logo=openai&logoColor=white)

**StockManager** is a next-generation inventory management backend API. It integrates Artificial Intelligence to provide advanced decision-making support, predictive analytics, and an interactive AI copilot.

This repository contains the **Core Logic & API** powered by Laravel, designed to communicate with a React frontend and a Python-based AI microservice.

---

## ✨ Features

- **Product & Supplier Management:** Comprehensive CRUD operations, categorization, unique SKUs, and supplier contracts.
- **Stock Movements Tracking:** Full traceability of entries and exits, real-time stock updates.
- **Predictive Alert System:** A rule engine that monitors critical thresholds and generates vigilance alerts.
- **Advanced Audit Logging:** Every sensitive action (create, update, delete) is recorded with user ID, product, supplier, and timestamp for total operational transparency.
- **AI-Powered Insights:**
  - Integrates with a Python/Flask microservice for heavy statistical calculations.
  - **Wilson Formula (EOQ):** Calculates the Economic Order Quantity.
  - **RAG-lite AI Copilot:** Chat interface powered by LLMs (Groq/Gemini) to interact with your inventory data naturally.
- **Role-Based Access Control (RBAC):** Strict separation of privileges between Administrators and standard Users.

---

## 🛠️ Tech Stack

- **Framework:** Laravel 10 (PHP ^8.1)
- **Database:** PostgreSQL (accessed via Eloquent ORM)
- **Authentication:** Laravel Sanctum (Token-based Auth)
- **Permissions:** Spatie Laravel Permission
- **AI Microservice Integration:** REST API communication with a Python/Flask agent.

---

## 🚀 Installation & Setup

### Prerequisites
- PHP >= 8.1
- Composer
- PostgreSQL
- Node.js & NPM (for frontend assets if needed)

### Step-by-Step Guide

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Gestion_Stock_BachEnd
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Environment Setup**
   Copy the example environment file and generate your application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Database Configuration**
   Update your `.env` file with your PostgreSQL database credentials:
   ```env
   DB_CONNECTION=pgsql
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_DATABASE=your_database_name
   DB_USERNAME=your_database_user
   DB_PASSWORD=your_database_password
   ```

5. **Run Migrations & Seeders**
   Set up the database schema and populate initial data (roles, admin user, etc.):
   ```bash
   php artisan migrate --seed
   ```

6. **Start the Local Development Server**
   ```bash
   php artisan serve
   ```
   The API will be available at `http://localhost:8000`.

---

## 📡 Key API Endpoints

All endpoints are prefixed with `/api/v1/`. Most endpoints require authentication via Bearer Token.

### Authentication
- `POST /auth/login` - Authenticate user and get token
- `POST /auth/register` - Register a new user
- `POST /auth/logout` - Logout (requires Auth)
- `GET /auth/me` - Get current authenticated user profile

### Dashboard & Analytics
- `GET /dashboard` - Retrieve overall KPIs and dashboard metrics
- `GET /previsions` - Get AI-generated stock forecasts

### Products & Categories
- `GET /products` - List all products
- `POST /products` - Create a new product (Admin only)
- `GET /products/low-stock` - Get items below their minimum threshold
- `GET /categories` - List all categories

### Stock Movements
- `GET /mouvements` - List stock movements history
- `POST /mouvements` - Record a new stock entry/exit
- `GET /mouvements/entrees` - List only stock entries
- `GET /mouvements/sorties` - List only stock exits

### Artificial Intelligence & Copilot
- `POST /ai/sync` - Force a global AI analysis synchronization
- `GET /ai/health-score` - Retrieve the inventory health score
- `POST /chat` - Interact with the AI Copilot for smart inventory queries
- `POST /ai/simulate` - Simulate stock scenarios
- `POST /ai/explain-prevision` - Ask the AI to explain a specific forecast

### Alerts & Notifications
- `GET /alertes/actives` - Fetch currently active stock alerts
- `PATCH /alertes/{alerte}/resolve` - Mark an alert as resolved

---

## 🔒 Security Architecture

- **Token Authentication:** Secure API access via Laravel Sanctum.
- **Proxy Layer:** Laravel acts as a secure proxy; the Python AI agent and PostgreSQL database are never exposed directly to the frontend.
- **Role Middleware:** Endpoints are strictly protected using `role:admin` middleware to prevent unauthorized data manipulation.

---

*For more in-depth technical details, please refer to the `documentation_technique.txt` file included in the repository.*
