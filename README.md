# POS SaaS — Multi-Tenant Point of Sale System

A modern, scalable, and multi-tenant Point of Sale (POS) SaaS application built with Laravel.

The goal of this project is to develop a complete business management platform that enables multiple shops to manage their products, inventory, sales, purchases, and business operations from a centralized system.

## Project Overview

This project is being developed as a subscription-based SaaS platform for small and medium-sized businesses.

Each registered user can create and manage their own shop within the platform. The system is designed with multi-tenancy in mind so that each shop's business data remains logically separated.

## Technology Stack

- **Backend:** Laravel 13
- **Language:** PHP
- **Database:** MySQL
- **Frontend:** Blade, JavaScript, CSS
- **Authentication:** Laravel Breeze
- **Version Control:** Git & GitHub

## Implemented Features

- User registration and authentication
- Shop creation during registration
- Shop model and database structure
- Basic SaaS project foundation

## Planned Features

### Product Management
- Create, update, and delete products
- Product categories
- SKU and barcode management
- Purchase and selling prices

### Inventory Management
- Stock tracking
- Stock adjustments
- Low-stock notifications
- Inventory history

### Sales Management
- POS sales interface
- Invoice generation
- Sales history
- Returns and refunds

### Business Management
- Customer management
- Supplier management
- Purchase management
- Expense tracking
- Business reports

### SaaS Features
- Multi-tenant architecture
- Subscription plans
- Subscription management
- Role-based access control
- Payment integration

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/mdaktarujjaman/pos-saas-laravel.git
cd pos-saas-laravel
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Configure Environment

```bash
cp .env.example .env
```

Update your database credentials in the `.env` file.

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Run Database Migrations

```bash
php artisan migrate
```

### 6. Install Frontend Dependencies

```bash
npm install
npm run build
```

### 7. Start the Development Server

```bash
php artisan serve
```

Open the application at:

`http://127.0.0.1:8000`

## Development Status

**Status:** Active Development

This project is being developed incrementally, with a focus on clean architecture, maintainable code, data security, and production readiness.

Features will be implemented and documented as development progresses.

## Author

**Md. Aktarujjaman**

GitHub: [@mdaktarujjaman](https://github.com/mdaktarujjaman)

## License

This project is currently under development. Licensing details will be added later.