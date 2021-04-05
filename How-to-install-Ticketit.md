Ticketit is an install-able package for Laravel, therefor it has some dependents that are required for Ticketit to work, make sure they are installed and ready for Ticketit. 

**First Make sure you have got all dependents working:**

1. [Laravel 5.1](http://laravel.com/docs/5.1#installation)
2. [Users table](http://laravel.com/docs/5.1/authentication)
3. [LaravelCollective HTML](http://laravelcollective.com/docs/5.1/html#installation)
4. [Laravel email configuration](http://laravel.com/docs/5.1/mail#sending-mail)
5. [Check if App\User exists](https://github.com/thekordy/ticketit/wiki/Make-sure-that-App%5CUser-exists)

**Installing Ticketit using [composer](https://getcomposer.org/doc/00-intro.md):**

1) Run this code via your terminal from the Laravel project root (where composer.json is located)
```shell
	composer require kordy/ticketit
```

2) After installation is finished, you have to add this line to `config/app.php` in Providers section.
```php
	Kordy\Ticketit\TicketitServiceProvider::class,
```

3) Install database tables by running the migrate artisan command 
```php
	php artisan migrate --path=vendor/kordy/ticketit/src/Migrations
```

4) Admin privileges
Then, in your **Users** table, you have to change the value of 'ticketit_admin' by 1, for your user Admin.

Example for Debian 9.8 / MariaDB 10 :
```
#mysql -u root
> use <DATABASE_NAME>;
>UPDATE users SET ticketit_admin = '1' WHERE id = <ID_USER_ADMIN>;
```