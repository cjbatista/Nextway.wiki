# 💡 Project Ideas & Development Planning

**Technical Considerations:**
- Docker-based local development environment
- WordPress CMS customization via plugin
- Linux-based LAMP stack (Apache, MySQL, PHP)
- Version control and documentation using GitHub + VS Code
- Shell scripting and server-side operations
- Security best practices (limited access, backups, etc.)

---

## 📊 SCCV Bookkeeping System - Project Structure Overview

### 📁 File Structure
sccv-bookkeeping-project/
├── docker-compose.yml # WordPress + MySQL containers
├── .env # Docker environment variables
├── .gitignore # Ignore node_modules, backups, etc.
├── README.md # Project documentation
├── plugins/ # Custom WordPress plugin
│ └── sccv-bookkeeping/
│ ├── sccv-bookkeeping.php # Plugin entry point
│ ├── includes/
│ │ ├── admin/ # Admin dashboard code
│ │ ├── database/ # SQL operations
│ │ ├── import/ # CSV import scripts
│ │ └── export/ # Export-to-CSV tools
│ ├── assets/
│ │ ├── css/ # Custom styles
│ │ └── js/ # Frontend interactivity
│ └── templates/ # UI output templates
├── wordpress_data/ # Docker volume (persistent WordPress)
├── mysql_data/ # Docker volume (persistent DB)
└── backups/ # Manual backup directory

yaml
Copy
Edit

---

## 🧑‍💻 Admin UI Design

🏠 SCCV Bookkeeping Dashboard
├── 📅 Select Year (Dropdown or Sidebar)
│ ├── 📊 Overview (Totals)
│ ├── 💰 Income Management
│ ├── 💸 Expenses Tracking
│ ├── ⚠️ Overdue Items
│ ├── 🔄 Carryover Balances
│ ├── 🏦 Bank Statement Upload
│ └── 📉 Budget Planning

pgsql
Copy
Edit

---

## 🚀 Development Roadmap

### ✅ Phase 1: Base Setup (Week 1)
- [✅] Docker environment up and running (WordPress + MySQL)
- [✅] Create plugin file structure
- [✅] Implement SQL schema in plugin
- [✅] Add admin menu & Year Selector

### 🛠️ Phase 2: Core Features (Week 2)
- [✅] Add Income & Expense Forms
- [✅] Build dynamic dashboard summary
- [⚠️] Category/tag system for transaction types

### 🔁 Phase 3: Import/Export & CSVs (Week 3)
- [⚠️] CSV Import tool (under development)
- [❌] Bank statement upload & parsing
- [❌] Export to CSV (filtered by year/category)

### 🎯 Phase 4: Add-On Tools (Week 4)
- [❌] Overdue item detection logic
- [❌] Carryover year-end balance system
- [❌] Budget entry & goal tracking
- [❌] Final UI enhancements

---

## 🧱 Database Schema

```sql
-- Core Data Tables
wp_sccv_transactions (
    id INT AUTO_INCREMENT,
    type ENUM('income', 'expense'),
    amount DECIMAL(10,2),
    category_id INT,
    date DATE,
    notes TEXT,
    year INT
)

wp_sccv_categories (
    id INT AUTO_INCREMENT,
    name VARCHAR(255),
    type ENUM('income', 'expense')
)

wp_sccv_years (
    id INT AUTO_INCREMENT,
    label VARCHAR(10)
)

-- Optional Tables
wp_sccv_budgets
wp_sccv_carryovers
wp_sccv_settings
💼 Business Value
🎯 For SCCV
Replaces spreadsheets with a centralized WordPress dashboard

Minimal training needed (built into familiar CMS)

Tracks overdue items and balances across fiscal years

Improves financial insight with custom reports and exports

🎓 For You (Developer Experience)
Real-world plugin development experience

Practice with Docker and container-based WordPress development

Advanced WordPress admin UI building

Hands-on database integration and SQL design

GitHub Pages for technical documentation and progress logs

📋 Action Items
🔹 This Week
 Finalize form validation

 Refactor import logic into includes/import/

 Write backup instructions for backups/ folder

🔹 Next Week
 Begin work on CSV export tool

 Design overdue detection query

 Create carryover transfer logic

📅 Last Updated: June 9, 2025
🧭 Status: Core Plugin in Progress