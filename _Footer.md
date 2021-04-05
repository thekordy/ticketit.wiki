### Admin privileges
Then, in your **Users** table, you have to change the value of 'ticketit_admin' by 1, for your user Admin.


Example for Debian 9.8 / MariaDB 10 :
```
#mysql -u root
> use <DATABASE_NAME>;
>UPDATE users SET ticketit_admin = '1' WHERE id = <ID_USER_ADMIN>;
```