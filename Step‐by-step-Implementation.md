# Laravel API Setup & Development Guide (Windows)

---

## Prerequisites Installation

### Install Composer
- https://getcomposer.org/download/

### Install MySQL
- https://dev.mysql.com/downloads/installer/

---

## Install PHP 8.2 (x64, Non-Thread Safe)

### Steps
1. Download the ZIP from:
   - https://windows.php.net/download/
2. Unzip to:
   ```text
   C:\php\8.2
```
3. Open PowerShell, navigate to the PHP folder, and copy the production config:
```copy php.ini-production php.ini```
4.Open php.ini and update:
```
extension_dir = "C:\php\8.2\ext"
extension=pdo_mysql
extension=mysqli
```
5. Add PHP to the system PATH:
```
setx PATH "$($env:PATH);C:\php\8.2"
```
### Verify Installation
```
(Get-Command php).Source
php -v
php --ini
php -m | findstr pdo_mysql
composer -v
```




