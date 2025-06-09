<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 SCCV Bookkeeping Plugin - Development Wiki</h1>
<h2>🚀 Project Overview</h2>
<p>Complete WordPress bookkeeping system for managing income, expenses, and bank data imports with yearly organization. This plugin provides a comprehensive accounting solution for small businesses and organizations.</p>
<hr>
<h2>🐳 Docker Development Environment</h2>
<h3>Docker Compose Configuration</h3>
<p>Complete containerized development environment with WordPress, MySQL, and phpMyAdmin.</p>
<pre><code class="language-yaml">version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    container_name: sccv_wordpress
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress123
      WORDPRESS_DB_NAME: sccv_bookkeeping_db
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      - db
    restart: always

  db:
    image: mysql:8.0
    container_name: sccv_mysql
    environment:
      MYSQL_DATABASE: sccv_bookkeeping_db
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress123
      MYSQL_ROOT_PASSWORD: rootpass123
    volumes:
      - mysql_data:/var/lib/mysql
    restart: always

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: sccv_phpmyadmin
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: rootpass123
    depends_on:
      - db
    restart: always

volumes:
  mysql_data:
  wordpress_data:
</code></pre>
<h3>Quick Start Commands</h3>
<pre><code class="language-bash"># Start the environment
docker-compose up -d

# Check logs
docker-compose logs wordpress

# Stop environment
docker-compose down

# Access WordPress: http://localhost:8080
# Access phpMyAdmin: http://localhost:8081
</code></pre>
<hr>
<h2>🧪 Plugin Testing &amp; Installation</h2>
<h3>Simple Test Plugin</h3>
<p>Before implementing the full system, use this minimal test to verify WordPress plugin installation:</p>
<pre><code class="language-php">&lt;?php
/**
 * Plugin Name: SCCV Bookkeeping System
 * Description: Test plugin to verify installation
 * Version: 1.0.0
 * Author: Charles
 */

if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

add_action( 'admin_menu', 'sccv_add_menu' );

function sccv_add_menu() {
    add_menu_page( 'Bookkeeping', 'Bookkeeping', 'manage_options', 'sccv-test', 'sccv_page' );
}

function sccv_page() {
    echo '&lt;h1&gt;It Works!&lt;/h1&gt;&lt;p&gt;Plugin is installed correctly.&lt;/p&gt;';
}
?&gt;
</code></pre>
<p><strong>Installation Steps:</strong></p>
<ol>
<li>Save as <code>sccv-bookkeeping.php</code> in <code>/wp-content/plugins/sccv-bookkeeping/</code></li>
<li>Activate plugin in WordPress admin</li>
<li>Check for "Bookkeeping" menu item</li>
<li>✅ Success: Shows "It Works!" message</li>
</ol>
<hr>
<h2>💻 Complete Plugin Architecture</h2>
<h3>🏗️ Core Plugin Structure</h3>
<pre><code class="language-php">class SCCV_Bookkeeping {
    private $table_name;
    
    public function __construct() {
        global $wpdb;
        $this-&gt;table_name = $wpdb-&gt;prefix . 'sccv_bookkeeping';

        add_action( 'init', array( $this, 'init' ) );
        register_activation_hook( __FILE__, array( $this, 'create_tables' ) );
        register_deactivation_hook( __FILE__, array( $this, 'cleanup' ) );
    }
}
</code></pre>
<h3>🗄️ Database Schema</h3>
<pre><code class="language-sql">-- Main bookkeeping table
CREATE TABLE wp_sccv_bookkeeping (
    id mediumint(9) NOT NULL AUTO_INCREMENT,
    year int(4) NOT NULL,
    type varchar(20) NOT NULL,
    category varchar(100) DEFAULT '',
    amount decimal(10,2) NOT NULL,
    description text DEFAULT '',
    transaction_date date NOT NULL,
    created_at datetime DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    KEY year_type (year, type)
);
</code></pre>
<p><strong>Sample Data Structure:</strong></p>

Year | Type | Category | Amount | Description | Date
-- | -- | -- | -- | -- | --
2024 | income | Sales | 5000.00 | Product sales Q1 | 2024-03-15
2024 | expense | Office Supplies | 250.00 | Printer paper | 2024-03-10


<hr>
<h2>🎯 Feature Implementation</h2>
<h3>📊 Dashboard Features</h3>
<h4>✅ Year Selection &amp; Summary</h4>
<ul>
<li><strong>Functionality</strong>: Dropdown year selector with financial summaries</li>
<li><strong>Data Display</strong>: Total income, expenses, net profit</li>
<li><strong>Visual Elements</strong>: Color-coded summary boxes</li>
<li><strong>Recent Entries</strong>: Last 10 transactions table</li>
</ul>
<h4>🎨 Dashboard Styling</h4>
<pre><code class="language-css">.sccv-summary-boxes {
    display: flex;
    gap: 20px;
    margin: 20px 0;
}

.sccv-box.income {
    border-left: 4px solid #28a745;
    padding: 10px;
}

