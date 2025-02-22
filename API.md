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
include_once 'path/to/api/includes/connect-db.php';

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

## How to Authenticate:

1. **Include the Script in Your PHP File:**
   Ensure you have included the `authenticate.php` script in the PHP file where you want to use the authentication function.
   ```php
   include_once(__DIR__ . '/path/to/authenticate.php');
   ```

2. **Prepare Custom Headers:**
   Make sure your HTTP request includes custom headers `user_id` and `password`. These headers are required for the authentication process.

3. **Connect to the Database:**
   Ensure you have a valid PDO connection set up in your `connect-db.php` file, which is included in the `authenticate.php` script.

4. **Call the `authenticate` Function:**
   Call the `authenticate` function in your PHP code, passing the required user type as an argument.
   ```php
   authenticate('desired_user_type');
   ```
   Replace `'desired_user_type'` with the specific user type you want to authenticate (e.g., 'admin=1', 'user=0').

5. **Handle Authentication Response:**
   The `authenticate` function will handle the response codes and errors internally. If authentication fails, it will return an appropriate HTTP response code and error message. Ensure your client-side code is prepared to handle these responses.

6. **Example Usage:**
   Here is a complete example of how you might use the `authenticate` function in a PHP file:
   ```php
   <?php
   include_once(__DIR__ . '/path/to/authenticate.php');

   // Assuming the headers and database connection are already set up.
   authenticate('0'); // Replace 'admin' with the required user type

   // Continue with the rest of your code if authentication is successful
   echo "Authenticated successfully!";
   ?>
   ```