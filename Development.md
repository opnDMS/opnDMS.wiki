# Login

The login is implemented in /login.  

## Login Check
To check if a user is logged in use the following PHP-Snippet at the top of the File:
```php
<?php 
    session_start();
    if(!isset($_SESSION['login']) || $_SESSION['login'] != true) header("Location: /login");
?>
```
This will check if the user is logged in and if not redirect him to the login page (To the absolute Path `/login`).

> **Note**  
> Please note that the Command `session_start();` MUST be called only once per File.

## Password storage

The Password is stored in the Config File `config.php` in the root directory of the project.  
It is not stored in a variable, but directly in a defined constant, like this:
```php
define("login_password", "<Password>");
```