.sccv-box.expense {
    border-left: 4px solid #dc3545;
    padding: 10px;
}
</code></pre>
<h3>➕ Add Entry System</h3>
<h4>Form Fields</h4>
<ul>
<li><strong>Year</strong>: Dropdown (2020-current)</li>
<li><strong>Type</strong>: Income/Expense selector</li>
<li><strong>Category</strong>: Text input for categorization</li>
<li><strong>Amount</strong>: Decimal number input</li>
<li><strong>Description</strong>: Optional textarea</li>
<li><strong>Date</strong>: Date picker (defaults to today)</li>
</ul>
<h4>Data Validation</h4>
<pre><code class="language-php">// Example: sanitize and validate POST data
$year = intval($_POST['year']);
$type = sanitize_text_field($_POST['type']);
$category = sanitize_text_field($_POST['category']);
$amount = floatval($_POST['amount']);
$description = sanitize_textarea_field($_POST['description']);
$transaction_date = sanitize_text_field($_POST['transaction_date']);
</code></pre>
<hr>
<h2>🛠️ Plugin Activation Hook Placement Fix</h2>
<p><strong>Important:</strong> <code>register_activation_hook()</code> must be called <strong>outside</strong> any class or function, like this:</p>
<pre><code class="language-php">&lt;?php
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

class SCCV_Bookkeeping {
    public function __construct() {
        add_action( 'init', array( $this, 'init' ) );
    }

    public function init() {
        // plugin initialization code here
    }

    public static function create_tables() {
        global $wpdb;
        $table_name = $wpdb-&gt;prefix . 'sccv_bookkeeping';
        $charset_collate = $wpdb-&gt;get_charset_collate();

        $sql = "CREATE TABLE $table_name (
            id mediumint(9) NOT NULL AUTO_INCREMENT,
            year int(4) NOT NULL,
            type varchar(20) NOT NULL,
            category varchar(100) DEFAULT '',
            amount decimal(10,2) NOT NULL,
            description text DEFAULT '',
            transaction_date date NOT NULL,
            created_at datetime DEFAULT CURRENT_TIMESTAMP,
            PRIMARY KEY (id)
        ) $charset_collate;";

        require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
        dbDelta( $sql );
    }
}

// Instantiate the class
$sccv_bookkeeping = new SCCV_Bookkeeping();

// Register activation hook here (outside class)
register_activation_hook( __FILE__, array( 'SCCV_Bookkeeping', 'create_tables' ) );
</code></pre>
<hr>
<h2>🌍 Internationalization (i18n) Example</h2>
<p>Wrap all user-facing strings in translation functions for localization:</p>
<pre><code class="language-php">echo '&lt;h1&gt;' . esc_html__( 'It Works!', 'sccv-bookkeeping' ) . '&lt;/h1&gt;';
echo '&lt;p&gt;' . esc_html__( 'Plugin is installed correctly.', 'sccv-bookkeeping' ) . '&lt;/p&gt;';
</code></pre>
<hr>
<h2>🔒 Security Best Practices</h2>
<p>Always check nonce for form submissions:</p>
<pre><code class="language-php">if ( ! isset( $_POST['sccv_nonce'] ) || ! wp_verify_nonce( $_POST['sccv_nonce'], 'sccv_save_entry' ) ) {
    wp_die( 'Security check failed.' );
}
</code></pre>
<p><strong>Security Checklist:</strong></p>
<ul>
<li>[x] Sanitize all inputs as shown above</li>
<li>[x] Use nonce verification for forms</li>
<li>[x] Escape output with <code>esc_html()</code>, <code>esc_attr()</code>, etc.</li>
<li>[x] Check user capabilities before actions</li>
</ul>
<hr>
<h2>✅ Development Progress Summary</h2>
<h3>✅ Completed Features</h3>
<ul>
<li>[x] Docker environment setup with phpMyAdmin</li>
<li>[x] Plugin activation hook placement fixed</li>
<li>[x] Security best practices implemented</li>
<li>[x] Database schema designed</li>
<li>[x] Basic plugin structure established</li>
<li>[x] Internationalization framework added</li>
</ul>
<h3>🔄 In Progress</h3>
<ul>
<li>[⚠️] Dashboard styling implementation</li>
<li>[⚠️] Form validation and sanitization</li>
<li>[⚠️] Year-based filtering system</li>
</ul>
<h3>📋 Next Development Goals</h3>
<ul>
<li>[ ] Complete dashboard summary boxes</li>
<li>[ ] Implement add entry form</li>
<li>[ ] Build data display tables</li>
<li>[ ] Add CSV import functionality</li>
<li>[ ] Create export features</li>
<li>[ ] Write comprehensive tests</li>
</ul>
<hr>
<h2>🧰 Development Tools &amp; Commands</h2>
<h3>Docker Management</h3>
<pre><code class="language-bash"># View container status
docker-compose ps

# Restart specific service
docker-compose restart wordpress

# View database logs
docker-compose logs db

# Access WordPress container
docker exec -it sccv_wordpress bash
</code></pre>
<h3>WordPress Development</h3>
<ul>
<li>Use <code>$wpdb</code> for database operations</li>
<li>Follow WordPress coding standards</li>
<li>Test plugin activation/deactivation</li>
<li>Use WordPress hooks and filters appropriately</li>
</ul>
<hr>
<p>📅 <strong>Last Updated:</strong> June 9, 2025<br>
🛠️ <strong>Environment:</strong> Docker + WordPress 6.x + MySQL 8.0 + phpMyAdmin<br>
📦 <strong>Plugin Status:</strong> Core Structure Complete, Features In Development<br>
👨‍💻 <strong>Lead Developer:</strong> Charles</p></body></html><!--EndFragment-->
</body>
</html>