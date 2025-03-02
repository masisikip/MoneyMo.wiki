## Instructions for Using `connect-db.php` to Establish a Database Connection

### Prerequisites

1. **Ensure you have a `.env` file**:
   - Create a `.env` file in the root directory of your project if it doesn't already exist.
   - Populate the `.env` file with the following environment variables:
     ```
     DB_HOST=your_database_host
     DB_PORT=your_database_port
     DB_USER=your_database_username
     DB_PASS=your_database_password
     DB_NAME=your_database_name
     DB_CHARSET=utf8mb4
     ```

2. **Verify the `connect-db.php` file**:
   - Ensure you have the `connect-db.php` file in the `api/includes` directory.

### Steps to Use `connect-db.php`

1. **Include the `connect-db.php` file in Your Project**:
   - Use `include_once` to include the `connect-db.php` file in your script where you need to establish a database connection.
   - Example:
     ```php
     include_once 'path/to/api/includes/connect-db.php';
     ```

2. **Establish the Database Connection**:
   - The `connect-db.php` file will attempt to establish a connection to the database using the environment variables.

3. **Test the Connection**:
   - Run your script to ensure the connection is established successfully.
   - If there are any issues, the error message will be displayed for debugging.

### Example Usage

Here is an example script that uses the `connect-db.php` file to establish a database connection and perform a simple query.

```php
<?php
include_once 'path/to/public/includes/connect-db.php';

try {
    $stmt = $pdo->query("SELECT * FROM your_table_name");
    while ($row = $stmt->fetch()) {
        print_r($row);
    }
} catch (PDOException $e) {
    echo "Query failed: " . $e->getMessage();
}
?>
```