First, pull in the package through Composer.

```js
"require": {
    "laravelista/syndra": "~1.0"
}
```

And then, if using Laravel 5.1, include the service provider within `config/app.php`.

```php
'providers' => [
    ...
    Laravelista\Syndra\SyndraServiceProvider::class
];
```

And if you want you can add a facade alias to this same file at the bottom:

```php
'aliases' => [
    ...
    'Syndra' => Laravelista\Syndra\Facades\Syndra::class
];
```