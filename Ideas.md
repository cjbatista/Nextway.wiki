# 💡 Project Ideas & Development Planning

**Technical Focus:**
- Docker-based WordPress + MySQL environment
- Custom plugin development using PHP
- Linux + Apache + MySQL (LAMP stack)
- VS Code for plugin coding
- GitHub for version control and documentation

---

## 📊 SCCV Bookkeeping System — Project Structure

### 📁 Folder Layout (Live Project Snapshot)
```
wordpress-docker/
├── wordpress_data/
│   ├── wp-content/
│   │   └── plugins/
│   │       └── sccv-bookkeeping-1/
│   │           ├── includes/
│   │           │   ├── Admin/
│   │           │   │   ├── CategoriesListTable.php
│   │           │   │   ├── IncomesListTable.php
│   │           │   │   └── SubCategoriesListTable.php
│   │           │   ├── Controllers/
│   │           │   │   ├── CategoryController.php
│   │           │   │   ├── IncomeController.php
│   │           │   │   └── SubCategoryController.php
│   │           │   ├── Core/
│   │           │   │   ├── BaseController.php
│   │           │   │   ├── BaseModel.php
│   │           │   │   └── View.php
│   │           │   ├── Models/
│   │           │   └── Views/
│   │           ├── routes/
│   │           │   └── web.php
│   │           ├── sccv_bookkeeping.php
│   │           ├── hello.php
│   │           └── README.md
├── docker-compose.yml
├── .env
└── .gitignore
```

---

## 🧑‍💻 Admin UI Design (Plugin Menu)

```
📅 Select Year
├── 📊 Overview (totals & graphs)
├── 💰 Income Management
├── 💸 Expense Tracker
├── ⚠️ Overdue Detection
├── 🔄 Carryover Balances
├── 🏦 Bank Statement Upload
└── 📉 Budget Planning Tools
```

---

## 🚀 Development Roadmap

### ✅ Phase 1: Base Setup
- [x] Docker environment setup (WordPress + MySQL)
- [x] Plugin folder created: `sccv-bookkeeping-1`
- [x] Admin List Tables: Categories, Incomes, SubCategories
- [x] Controllers and BaseModel implemented
- [x] Routing structure added (`routes/web.php`)
- [x] Plugin bootstrap file: `sccv_bookkeeping.php`

### 🛠️ Phase 2: Core Features
- [x] Income entry functionality
- [x] Category & subcategory CRUD
- [x] WP_List_Table integration
- [⚠️] Year-based filtering
- [⚠️] Validation & sanitization

### 🔄 Phase 3: Import/Export Tools
- [ ] CSV Import logic
- [ ] Export functionality
- [ ] Bank statement upload & reconciliation

### 📈 Phase 4: Enhancements
- [ ] Overdue logic engine
- [ ] Budget planning views
- [ ] Carryover calculations
- [ ] Data visualization (charts)

---

## 🧱 Database Schema Overview

```sql
wp_sccv_transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    type ENUM('income','expense'),
    amount DECIMAL(10,2),
    category_id INT,
    subcategory_id INT,
    notes TEXT,
    date DATE,
    year INT
);

wp_sccv_categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    description TEXT
);

wp_sccv_subcategories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    category_id INT
);
```

---

## 💼 Why This Project Matters

### ✅ For SCCV
- Custom-fit financial tracking plugin
- Easier year-end reports
- Removes spreadsheet dependency
- Secure and self-contained

### 🧠 For Developer (You)
- Full-stack PHP + WordPress plugin architecture
- Hands-on with Docker in real-world context
- Deep understanding of WP_List_Table & custom MVC structure
- Portfolio-ready project to showcase plugin development skills

---

## 📋 Action Items

### 🔹 This Week
- [ ] Add subcategory select logic in forms
- [ ] Hook up controller routing to admin views
- [ ] Write helper functions for input sanitization

### 🔹 Next Week
- [ ] Integrate CSV import
- [ ] Implement export-by-year filter
- [ ] Write simple test cases for DB operations

---

📅 **Last Updated:** June 9, 2025  
🧭 **Status:** Plugin Core Functionality In Progress