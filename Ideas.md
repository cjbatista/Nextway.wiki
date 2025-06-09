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

sccv-bookkeeping-project/
├── docker-compose.yml # WordPress + MySQL containers
├── .env # Environment config
├── .gitignore # Ignore volumes/backups
├── README.md # Project overview
├── plugins/ # Custom plugin directory
│ └── sccv-bookkeeping/
│ ├── sccv-bookkeeping.php
│ ├── includes/
│ │ ├── admin/
│ │ ├── database/
│ │ ├── import/
│ │ └── export/
│ ├── assets/
│ │ ├── css/
│ │ └── js/
│ └── templates/
├── wordpress_data/ # WordPress volume
├── mysql_data/ # MySQL volume
└── backups/ # Manual backups

