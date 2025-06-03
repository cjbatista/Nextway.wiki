Welcome to the Nextway wiki!

**Simple Test File
Create this simple file first to test. Save it as sccv-bookkeeping.php:**

***

php<?php
/**
 * Plugin Name: SCCV Bookkeeping System
 * Description: Test plugin to verify installation
 * Version: 1.0.0
 * Author: Charles
 */

if (!defined('ABSPATH')) {
    exit;
}

add_action('admin_menu', 'sccv_add_menu');

function sccv_add_menu() {
    add_menu_page('Bookkeeping', 'Bookkeeping', 'manage_options', 'sccv-test', 'sccv_page');
}

function sccv_page() {
    echo '<h1>It Works!</h1><p>Plugin is installed correctly.</p>';
}
?>

***


**docker-compose.yml**
***

version: '3.8'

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

***

# **THE PLUGIN**
<?php
/**
 * Plugin Name: SCCV Bookkeeping System
 * Plugin URI: https://yourwebsite.com
 * Description: Complete bookkeeping system for managing income, expenses, and bank imports by year
 * Version: 1.0.0
 * Author: Your Name
 * License: GPL v2 or later
 */

// Prevent direct access
if (!defined('ABSPATH')) {
    exit;
}

class SCCV_Bookkeeping {
    
    private $table_name;
    
    public function __construct() {
        global $wpdb;
        $this->table_name = $wpdb->prefix . 'sccv_bookkeeping';
        
        // Hook into WordPress
        add_action('init', array($this, 'init'));
        register_activation_hook(__FILE__, array($this, 'create_tables'));
        register_deactivation_hook(__FILE__, array($this, 'cleanup'));
    }
    
    public function init() {
        // Add admin menu
        add_action('admin_menu', array($this, 'add_admin_menu'));
        
        // Handle form submissions
        add_action('admin_post_sccv_add_entry', array($this, 'handle_add_entry'));
        add_action('admin_post_sccv_import_csv', array($this, 'handle_csv_import'));
        
        // Add styles and scripts
        add_action('admin_enqueue_scripts', array($this, 'enqueue_admin_assets'));
    }
    
    public function create_tables() {
        global $wpdb;
        
        $charset_collate = $wpdb->get_charset_collate();
        
        $sql = "CREATE TABLE {$this->table_name} (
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
        ) $charset_collate;";
        
        require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
        dbDelta($sql);
        
