**Development Environment**

* [XAMPP V5.6.15-Apache friend](https://www.apachefriends.org/index.html) (Recommend)
 * PHP 5.6
 * MySQL
 * Apache
* [Laravel 5.1](https://laravel.com/docs/5.1)


**Configurations**

* For XAMPP
 1. Clink the link above and follow the instructions to install XAMPP 5.6.15
 2. Open `XAMPP -> Apache -> Config -> Apache(httpd.conf)`
 3. revise all the `80` to `8081`, revise all the `443` to `4433`, save
 4. Start Apache to check out if it work
 5. Start MySql to check out if it work, if not, revise all the `3306` to `3366` in `my.ini`, if work, skip this step
 6. Check out if both Apache and Mysql work

* For Laravel
 1. Click [here](https://getcomposer.org/download/) and follow the instructions to install Composer
 2. Command `composer` in your terminal to check if Composer is successfully installed
 3. Change dictionary to e.g. `C:\XAMPP\htdocs`
 4. Command `composer create-project laravel/laravel SocialMenta "5.1.*"`
 5. Open `Apache(httpd.conf)`, uncomment `LoadModule rewrite_module modules/mod_rewrite.so`
 6. Still in `Apache(httpd.conf)`, revise `AllowOverride none` to `AllowOverride all`
 7. Check if `http://localhost/socialmenta/public` or `http://localhost:8081/socialmenta/public` work
 8. Check if `http://localhost/socialmenta/public/index.php/home` work
 9. Check if `http://localhost/socialmenta/public/home` work
 10. If and only if 9 does not work, in `public/.htaccess` file, add `RewriteBase /socialmenta/public/` after `RewriteEngine On`

* IDE
 1. Author uses Eclipse, it is up to you to choose your preferred IDE
 2. PHPStorm 10.0 recommended, click [here](https://www.jetbrains.com/phpstorm/) to download
 3. `File | Settings | Build, Execution, Deployment, Debugger`, change port to 8081 
 4. Set interpreter to your `PHP.exe` path