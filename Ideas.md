# 💡 Project Ideas & Development Planning

**Technical Focus:**
- Docker-based WordPress + MySQL environment
- Custom plugin development using PHP
- Linux + Apache + MySQL (LAMP stack)
- VS Code for plugin coding
- GitHub for version control and documentation

---

## 📊 SCCV Bookkeeping System — Project Structure

### 📁 Folder Layout
```
sccv-bookkeeping-project/
├── docker-compose.yml          # WordPress + MySQL containers
├── .env                        # Environment config
├── .gitignore                  # Ignore volumes/backups
├── README.md                   # Project overview
├── plugins/                    # Custom plugin directory
│   └── sccv-bookkeeping/
│       ├── sccv-bookkeeping.php
│       ├── includes/
│       │   ├── admin/
│       │   ├── database/
│       │   ├── import/
│       │   └── export/
│       ├── assets/
│       │   ├── css/
│       │   └── js/
│       └── templates/
├── wordpress_data/             # WordPress volume
├── mysql_data/                 # MySQL volume
└── backups/                    # Manual backups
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
- [x] Docker up (MySQL + WP)
- [x] Plugin structure scaffolded
- [x] Database schema built
- [x] Admin dashboard initialized

### 🛠️ Phase 2: Core Features
- [x] Income / Expense form input
- [x] Year selector dropdown
- [⚠️] Category/tag system

### 🔄 Phase 3: Import/Export Tools
- [⚠️] CSV Import functionality
- [ ] Bank statement upload
- [ ] Export-to-CSV (per year)

### 📈 Phase 4: Enhancements
- [ ] Overdue logic
- [ ] Carryover logic
- [ ] Budget goal tracker
- [ ] UI polish & JS refinements

---

## 🧱 Database Schema Overview

```sql
-- Transactions Table
wp_sccv_transactions (
    id INT AUTO_INCREMENT,
    type ENUM('income','expense'),
    amount DECIMAL(10,2),
    category_id INT,
    date DATE,
    notes TEXT,
    year INT
);

-- Categories
wp_sccv_categories (
    id INT AUTO_INCREMENT,
    name VARCHAR(255),
    type ENUM('income','expense')
);

-- Year Table
wp_sccv_years (
    id INT AUTO_INCREMENT,
    label VARCHAR(10)
);

-- Optional:
wp_sccv_budgets
wp_sccv_carryovers
wp_sccv_settings
```

---

## 💼 Why This Project Matters

### ✅ For SCCV
- Replace Excel sheets with an integrated plugin
- Reduce manual entry
- Improve reporting for year-over-year tracking
- Maintain clear financial history

### 🧠 For Developer (You)
- Experience with Docker + WordPress plugin development
- Advanced PHP and SQL skills
- Full-stack plugin planning & execution
- Real-world project for resume or GitHub portfolio

---

## 📋 Action Items

### 🔹 This Week
- [ ] Add form validation to income/expense inputs
- [ ] Refactor CSV import logic
- [ ] Add backup steps to backups/README.md

### 🔹 Next Week
- [ ] Start CSV export system
- [ ] Draft overdue transaction logic
- [ ] Build carryover transfer logic

---

📅 **Last Updated:** June 9, 2025  
🧭 **Status:** Core Plugin Features In Progress