# 🔒 Restricting access to the banlist (only logged-in users)


***

**Add the following authentication block at the very top of each file**

`templates/detail.php`

`templates/home.php`

`templates/punishments.php`

`templates/search.php`

`templates/stats.php`


***

**Code to insert at the beginning of each file:**

```<?php
session_start();

if (!isset($_SESSION["admin_authenticated"]) || $_SESSION["admin_authenticated"] !== true) {
    header("Location: /admin");
    exit();
}
?>
```