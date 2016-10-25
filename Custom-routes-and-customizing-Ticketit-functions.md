You can replace the default routes file by changing the `routes` path setting from administration panel `settings -> configuration -> initial -> routes` 

Useful if you want to replace any of the default components of Ticketit, as example:

If you want to change the behaviour of a single show, then you propably want to change the `TicketsController@show` method.

1. Make a new controller and make it extends `Kordy\Ticketit\Controllers\TicketsController`
```php
namespace App\Http\Controllers;

class SomeController extends Controller
{
    public function show ($id) 
    {
        //Do custom stuff
    }
}
```
2. copy `vendor/kordy/ticketit/src/routes.php` to anywhere such as `App\Http\ticketit_routes.php`

3. change the `$main_route_path` class to your new custom class:
```php
...
Route::resource($main_route_path, 'App\Http\Controllers\SomeController', [
...
```
4. Go to the ticketit administration panel/menu `settings -> configuration -> Initial -> routes` and set routes to the full path of the `app/Http/ticketit_routes.php` file 

![ticketit routes setting](https://cloud.githubusercontent.com/assets/11343048/19702808/e4597830-9b09-11e6-9290-5ca95d6f8d1f.png)