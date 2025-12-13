# Installation
## Windows 
1. Install composer: https://getcomposer.org/download/
2. Instal mysql: https://dev.mysql.com/downloads/installer/
3. PHP8.2 x64 Non Thread Safe: 
  - Download zip from: [getcomposer.org](https://getcomposer.org/download/)
4. Install [laravel](https://laravel.com/docs/4.2)
```
composer global require laravel/installer
laravel -v
```

## Linux
1. Running SQL
```
mysql -u root -p --socket=/var/run/mysqld/mysqld.sock
```
2. Install [laravel](https://laravel.com/docs/4.2)
```
# start installation
composer global require laravel/installer
# Add the Composer global bin directory to your PATH:
echo 'export PATH="$HOME/.config/composer/vendor/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
laravel -v
```


# Operation
## Creating the Project
