# 🌿 EcoBite — Campus Surplus Food Saver

> **CSE470 Sprint 1** | Laravel 12 | Black & White Theme

EcoBite connects campus cafeterias with students by posting surplus end-of-day food at discounted prices.

---

## 🚀 Getting Started on a New PC

### Prerequisites (install these first)
| Tool | Download |
|------|----------|
| PHP 8.2+ | https://windows.php.net/download/ |
| Composer | https://getcomposer.org/download/ |
| Git (optional) | https://git-scm.com/ |

> **BRACU students:** If you have XAMPP installed, PHP is already at `C:\xampp\php\php.exe`

---

### Setup Steps (copy-paste these commands)

**1. Clone or copy the project folder to your PC**

**2. Open a terminal inside the `EcoBite` folder, then run:**

```bash
# Install PHP dependencies
composer install

# Copy environment file
copy .env.example .env

# Generate app key
php artisan key:generate

# Run migrations + seed demo data
php artisan migrate:fresh --seed

# Create storage symlink (for photo uploads)
php artisan storage:link

# Start the local server
php artisan serve
```

**3. Open your browser and go to:**
```
http://127.0.0.1:8000
```

---

## 🔑 Demo Login Credentials

| Role | Email | Password |
|------|-------|----------|
| Cafeteria Staff | `cafe@ecobite.com` | `password` |
| Student | `student@ecobite.com` | `password` |

> You can also register a new account at `/register`

---

## 📋 Sprint 1 Features

| # | Feature | Description |
|---|---------|-------------|
| Auth | **Sign Up / Login / Logout** | Role-based (Cafeteria or Student) |
| 1 | **Cafeteria Dashboard** | View all listings with stats (total, in-stock, out-of-stock) |
| 2 | **Add Food Item** | Title, description, photo, standard price, discounted price, stock |
| 3 | **Update Food Item** | Edit any existing listing |
| 4 | **Delete Food Item** | Remove a listing with confirmation |
| 5 | **Auto-hide Out-of-Stock** | Student Feed only shows items where `stock > 0` |

---

## 🗂️ Project Structure

```
EcoBite/
├── app/
│   ├── Http/Controllers/
│   │   ├── AuthController.php      ← Login, Register, Logout
│   │   └── FoodItemController.php  ← All 5 food management features
│   └── Models/
│       ├── User.php
│       └── FoodItem.php
├── database/
│   ├── migrations/                 ← DB table definitions
│   ├── seeders/DatabaseSeeder.php  ← Demo data (2 users + 9 food items)
│   └── database.sqlite             ← SQLite database file
├── resources/views/
│   ├── auth/
│   │   ├── login.blade.php
│   │   └── register.blade.php
│   ├── food_items/
│   │   ├── index.blade.php         ← Cafeteria Dashboard
│   │   ├── create.blade.php        ← Add Item form
│   │   ├── edit.blade.php          ← Edit Item form
│   │   └── student_feed.blade.php  ← Student-facing feed
│   └── layouts/app.blade.php       ← Main layout (nav, footer)
└── routes/web.php                  ← All URL routes
```

---

## 🎨 Technology Stack

- **Framework:** Laravel 12 (PHP)
- **Database:** SQLite (no MySQL setup needed!)
- **Frontend:** Blade templates + Tailwind CSS CDN
- **Auth:** Custom session-based authentication
- **Architecture:** MVC (Model–View–Controller)

---

## 🔄 Re-seeding the Database

To reset all data and reload demo data:
```bash
php artisan migrate:fresh --seed
```

---

## 👥 Team

CSE470 — Software Engineering  
BRAC University
