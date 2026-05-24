# 🔒 Restricting access to the banlist (only logged-in users)
***

this feature can now be enabled directly from the admin panel or `.env` configuration

***
***

~~Add the following authentication block at the very top of each file~~

- ~~`templates/detail.php`~~
- ~~`templates/home.php`~~
- ~~`templates/punishments.php`~~
- ~~`templates/search.php`~~
- ~~`templates/stats.php`~~

***

~~Code to insert at the beginning of each file:~~

```php
<?php
session_start();

if (!isset($_SESSION["admin_authenticated"]) || $_SESSION["admin_authenticated"] !== true) {
    header("Location: /admin");
    exit();
}
?>