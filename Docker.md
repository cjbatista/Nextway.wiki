# Docker WordPress Development Wiki

## 📋 Project Overview
Developing a WordPress plugin for the SCCV bookkeeping system using Docker containerization. The plugin manages yearly income, expenses, and bank data imports, inspired by the original Excel-based workflow used by SCCV.

---

## 🐳 Docker Environment Setup

### Initial Setup (June 2, 2025)
- [x] Docker download and installation
- [x] WordPress container configuration
- [x] MySQL container setup

### Docker Configuration Files
```yaml
version: '3.8'
services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - ./wordpress_data:/var/www/html

  db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
```

---

## 🔌 SCCV Bookkeeping Plugin Architecture

### Plugin Path
```
wordpress_data/
└── wp-content/
    └── plugins/
        └── sccv-bookkeeping-1/
            ├── includes/
            │   ├── Admin/
            │   │   ├── CategoriesListTable.php
            │   │   ├── IncomesListTable.php
            │   │   └── SubCategoriesListTable.php
            │   ├── Controllers/
            │   │   ├── CategoryController.php
            │   │   ├── IncomeController.php
            │   │   └── SubCategoryController.php
            │   ├── Core/
            │   │   ├── BaseController.php
            │   │   ├── BaseModel.php
            │   │   └── View.php
            │   ├── Models/
            │   │   ├── Category.php
            │   │   ├── Income.php
            │   │   └── SubCategory.php
            │   ├── Views/
            │   │   ├── categories/
            │   │   │   ├── form.php
            │   │   │   └── index.php
            │   │   ├── incomes/
            │   │   │   └── categories/
            │   │   │       ├── form.php
            │   │   │       └── index.php
            │   │   ├── subcategories/
            │   │   │   ├── form.php
            │   │   │   └── index.php
            │   │   └── View.php
            │   └── routes/
            │       └── web.php
            └── README.md
```

---

## 💼 Plugin Functional Modules

### 📑 Admin ListTables
- **CategoriesListTable.php:** Displays and manages category entries
- **IncomesListTable.php:** Handles income record listings
- **SubCategoriesListTable.php:** Table for subcategories using WP_List_Table

### 🎮 Controllers
Each controller handles CRUD logic and data flow for the associated model:
- CategoryController, IncomeController, SubCategoryController

### 🧠 Core Logic
- **BaseController:** Shared controller methods
- **BaseModel:** Shared DB logic
- **View.php:** Renders PHP views with passed data

### 💾 Models
Encapsulate database logic per table:
- Income.php, Category.php, SubCategory.php

### 🖼️ Views
Each entity has:
- **form.php** for creation/editing
- **index.php** for listings

### 🔁 Routes
- **routes/web.php:** Maps admin menu items to controller actions

---

## 🗄️ Database Schema

```sql
CREATE TABLE wp_sccv_bookkeeping (
    id INT AUTO_INCREMENT PRIMARY KEY,
    year YEAR NOT NULL,
    date DATE NOT NULL,
    type ENUM('income', 'expense') NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    bank_reference VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🚀 Development Progress

### ✅ Completed
- [x] Plugin file structure modularized
- [x] MVC architecture established
- [x] WP_List_Table integration (e.g., SubCategoriesListTable)
- [x] Income, category, and subcategory models + forms

### 🔄 In Progress
- [⚠️] Year selection filtering
- [⚠️] Income & Expense CRUD UI
- [⚠️] Routing & admin menu linking

---

## 📥 Planned: Bank Data Import (CSV)

```php
function handle_csv_upload() {
    // File validation, parsing (fgetcsv)
    // Map fields, bulk DB insert
}
```

### TODO:
- [ ] Add admin submenu for import
- [ ] Upload CSV form
- [ ] Validate and insert parsed rows
- [ ] Match columns to DB fields

---

## 📊 Dashboard Plan
- Yearly summaries (income vs expenses)
- Table filters by year/category
- CSV/Excel export support

---

## ⚠️ Troubleshooting

### Plugin Not Detected
**Issues Identified:**
- Missing plugin headers
- Syntax errors or malformed classes
- Docker volume syncing delays

**Fixes:**
- [x] Corrected plugin headers
- [x] Rebuilt Docker containers from scratch

```php
<?php
/*
Plugin Name: SCCV Bookkeeping
Description: Accounting management plugin for yearly income and expense tracking
Version: 1.0.0
Author: [Your Name]
*/

// Prevent direct access
if (!defined('ABSPATH')) {
    exit;
}
```

---

## 🧰 Development Commands

### Docker Management
```bash
docker-compose up -d              # Start environment
docker-compose restart           # Restart containers
docker-compose logs              # Debug output
docker exec -it wordpress bash   # Access container shell
```

### WordPress Development
- Use `WP_List_Table` for admin lists
- Access `$wpdb` for raw SQL operations
- Register admin pages via `add_menu_page`
- Use `register_activation_hook` for DB setup

---

## 🎯 Next Development Goals
- [ ] Complete year filtering functionality
- [ ] Finalize CRUD operations for all entities
- [ ] Implement CSV import feature
- [ ] Build dashboard overview page
- [ ] Add data export capabilities

---

📅 **Last Updated:** June 9, 2025  
🛠️ **Environment:** Docker + WordPress 6.x + MySQL + Custom MVC Plugin  
📦 **Plugin Namespace:** AccountingPlugin\*  