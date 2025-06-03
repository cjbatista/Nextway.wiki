6/2/2025
- docker download and setup
- docker wordpress and setup
- docker Reuby on Rails Download and setup

6/3/2025
- Summary of your progress: Understood the Core Requirement: You need a WordPress plugin to manage accounting data (income, expenses, bank data import) on a yearly basis, inspired by an SCCV bookkeeping Excel spreadsheet.
 - A plan for a database table (wp_sccv_bookkeeping) to store income and expense data.
Identified next features: year selection, forms for income/expenses, bank data import.
 - Bank Data Import (CSV):
This is a crucial feature for "making it easier for them to input their bank statements."
Action:
Create another sub-menu page for "Import Bank Data."
Develop an HTML form that allows users to upload a CSV file.
Implement PHP code to:
Handle the file upload.
Parse the CSV file (you'll need to know the expected format of their bank statements).
Map CSV columns to your database fields (date, amount, description, etc.).
Insert the parsed data into your wp_sccv_bookkeeping table.
 - Displaying Data (Income/Expenses by Year):
Once data is in the database, you'll need to display it.
Action:
Enhance sccv_bookkeeping_dashboard or create a new sub-menu page to display a table of income and expenses for a selected year.
Use $wpdb->get_results() to retrieve data from your table based on the selected year.

problems that i have come across
- the plugin not showing up in wordpress and then corrupting the WordPress system when it did work. made me redo the entire wordpress and delete a lot of files but its easy to get back up.