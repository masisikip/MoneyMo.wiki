### Authentication Documentation

This documentation explains how to use the authentication functions provided in the `auth.php` file for the MoneyMo application. The following sections will cover the process of setting up, logging in, and verifying user authentication.

#### 1. Login Process
The login process is handled in the `index.php` file located in the `public/login` directory. This script verifies user credentials and generates an authentication token.


#### 2. Authentication Verification
The `authenticate` function in `auth.php` is used to verify the user's authentication status and their privilege level.

##### Usage:
1. **Include the `auth.php` file:**
   ```php
   include_once('public/includes/auth.php');
   ```

2. **Call the `authenticate` function:**
   ```php
   $user = authenticate(1, false);
   if (!$user) {
       // Handle unauthorized access
   } else {
       // Proceed with authorized actions
   }
   ```

##### Parameters:
- `$privilege` (int): The required user privilege level (0 for user level, 1 for admin level).
- `$strict` (bool): If set to `true`, the user must exactly match the privilege. If set to `false`, user can access lower or equal privelege

##### Returns:
- Returns an array of user data if authenticated and authorized.
- Returns `null` if authentication or authorization fails (subject to change).

#### 3. Token Management
Tokens are generated and decrypted using the `encryptToken` and `decryptToken` functions in `token.php`. Ensure these functions are correctly implemented and included.

This guide should help you how to use the authentication functions in your page. For further customization, refer to the specific implementations in `token.php` and `auth.php` files.