        // Insert sample data
        $this->insert_sample_data();
    }
    
    private function insert_sample_data() {
        global $wpdb;
        
        $sample_data = array(
            array(
                'year' => 2024,
                'type' => 'income',
                'category' => 'Sales',
                'amount' => 5000.00,
                'description' => 'Product sales Q1',
                'transaction_date' => '2024-03-15'
            ),
            array(
                'year' => 2024,
                'type' => 'expense',
                'category' => 'Office Supplies',
                'amount' => 250.00,
                'description' => 'Printer paper and ink',
                'transaction_date' => '2024-03-10'
            ),
            array(
                'year' => 2024,
                'type' => 'income',
                'category' => 'Consulting',
                'amount' => 2500.00,
                'description' => 'Web development project',
                'transaction_date' => '2024-02-20'
            )
        );
        
        foreach ($sample_data as $data) {
            $wpdb->insert($this->table_name, $data);
        }
    }
    
    public function add_admin_menu() {
        add_menu_page(
            'SCCV Bookkeeping',
            'Bookkeeping',
            'manage_options',
            'sccv-bookkeeping',
            array($this, 'dashboard_page'),
            'dashicons-chart-line',
            26
        );
        
        add_submenu_page(
            'sccv-bookkeeping',
            'Add Entry',
            'Add Entry',
            'manage_options',
            'sccv-add-entry',
            array($this, 'add_entry_page')
        );
        
        add_submenu_page(
            'sccv-bookkeeping',
            'Import CSV',
            'Import CSV',
            'manage_options',
            'sccv-import-csv',
            array($this, 'import_csv_page')
        );
        
        add_submenu_page(
            'sccv-bookkeeping',
            'Reports',
            'Reports',
            'manage_options',
            'sccv-reports',
            array($this, 'reports_page')
        );
    }
    
    public function enqueue_admin_assets($hook) {
        if (strpos($hook, 'sccv-bookkeeping') !== false) {
            wp_enqueue_style('sccv-admin-style', plugin_dir_url(__FILE__) . 'admin-style.css');
            wp_enqueue_script('sccv-admin-script', plugin_dir_url(__FILE__) . 'admin-script.js', array('jquery'));
        }
    }
    
    public function dashboard_page() {
        global $wpdb;
        
        // Get current year data
        $current_year = date('Y');
        $selected_year = isset($_GET['year']) ? intval($_GET['year']) : $current_year;
        
        // Get available years
        $years = $wpdb->get_col("SELECT DISTINCT year FROM {$this->table_name} ORDER BY year DESC");
        if (empty($years)) {
            $years = array($current_year);
        }
        
        // Get summary data
        $income_total = $wpdb->get_var($wpdb->prepare(
            "SELECT SUM(amount) FROM {$this->table_name} WHERE year = %d AND type = 'income'",
            $selected_year
        ));
        
        $expense_total = $wpdb->get_var($wpdb->prepare(
            "SELECT SUM(amount) FROM {$this->table_name} WHERE year = %d AND type = 'expense'",
            $selected_year
        ));
        
        $income_total = $income_total ? $income_total : 0;
        $expense_total = $expense_total ? $expense_total : 0;
        $profit = $income_total - $expense_total;
        
        // Get recent entries
        $recent_entries = $wpdb->get_results($wpdb->prepare(
            "SELECT * FROM {$this->table_name} WHERE year = %d ORDER BY created_at DESC LIMIT 10",
            $selected_year
        ));
        
        ?>
        <div class="wrap">
            <h1>SCCV Bookkeeping Dashboard</h1>
            
            <div class="sccv-year-selector">
                <h2>Select Year</h2>
                <form method="get">
                    <input type="hidden" name="page" value="sccv-bookkeeping">
                    <select name="year" onchange="this.form.submit()">
                        <?php foreach ($years as $year): ?>
                            <option value="<?php echo $year; ?>" <?php selected($selected_year, $year); ?>>
                                <?php echo $year; ?>
                            </option>
                        <?php endforeach; ?>
                    </select>
                </form>
            </div>
            
            <div class="sccv-summary-boxes">
                <div class="sccv-box income">
                    <h3>Total Income</h3>
                    <p class="amount">$<?php echo number_format($income_total, 2); ?></p>
                </div>
                <div class="sccv-box expense">
                    <h3>Total Expenses</h3>
                    <p class="amount">$<?php echo number_format($expense_total, 2); ?></p>
                </div>
                <div class="sccv-box profit <?php echo $profit >= 0 ? 'positive' : 'negative'; ?>">
                    <h3>Net Profit</h3>
                    <p class="amount">$<?php echo number_format($profit, 2); ?></p>
                </div>
            </div>
            
            <div class="sccv-recent-entries">
                <h2>Recent Entries for <?php echo $selected_year; ?></h2>
                <?php if (!empty($recent_entries)): ?>
                    <table class="wp-list-table widefat fixed striped">
                        <thead>
                            <tr>
                                <th>Date</th>
                                <th>Type</th>
                                <th>Category</th>
                                <th>Description</th>
                                <th>Amount</th>
                            </tr>
                        </thead>
                        <tbody>
                            <?php foreach ($recent_entries as $entry): ?>
                                <tr>
                                    <td><?php echo date('M d, Y', strtotime($entry->transaction_date)); ?></td>
                                    <td><span class="sccv-type-badge <?php echo $entry->type; ?>"><?php echo ucfirst($entry->type); ?></span></td>
                                    <td><?php echo esc_html($entry->category); ?></td>
                                    <td><?php echo esc_html($entry->description); ?></td>
                                    <td class="amount <?php echo $entry->type; ?>">$<?php echo number_format($entry->amount, 2); ?></td>
                                </tr>
                            <?php endforeach; ?>
                        </tbody>
                    </table>
                <?php else: ?>
                    <p>No entries found for <?php echo $selected_year; ?>. <a href="<?php echo admin_url('admin.php?page=sccv-add-entry'); ?>">Add your first entry</a></p>
                <?php endif; ?>
            </div>
        </div>
        
        <style>
            .sccv-summary-boxes {
                display: flex;
                gap: 20px;
                margin: 20px 0;
            }
            .sccv-box {
                flex: 1;
                padding: 20px;
                background: #fff;
                border: 1px solid #ddd;
                border-radius: 5px;
                text-align: center;
            }
            .sccv-box.income {
                border-left: 4px solid #28a745;
            }
            .sccv-box.expense {
                border-left: 4px solid #dc3545;
            }
            .sccv-box.profit.positive {
                border-left: 4px solid #28a745;
            }
            .sccv-box.profit.negative {
                border-left: 4px solid #dc3545;
            }
            .sccv-box h3 {
                margin: 0 0 10px 0;
                color: #333;
            }
            .sccv-box .amount {
                font-size: 24px;
                font-weight: bold;
                margin: 0;
            }
            .sccv-type-badge {
                padding: 3px 8px;
                border-radius: 3px;
                font-size: 12px;
                color: white;
            }
            .sccv-type-badge.income {
                background: #28a745;
            }
            .sccv-type-badge.expense {
                background: #dc3545;
            }
            .amount.income {
                color: #28a745;
            }
            .amount.expense {
                color: #dc3545;
            }
            .sccv-year-selector {
                background: #f9f9f9;
                padding: 15px;
                border-radius: 5px;
                margin-bottom: 20px;
            }
        </style>
        <?php
    }
    
    public function add_entry_page() {
        if (isset($_GET['success'])) {
            echo '<div class="notice notice-success"><p>Entry added successfully!</p></div>';
        }
        if (isset($_GET['error'])) {
            echo '<div class="notice notice-error"><p>Error: ' . esc_html($_GET['error']) . '</p></div>';
        }
        
        ?>
        <div class="wrap">
            <h1>Add New Entry</h1>
            
            <form method="post" action="<?php echo admin_url('admin-post.php'); ?>" class="sccv-form">
                <input type="hidden" name="action" value="sccv_add_entry">
                <?php wp_nonce_field('sccv_add_entry_nonce'); ?>
                
                <table class="form-table">
                    <tr>
                        <th><label for="year">Year</label></th>
                        <td>
                            <select name="year" id="year" required>
                                <?php for ($year = date('Y'); $year >= 2020; $year--): ?>
                                    <option value="<?php echo $year; ?>" <?php selected($year, date('Y')); ?>>
                                        <?php echo $year; ?>
                                    </option>
                                <?php endfor; ?>
                            </select>
                        </td>
                    </tr>
                    <tr>
                        <th><label for="type">Type</label></th>
                        <td>
                            <select name="type" id="type" required>
                                <option value="income">Income</option>
                                <option value="expense">Expense</option>
                            </select>
                        </td>
                    </tr>
                    <tr>
                        <th><label for="category">Category</label></th>
                        <td>
                            <input type="text" name="category" id="category" class="regular-text" placeholder="e.g., Sales, Office Supplies, etc.">
                        </td>
                    </tr>
                    <tr>
                        <th><label for="amount">Amount</label></th>
                        <td>
                            <input type="number" name="amount" id="amount" step="0.01" min="0" class="regular-text" required>
                        </td>
                    </tr>
                    <tr>
                        <th><label for="description">Description</label></th>
                        <td>
                            <textarea name="description" id="description" rows="3" cols="50" placeholder="Optional description"></textarea>
                        </td>
                    </tr>
                    <tr>
                        <th><label for="transaction_date">Date</label></th>
                        <td>
                            <input type="date" name="transaction_date" id="transaction_date" value="<?php echo date('Y-m-d'); ?>" required>
                        </td>
                    </tr>
                </table>
                
                <p class="submit">
                    <input type="submit" class="button-primary" value="Add Entry">
                    <a href="<?php echo admin_url('admin.php?page=sccv-bookkeeping'); ?>" class="button">Cancel</a>
                </p>
            </form>
        </div>
        <?php
    }
    
    public function import_csv_page() {
        if (isset($_GET['success'])) {
            echo '<div class="notice notice-success"><p>' . esc_html($_GET['success']) . '</p></div>';
        }
        if (isset($_GET['error'])) {
            echo '<div class="notice notice-error"><p>Error: ' . esc_html($_GET['error']) . '</p></div>';
        }
        
        ?>
        <div class="wrap">
            <h1>Import CSV Bank Data</h1>
            
            <div class="sccv-import-instructions">
                <h2>CSV Format Instructions</h2>
                <p>Your CSV file should have the following columns (in this order):</p>
                <ol>
                    <li><strong>Date</strong> - Format: YYYY-MM-DD (e.g., 2024-03-15)</li>
                    <li><strong>Type</strong> - Either "income" or "expense"</li>
                    <li><strong>Category</strong> - Category name (e.g., "Sales", "Office Supplies")</li>
                    <li><strong>Amount</strong> - Number without currency symbol (e.g., 150.00)</li>
                    <li><strong>Description</strong> - Optional description</li>
                </ol>
                <p><strong>Example CSV content:</strong></p>
                <pre>2024-03-15,income,Sales,5000.00,Product sales Q1
2024-03-10,expense,Office Supplies,250.00,Printer paper and ink</pre>
            </div>
            
            <form method="post" action="<?php echo admin_url('admin-post.php'); ?>" enctype="multipart/form-data" class="sccv-form">
                <input type="hidden" name="action" value="sccv_import_csv">
                <?php wp_nonce_field('sccv_import_csv_nonce'); ?>
                
                <table class="form-table">
                    <tr>
                        <th><label for="year">Import to Year</label></th>
                        <td>
                            <select name="year" id="year" required>
                                <?php for ($year = date('Y'); $year >= 2020; $year--): ?>
                                    <option value="<?php echo $year; ?>" <?php selected($year, date('Y')); ?>>
                                        <?php echo $year; ?>
                                    </option>
                                <?php endfor; ?>
                            </select>
                        </td>
                    </tr>
                    <tr>
                        <th><label for="csv_file">CSV File</label></th>
                        <td>
                            <input type="file" name="csv_file" id="csv_file" accept=".csv" required>
                            <p class="description">Select a CSV file to import</p>
                        </td>
                    </tr>
                </table>
                
                <p class="submit">
                    <input type="submit" class="button-primary" value="Import CSV">
                    <a href="<?php echo admin_url('admin.php?page=sccv-bookkeeping'); ?>" class="button">Cancel</a>
                </p>
            </form>
        </div>
        
        <style>
            .sccv-import-instructions {
                background: #f9f9f9;
                padding: 20px;
                border-radius: 5px;
                margin-bottom: 20px;
            }
            .sccv-import-instructions pre {
                background: #fff;
                padding: 10px;
                border: 1px solid #ddd;
                border-radius: 3px;
            }
        </style>
        <?php
    }
    
    public function reports_page() {
        global $wpdb;
        
        $selected_year = isset($_GET['year']) ? intval($_GET['year']) : date('Y');
        
        // Get available years
        $years = $wpdb->get_col("SELECT DISTINCT year FROM {$this->table_name} ORDER BY year DESC");
        
        // Get monthly data
        $monthly_data = $wpdb->get_results($wpdb->prepare("
            SELECT 
                MONTH(transaction_date) as month,
                type,
                SUM(amount) as total
            FROM {$this->table_name} 
            WHERE year = %d 
            GROUP BY MONTH(transaction_date), type
            ORDER BY month, type
        ", $selected_year));
        
        // Get category breakdown
        $category_data = $wpdb->get_results($wpdb->prepare("
            SELECT 
                category,
                type,
                SUM(amount) as total,
                COUNT(*) as count
            FROM {$this->table_name} 
            WHERE year = %d AND category != ''
            GROUP BY category, type
            ORDER BY total DESC
        ", $selected_year));
        
        ?>
        <div class="wrap">
            <h1>Financial Reports</h1>
            
            <div class="sccv-year-selector">
                <h2>Select Year</h2>
                <form method="get">
                    <input type="hidden" name="page" value="sccv-reports">
                    <select name="year" onchange="this.form.submit()">
                        <?php foreach ($years as $year): ?>
                            <option value="<?php echo $year; ?>" <?php selected($selected_year, $year); ?>>
                                <?php echo $year; ?>
                            </option>
                        <?php endforeach; ?>
                    </select>
                </form>
            </div>
            
            <div class="sccv-reports-grid">
                <div class="sccv-report-section">
                    <h2>Monthly Summary for <?php echo $selected_year; ?></h2>
                    <table class="wp-list-table widefat fixed striped">
                        <thead>
                            <tr>
                                <th>Month</th>
                                <th>Income</th>
                                <th>Expenses</th>
                                <th>Net</th>
                            </tr>
                        </thead>
                        <tbody>
                            <?php
                            $months = array('', 'January', 'February', 'March', 'April', 'May', 'June',
                                          'July', 'August', 'September', 'October', 'November', 'December');
                            
                            // Organize monthly data
                            $monthly_summary = array();
                            foreach ($monthly_data as $data) {
                                $monthly_summary[$data->month][$data->type] = $data->total;
                            }
                            
                            for ($month = 1; $month <= 12; $month++):
                                $income = isset($monthly_summary[$month]['income']) ? $monthly_summary[$month]['income'] : 0;
                                $expense = isset($monthly_summary[$month]['expense']) ? $monthly_summary[$month]['expense'] : 0;
                                $net = $income - $expense;
                            ?>
                                <tr>
                                    <td><?php echo $months[$month]; ?></td>
                                    <td class="amount income">$<?php echo number_format($income, 2); ?></td>
                                    <td class="amount expense">$<?php echo number_format($expense, 2); ?></td>
                                    <td class="amount <?php echo $net >= 0 ? 'income' : 'expense'; ?>">$<?php echo number_format($net, 2); ?></td>
                                </tr>
                            <?php endfor; ?>
                        </tbody>
                    </table>
                </div>
                
                <div class="sccv-report-section">
                    <h2>Category Breakdown</h2>
                    <?php if (!empty($category_data)): ?>
                        <table class="wp-list-table widefat fixed striped">
                            <thead>
                                <tr>
                                    <th>Category</th>
                                    <th>Type</th>
                                    <th>Total Amount</th>
                                    <th>Count</th>
                                </tr>
                            </thead>
                            <tbody>
                                <?php foreach ($category_data as $cat): ?>
                                    <tr>
                                        <td><?php echo esc_html($cat->category); ?></td>
                                        <td><span class="sccv-type-badge <?php echo $cat->type; ?>"><?php echo ucfirst($cat->type); ?></span></td>
                                        <td class="amount <?php echo $cat->type; ?>">$<?php echo number_format($cat->total, 2); ?></td>
                                        <td><?php echo $cat->count; ?> entries</td>
                                    </tr>
                                <?php endforeach; ?>
                            </tbody>
                        </table>
                    <?php else: ?>
                        <p>No category data available for <?php echo $selected_year; ?>.</p>
                    <?php endif; ?>
                </div>
            </div>
        </div>
        
        <style>
            .sccv-reports-grid {
                display: grid;
                gap: 30px;
                margin-top: 20px;
            }
            .sccv-report-section {
                background: #fff;
                padding: 20px;
                border: 1px solid #ddd;
                border-radius: 5px;
            }
            .sccv-year-selector {
                background: #f9f9f9;
                padding: 15px;
                border-radius: 5px;
                margin-bottom: 20px;
            }
        </style>
        <?php
    }
    
    public function handle_add_entry() {
        // Verify nonce
        if (!wp_verify_nonce($_POST['_wpnonce'], 'sccv_add_entry_nonce')) {
            wp_die('Security check failed');
        }
        
        // Sanitize input
        $year = intval($_POST['year']);
        $type = sanitize_text_field($_POST['type']);
        $category = sanitize_text_field($_POST['category']);
        $amount = floatval($_POST['amount']);
        $description = sanitize_textarea_field($_POST['description']);
        $transaction_date = sanitize_text_field($_POST['transaction_date']);
        
        // Validate
        if (!in_array($type, array('income', 'expense'))) {
            wp_redirect(admin_url('admin.php?page=sccv-import-csv&success=' . urlencode($message)));
        exit;
    }
    
    public function cleanup() {
        // Optional: Clean up when plugin is deactivated
        // We're not dropping the table to preserve data
    }
}

// Initialize the plugin
new SCCV_Bookkeeping();add-entry&error=Invalid type'));
            exit;
        }
        
        if ($amount <= 0) {
            wp_redirect(admin_url('admin.php?page=sccv-add-entry&error=Amount must be greater than 0'));
            exit;
        }
        
        // Insert into database
        global $wpdb;
        $result = $wpdb->insert(
            $this->table_name,
            array(
                'year' => $year,
                'type' => $type,
                'category' => $category,
                'amount' => $amount,
                'description' => $description,
                'transaction_date' => $transaction_date
            )
        );
        
        if ($result === false) {
            wp_redirect(admin_url('admin.php?page=sccv-add-entry&error=Database error'));
        } else {
            wp_redirect(admin_url('admin.php?page=sccv-add-entry&success=1'));
        }
        exit;
    }
    
    public function handle_csv_import() {
        // Verify nonce
        if (!wp_verify_nonce($_POST['_wpnonce'], 'sccv_import_csv_nonce')) {
            wp_die('Security check failed');
        }
        
        $year = intval($_POST['year']);
        
        // Check if file was uploaded
        if (!isset($_FILES['csv_file']) || $_FILES['csv_file']['error'] !== UPLOAD_ERR_OK) {
            wp_redirect(admin_url('admin.php?page=sccv-import-csv&error=File upload failed'));
            exit;
        }
        
        // Read CSV file
        $csv_file = $_FILES['csv_file']['tmp_name'];
        $handle = fopen($csv_file, 'r');
        
        if (!$handle) {
            wp_redirect(admin_url('admin.php?page=sccv-import-csv&error=Could not read CSV file'));
            exit;
        }
        
        global $wpdb;
        $imported = 0;
        $errors = 0;
        
        while (($data = fgetcsv($handle, 1000, ',')) !== FALSE) {
            // Skip empty lines
            if (count($data) < 4) continue;
            
            // Extract data
            $transaction_date = trim($data[0]);
            $type = trim($data[1]);
            $category = isset($data[2]) ? trim($data[2]) : '';
            $amount = isset($data[3]) ? floatval($data[3]) : 0;
            $description = isset($data[4]) ? trim($data[4]) : '';
            
            // Validate
            if (!in_array($type, array('income', 'expense')) || $amount <= 0) {
                $errors++;
                continue;
            }
            
            // Insert into database
            $result = $wpdb->insert(
                $this->table_name,
                array(
                    'year' => $year,
                    'type' => $type,
                    'category' => $category,
                    'amount' => $amount,
                    'description' => $description,
                    'transaction_date' => $transaction_date
                )
            );
            
            if ($result !== false) {
                $imported++;
            } else {
                $errors++;
            }
        }
        
        fclose($handle);
        
        $message = "Imported {$imported} entries successfully";
        if ($errors > 0) {
            $message .= " ({$errors} errors)";
        }
        
        wp_redirect(admin_url('admin.php?page=sccv-