# Docker WordPress Development Wiki

## 📋 Project Overview
Developing a WordPress plugin for SCCV bookkeeping system using Docker containerization. The goal is to create an accounting management plugin that handles income, expenses, and bank data imports on a yearly basis.

---

## 🐳 Docker Environment Setup

### Initial Setup (June 2, 2025)
- ✅ Docker download and installation
- ✅ WordPress container configuration
- ✅ Ruby on Rails container setup

### Docker Configuration Files
```yaml
# docker-compose.yml example structure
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
      - ./wp-content:/var/www/html/wp-content
  
  db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
```

---

## 💼 SCCV Bookkeeping Plugin Development

### 🎯 Core Requirements
- **Purpose**: Manage accounting data (income, expenses, bank imports) yearly
- **Inspiration**: SCCV bookkeeping Excel spreadsheet system
- **Target Users**: Small businesses/organizations needing simple accounting

### 🗄️ Database Structure
```sql
-- wp_sccv_bookkeeping table structure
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

### 🚀 Development Progress (June 3, 2025)

#### ✅ Completed Features
- [x] Database table planning (`wp_sccv_bookkeeping`)
- [x] Core plugin structure analysis
- [x] Year-based data organization concept

#### 🔄 In Progress
- [ ] **Year Selection Interface**
  - Dropdown for selecting financial year
  - Filter data display by selected year

- [ ] **Income/Expense Forms**
  - Add new income entries
  - Add new expense entries
  - Edit existing records

#### 📋 Next Priority Features

**1. Bank Data Import (CSV)**
```php
// Planned implementation approach
function handle_csv_upload() {
    // File upload validation
    // CSV parsing (fgetcsv)
    // Data mapping to database fields
    // Bulk insert into wp_sccv_bookkeeping
}
```

**Implementation Plan:**
- Create "Import Bank Data" sub-menu page
- HTML form for CSV file upload
- PHP handler for file processing
- CSV column mapping to database fields
- Data validation before insertion

**2. Data Display Dashboard**
- Yearly income/expense summary
- Detailed transaction listing
- Search and filter capabilities
- Export functionality

---

## ⚠️ Issues & Solutions

### 🐛 Plugin Installation Problems
**Issue**: Plugin not appearing in WordPress admin, causing system corruption

**Root Causes Identified:**
- Incorrect plugin header format
- PHP syntax errors preventing activation
- File permission issues in Docker volumes
- Plugin conflicts with existing WordPress setup

**Solutions Implemented:**
- ✅ Complete WordPress reinstallation via Docker
- ✅ File cleanup and fresh container deployment
- 🔄 Improved plugin header validation

**Prevention Strategies:**
```php
<?php
/*
Plugin Name: SCCV Bookkeeping
Description: Accounting management system for yearly income and expense tracking
Version: 1.0.0
Author: [Your Name]
*/

// Prevent direct access
if (!defined('ABSPATH')) {
    exit;
}

// Plugin activation hook
register_activation_hook(__FILE__, 'sccv_create_database_table');
```

### 🛠️ Development Best Practices
- **Version Control**: Commit changes frequently
- **Backup Strategy**: Export database before major changes
- **Testing Environment**: Always test in Docker container first
- **Code Validation**: Check PHP syntax before activation

---

## 📚 Resources & References

### Docker Commands
```bash
# Start containers
docker-compose up -d

# View logs
docker-compose logs wordpress

# Access WordPress container
docker exec -it [container_name] bash

# Restart services
docker-compose restart
```

### WordPress Development
- Plugin development guidelines
- Database API (`$wpdb` usage)
- Admin menu creation
- File upload handling

---

## 🎯 Next Session Goals
1. Fix plugin activation issues
2. Implement basic admin interface
3. Create CSV import functionality
4. Test bank data parsing logic

---

*Last Updated: June 3, 2025*  
*Development Environment: Docker + WordPress + MySQL*