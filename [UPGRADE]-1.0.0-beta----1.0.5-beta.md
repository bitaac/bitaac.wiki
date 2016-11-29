1: Open `composer.json` and add `"doctrine/dbal": "^2.5"` to require & run `composer update`.

2: Run `php artisan vendor:publish && php artisan migrate --seed`

3: Open config/bitaac/highscore.php and add 

```php
/*
|--------------------------------------------------------------------------
| Player group IDs to ignore. 
|--------------------------------------------------------------------------
|
|
*/

'ignore-group-ids' => [2, 3], 
```