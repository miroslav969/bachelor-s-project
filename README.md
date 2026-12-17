# Diploma project: Online store (Next.js + PHP REST API)

---

## Contents
- [Features](#features)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Running the project](#running-the-project)
  - [1) Database (MySQL)](#1-database-mysql)
  - [2) Backend (PHP API)](#2-backend-php-api)
  - [3) Frontend (Nextjs)](#3-frontend-nextjs)
- [Environment variables](#environment-variables)
- [Roles and access](#roles-and-access)
- [API (briefly)](#api-briefly)
- [Scripts and commands](#scripts-and-commands)
- [Build and deploy](#build-and-deploy)

---

## Features
- Product catalog: list, product card, images, price, description, category.
- Categories: tree/list of categories.
- Cart: adding/removing products, changing quantity, recalculating totals.
- Checkout and saving orders to the DB.
- User authorization/registration.
- Role-based access model.
- Administrative operations: managing products/categories/orders.

---

## Technology stack
**Frontend**
- Next.js (React, App Router)
- TypeScript
- UI: TailwindCSS

**Backend**
- PHP 7.4+ / 8+
- REST API
- MySQL 5.7+ / 8.0+

---

## Architecture
- **Next.js** is responsible for the user interface, page routing, and interaction with the API.
- **PHP REST API** implements business logic and provides endpoints for products, categories, cart, orders, and authorization.
- **MySQL** stores business entities (users, products, categories, orders, order items, etc.).

---

## Repository structure

```
/
  frontend/              # Next.js application
  backend/               # PHP REST API
  database/              # SQL: schema/dumps/migrations/seeds
  README.md
```

---

## Requirements
- Node.js 18+ (recommended 20+)
- npm / pnpm / yarn
- PHP 7.4+ (or 8.x)
- MySQL 5.7+ / 8.x
- (Optional) Composer
- (For deployment) Nginx/Apache + PHP-FPM

---

## Running the project

### 1) Database (MySQL)
1. Create a database:
   ```sql
   CREATE DATABASE riga_shop
   CHARACTER SET utf8mb4
   COLLATE utf8mb4_unicode_ci;
   ```

2. Import SQL:
   ```bash
   mysql -u root -p riga_shop < database/schema.sql
   ```

---

### 2) Backend (PHP API)
1. Go to the backend folder:
   ```bash
   cd backend
   ```

2. Configure settings (option A — `.env`, option B — `config.php`):
   - create `.env` based on the example below **or**
   - fill in the values in the project configuration file.

3. Install dependencies (if Composer is used):
   ```bash
   composer install
   ```

4. Start the backend:
   - PHP built-in server (for development):
     ```bash
     php -S 127.0.0.1:8000 -t public
     ```
   - Or via Nginx/Apache (recommended for production).

Availability check:
- `http://127.0.0.1:8000/` (or `/api/...` — depending on routing)
- if there is a health endpoint: `GET /health`

---

### 3) Frontend (Next.js)
1. Go to the frontend folder:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env.local` file and specify the API URL (example below).

4. Start the dev server:
   ```bash
   npm run dev
   ```

Open in browser:
- `http://localhost:3000`

---

## Environment variables

### Frontend: `frontend/.env.local`
```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=****
```

### Backend: `backend/.env` (example)
```env
APP_ENV=local
APP_URL=http://127.0.0.1:8000

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=riga_shop
DB_USER=root
DB_PASS=****

JWT_SECRET=****
UPLOAD_DIR=storage/uploads
```

---

## Roles and access
Typical model:
- `USER` — working with the catalog, cart, placing an order, viewing order history.
- `ADMIN` — managing products/categories/orders (if implemented).

Authorization depends on the implementation:
- sessions/NextAuth

---

## API
Below are approximate endpoint groups:

- **Auth**
  - `POST /auth/register`
  - `POST /auth/login`
  - `POST /auth/refresh`
  - `POST /auth/logout`

- **Products**
  - `GET /products`
  - `GET /products/{id}`
  - `POST /products` (admin)
  - `PUT /products/{id}` (admin)
  - `DELETE /products/{id}` (admin)

- **Categories**
  - `GET /categories`
  - `POST /categories` (admin)
  - `PUT /categories/{id}` (admin)
  - `DELETE /categories/{id}` (admin)

- **Cart**
  - `GET /cart`
  - `POST /cart/items`
  - `PUT /cart/items/{id}`
  - `DELETE /cart/items/{id}`

- **Orders**
  - `POST /orders`
  - `GET /orders`
  - `GET /orders/{id}`

---

## Scripts and commands

### Frontend
```bash
npm run dev      # start in development
npm run build    # build production
npm run start    # start production build
```

### Backend (examples)
```bash
php -S 127.0.0.1:8000 -t public
composer install
composer dump-autoload
```

---

## Build and deploy
Recommendations for production:
- Use **Nginx/Apache + PHP-FPM** for backend.
- Build Next.js:
  ```bash
  npm run build
  npm run start
  ```
- Configure permissions for the upload folder (`UPLOAD_DIR`) and restrict access to service files.

---