<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker WordPress Development Wiki</h1>
<h2>📋 Project Overview</h2>
<p>Developing a WordPress plugin for SCCV bookkeeping system using Docker containerization. The goal is to create a modular accounting plugin that manages incomes, expenses, and bank data imports, organized by financial year.</p>
<hr>
<h2>🐳 Docker Environment Setup</h2>
<h3>Initial Setup (June 2, 2025)</h3>
<ul>
<li>[x] Docker installed</li>
<li>[x] WordPress container deployed and running</li>
<li>[x] MySQL container connected with WordPress</li>
<li>[x] Docker volumes mapped for persistent development</li>
</ul>
<h3>Docker Configuration Files</h3>
<pre><code class="language-yaml">version: '3.8'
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
</code></pre>
<hr>
<h2>💼 SCCV Bookkeeping Plugin Development</h2>
<h3>🎯 Core Goals</h3>
<p><strong>Purpose:</strong> Replace Excel-based accounting with a clean, extensible WP plugin</p>
<p><strong>Features:</strong></p>
<ul>
<li>Year-based tracking of income and expenses</li>
<li>Category and subcategory tagging</li>
<li>CSV bank statement import</li>
<li>Admin dashboard for overview &amp; editing</li>
</ul>
<h3>🧱 File &amp; Class Structure</h3>
<p><strong>Plugin Location:</strong></p>
<pre><code>wp-content/plugins/sccv-bookkeeping-1/
</code></pre>
<p><strong>Key Components:</strong></p>
<pre><code>includes/
├── Admin/
│   ├── CategoriesListTable.php
│   ├── IncomesListTable.php
│   └── SubCategoriesListTable.php     # uses WP_List_Table for admin UI
├── Controllers/
│   ├── CategoryController.php
│   ├── IncomeController.php
│   └── SubCategoryController.php
├── Core/
│   ├── BaseController.php             # base logic for controllers
│   └── View.php                       # loads Blade-style admin views
├── Models/                            # (planned)
└── Views/
    └── View.php                       # display helper logic
routes/
└── web.php                           # custom routing logic inside admin
sccv_bookkeeping.php                  # main plugin file (entry point)
</code></pre>
<hr>
<h2>⚙️ Development Progress</h2>
<h3>✅ Completed</h3>
<ul>
<li>[x] Docker + WordPress environment functional</li>
<li>[x] Plugin skeleton created with custom namespaces</li>
<li>[x] Table UI classes (WP_List_Table) scaffolded for Categories, Subcategories, Incomes</li>
<li>[x] Admin controller routing initialized</li>
<li>[x] Base MVC structure under includes/</li>
</ul>
<h3>🔄 In Progress</h3>
<ul>
<li>[⚠️] <strong>Year Dropdown Filter (Admin UI)</strong>
<ul>
<li>Enable filtering of incomes and expenses per selected year</li>
</ul>
</li>
<li>[⚠️] <strong>Income Entry Form</strong>
<ul>
<li>Add/edit form using WordPress Settings API or custom meta boxes</li>
</ul>
</li>
<li>[⚠️] <strong>Expense Entry Form</strong>
<ul>
<li>Mirrored structure to income</li>
</ul>
</li>
<li>[⚠️] <strong>Subcategory Admin Page</strong>
<ul>
<li>UI and database linkage via SubCategoriesListTable</li>
</ul>
</li>
</ul>
<hr>
<h2>📦 Feature Pipeline</h2>
<h3>1. 🏦 Bank CSV Import</h3>
<p><strong>Planned Workflow:</strong></p>
<ul>
<li>Admin UI: file upload form</li>
<li>PHP: handle upload + parse CSV</li>
<li>Validate format → map to wp_sccv_bookkeeping</li>
<li>Insert rows in batch with $wpdb-&gt;insert</li>
</ul>
<pre><code class="language-php">function handle_csv_upload() {
    // Validate upload
    // Open file with fopen + fgetcsv
    // Check for correct column headers
    // Loop through rows and validate content
    // Insert rows via $wpdb
}
</code></pre>
<h3>2. 📊 Dashboard Overview</h3>
<ul>
<li>Year filter + summary: totals for income/expenses</li>
<li>Table view of recent entries</li>
<li>Inline action buttons (Edit, Delete)</li>
<li>Export CSV of current year</li>
</ul>
<hr>
<h2>⚠️ Troubleshooting &amp; Fixes</h2>
<h3>🐛 Plugin Not Detected</h3>
<p><strong>Root Causes:</strong></p>
<ul>
<li>❌ Improper file headers</li>
<li>❌ Fatal PHP errors</li>
<li>❌ Misplaced folders</li>
<li>❌ Wrong Docker volume mapping</li>
</ul>
<p><strong>Fixes:</strong></p>
<ul>
<li>[x] Verified sccv_bookkeeping.php headers:</li>
</ul>
<pre><code class="language-php">&lt;?php
/*
Plugin Name: SCCV Bookkeeping
Description: Accounting management plugin for yearly income/expense tracking
Version: 1.0.0
Author: Your Name
*/
</code></pre>
<ul>
<li>[x] Docker volumes refreshed</li>
<li>[x] File permission reset</li>
<li>[x] Linting PHP with <code>php -l</code> before upload</li>
</ul>
<hr>
<h2>🧪 Development Standards</h2>

Practice | Status
-- | --
Frequent Git commits | ✅
Database backups | ✅
Syntax validation | ✅
Docker-only testing | ✅
MVC plugin structure | ✅


<hr>
<h2>🧰 Helpful Commands</h2>
<h3>Docker</h3>
<pre><code class="language-bash">docker-compose up -d              # Start environment
docker-compose restart           # Restart containers
docker-compose logs              # Debug output
docker exec -it wordpress bash   # Access container shell
</code></pre>
<h3>WordPress Dev</h3>
<ul>
<li>Use <code>WP_List_Table</code> for admin lists</li>
<li>Access <code>$wpdb</code> for raw SQL</li>
<li>Register admin pages via <code>add_menu_page</code></li>
<li>Use <code>register_activation_hook</code> for DB setup</li>
</ul>
<hr>
<h2>🎯 Next Session Goals</h2>
<ul>
<li>[ ] Finalize subcategory list/table logic</li>
<li>[ ] Add "Add New Income" form &amp; DB write</li>
<li>[ ] Create Bank CSV Import form</li>
<li>[ ] Link admin menu navigation to routes</li>
<li>[ ] Build out model classes</li>
</ul>
<hr>
<p>📅 <strong>Last Updated:</strong> June 9, 2025<br>
🛠️ <strong>Environment:</strong> Docker + WordPress 6.x + MySQL + Custom MVC Plugin<br>
📦 <strong>Plugin Namespace:</strong> AccountingPlugin*<br>
👨‍💻 <strong>Lead Dev:</strong> [Your Name]</p></body></html><!--EndFragment-->
</body>
</html>