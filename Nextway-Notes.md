# Nextway Technologies Vietnam - Development Overview

## 🏢 Company Technology Stack

### ☁️ **Cloud Infrastructure**
- Cloud-based development and deployment
- Scalable architecture for business applications
- Remote development environment support

### 🛠️ **Core Technologies**
- **Ruby on Rails** - Primary web application framework
- **WordPress** - Content management and plugin development
- **Docker** - Containerization for development and deployment

---

## 🏗️ System Architecture Questions

### 📋 Understanding the Big Picture
**"What is the overall architecture of the system we're working on?"**
- Helps understand how WordPress/Docker fits into the broader technology ecosystem
- Clarifies integration points between different services
- Provides context for development decisions

### 🌐 Environment Strategy
**"How are Docker and WordPress used in production vs. development?"**
- Development: Containerized local environments for consistent setup
- Production: Scalable deployment with proper security measures
- Staging: Testing environment that mirrors production

### 📚 Documentation & Standards
**"Are there internal documentation or best practices I should follow?"**
- Company coding standards and conventions
- Development workflow procedures
- Code review processes
- Quality assurance guidelines

---

## 🔐 Access & Security

### 🗝️ Credentials & Environment Access
**"Where can I find credentials or access info for the cloud server or dev environment?"**
- Secure credential management system
- Development environment access procedures
- Production access protocols (limited/supervised)
- VPN or security requirements

### ⚠️ Safety Protocols
- Work with production/development instances safely
- Data protection guidelines
- Backup verification procedures

---

## 📝 Version Control & Workflow

### 🔄 Git Strategy
**"Do you use version control (e.g., Git)? What branching strategy should I follow?"**

**Recommended Git Workflow:**
```bash
# Feature development
git checkout -b feature/sccv-bookkeeping-plugin
git add .
git commit -m "Add: SCCV bookkeeping plugin structure"
git push origin feature/sccv-bookkeeping-plugin

# Code review via pull request
# Merge to development branch
# Deploy to staging for testing
# Merge to main/production branch
```

**Branching Strategy:**
- `main` - Production-ready code
- `development` - Integration branch for features
- `feature/*` - Individual feature development
- `hotfix/*` - Emergency production fixes

---

## 💾 Data Management & Operations

### 🗄️ Backup & Persistence Strategy
**"How do you handle backups, data persistence, and updates in your Dockerized WordPress setup?"**

**Docker Data Persistence:**
```yaml
# Example volume management
volumes:
  wordpress_data:
    driver: local
  mysql_data:
    driver: local
  backup_data:
    driver: local
```

**Backup Procedures:**
- Automated daily database backups
- WordPress file system snapshots
- Version-controlled plugin code
- Regular backup testing and restoration

**Update Management:**
- Containerized WordPress core updates
- Plugin version control
- Database migration procedures
- Rollback strategies

---

## 🚀 Development Best Practices

### 📋 Current Project Focus
- **SCCV Bookkeeping Plugin Development**
- **Docker Environment Optimization**
- **WordPress Security Implementation**
- **Database Design & Management**

### 🔧 Development Tools
- **VS Code** - Primary IDE with Docker extensions
- **Docker Desktop** - Container management
- **Git** - Version control system
- **phpMyAdmin** - Database administration

### 📊 Quality Assurance
- Code review requirements
- Testing procedures for plugins
- Documentation standards
- Security audit processes

---

## 🎯 Internship Goals & Learning Path

### 📈 Technical Skills Development
- [ ] Master Docker containerization
- [ ] WordPress plugin development expertise
- [ ] Database design and optimization
- [ ] Version control best practices
- [ ] Cloud deployment understanding

### 💼 Business Impact
- [ ] Complete SCCV bookkeeping system
- [ ] Contribute to company WordPress solutions
- [ ] Improve development workflow efficiency
- [ ] Document knowledge for team sharing

---

## 📞 Key Contacts & Resources

### 📚 Documentation Access
- Internal wiki/documentation system
- Company GitHub repositories
- Development environment guides
- Security protocols documentation

### 🔧 Tool Access
- Company cloud accounts
- Development server credentials
- Shared development resources
- Communication channels (Slack, Teams, etc.)

---

## ⚡ Quick Start Checklist

### 🏁 First Week Setup
- [ ] Obtain necessary access credentials
- [ ] Set up local Docker development environment
- [ ] Clone relevant repositories
- [ ] Review company coding standards
- [ ] Understand backup and deployment procedures

### 🔄 Ongoing Development
- [ ] Follow Git workflow procedures
- [ ] Regular code commits and documentation
- [ ] Participate in code reviews
- [ ] Maintain development environment
- [ ] Stay updated on company best practices

---

📅 **Last Updated:** June 9, 2025  
🏢 **Company:** Nextway Technologies Vietnam  
👨‍💻 **Role:** Software Development Intern  
🎯 **Focus:** Docker + WordPress Development