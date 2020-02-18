It is too simple to generate demo content using the `\Kordy\Ticketit\Seeds\TicketitTableSeeder` class:

1. Demo agents accounts
2. Demo users accounts
3. Demo categories, statuses, and priorities
4. Demo tickets

Using the artisan command to generate demo with default options:
```shell
php artisan db:seed --class="Kordy\Ticketit\Seeds\TicketitTableSeeder"
```