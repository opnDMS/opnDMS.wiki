# Login

The login is implemented in /login.  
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