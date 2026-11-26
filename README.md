# LAMP STACK (Lab Guide)

## Introduction

A **LAMP stack** is a combination of open-source software typically installed together to host dynamic websites and web applications written in PHP.

LAMP stands for:

- **L** – Linux (Operating System)
- **A** – Apache (Web Server)
- **M** – MySQL (Database Management System)
- **P** – PHP (Programming Language)

In this guide, you will learn how to set up a LAMP stack on an **Ubuntu 22.04 server**.

## Prerequisites

To complete this tutorial, you will need:

- An Ubuntu 22.04 server.
- A non-root user account with sudo privileges.

---

## Step 1 – Installing Apache and Updating the Firewall

### 1. Update the package manager cache

```bash
sudo apt update
```

### 2. Install Apache

```bash
sudo apt install apache2
```

![Screenshot-1](Screenshot-1.png)

### 3. Allow HTTP traffic through the firewall

```bash
sudo ufw allow in "Apache"
```

---

## Step 2 – Installing MySQL

### 1. Install MySQL

```bash
sudo apt install mysql-server
```

### 2. Connect to MySQL as the root user

```bash
sudo mysql
```

![Screenshot-2](Screenshot-2.png)

### 3. Change the root user's authentication method

For compatibility with some PHP configurations, change the root user's authentication method to `mysql_native_password`.

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

**Note:** Replace `password` with a strong password of your choice.

### 4. Exit the MySQL console

```sql
exit
```

### 5. Run the MySQL security script

```bash
sudo mysql_secure_installation
```

Follow the prompts to configure your MySQL security settings.

---

## Step 3 – Installing PHP

Install PHP and the required Apache and MySQL modules:

```bash
sudo apt install php libapache2-mod-php php-mysql
```

This installs:

- `php` – PHP programming language.
- `libapache2-mod-php` – Enables Apache to process PHP files.
- `php-mysql` – Allows PHP applications to communicate with MySQL databases.

![Screenshot-3](Screenshot-3.png)

## Step 4 – Creating a Virtual Host for Your Website

### 1. Create a directory for your website

Replace `your_domain` with your actual domain name.

```bash
sudo mkdir /var/www/your_domain
```

### 2. Set ownership of the directory

```bash
sudo chown -R $USER:$USER /var/www/your_domain
```

### 3. Create a virtual host configuration file

```bash
sudo nano /etc/apache2/sites-available/your_domain.conf
```

### 4. Add the following configuration

Replace `your_domain` with your actual domain name.

```apache
<VirtualHost *:80>
    ServerName your_domain
    ServerAlias www.your_domain
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/your_domain

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Save and exit the file.

### 5. Enable the virtual host and disable the default site

Enable your website:

```bash
sudo a2ensite your_domain
```

Disable the default Apache website:

```bash
sudo a2dissite 000-default
```

### 6. Test the Apache configuration

```bash
sudo apache2ctl configtest
```

If the configuration is correct, you should see:

```text
Syntax OK
```

### 7. Reload Apache

```bash
sudo systemctl reload apache2
```

![Screenshot-4](Screenshot-4.png)

## Step 5 – Testing PHP Processing on Your Web Server

### 1. Create a test PHP file

```bash
nano /var/www/your_domain/info.php
```

### 2. Add the following PHP code

```php
<?php
phpinfo();
?>
```

Save and exit the file.

### 3. Access the PHP information page

Open your browser and visit:

```text
http://your_domain_or_IP/info.php
```

![Screenshot-5](Screenshot-5.png)

If PHP is working correctly, you should see the PHP configuration information page.

### 4. Remove the test PHP file

For security reasons, remove the file after confirming that PHP is working.

```bash
sudo rm /var/www/your_domain/info.php
```


## Step 6 – Testing Database Connection from PHP (Optional)

### 1. Access the MySQL console

```bash
sudo mysql
```

### 2. Create a database

```sql
CREATE DATABASE example_database;
```

### 3. Create a database user

```sql
CREATE USER 'example_user'@'%' IDENTIFIED BY 
'password';
```

### 4. Grant database permissions

```sql
GRANT ALL ON example_database.* TO 'example_user'@'%';
```

### 5. Exit the MySQL console

```sql
exit
```

### 6. Create a PHP file to test the database connection

```bash
nano /var/www/your_domain/todo_list.php
```

### 7. Add the following PHP script

Replace the username, password, and database name with your own credentials.

```php
<?php
$user = "example_user";
$password = "password";
$database = "example_database";
$table = "todo_list";

try {
    $db = new PDO("mysql:host=localhost;dbname=$database", $user, $password);

    echo "<h2>TODO</h2><ol>";

    foreach ($db->query("SELECT content FROM $table") as $row) {
        echo "<li>" . $row['content'] . "</li>";
    }

    echo "</ol>";

} catch (PDOException $e) {
    print "Error!: " . $e->getMessage() . "<br/>";
    die();
}
?>
```

### 8. Access the PHP script in your browser

```text
http://your_domain_or_IP/todo_list.php
```

![Screenshot-6](Screenshot-6.png)

If the database connection is successful and the required table exists, the script will display the TODO list.

**Note:** The `todo_list` table must exist in `example_database`, and it must contain a `content` column for the script to work.

---

## Conclusion

Congratulations! You have successfully completed the installation and configuration of a **LAMP stack on an Ubuntu 22.04 server**.

You have learned how to:

- Install and configure Apache.
- Install and secure MySQL.
- Install PHP and the required modules.
- Create and configure an Apache virtual host.
- Test PHP processing on your web server.
- Test a PHP connection to a MySQL database.

You are now ready to host dynamic websites and web applications using the LAMP stack
