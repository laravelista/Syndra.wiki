# Documentation

## Usage

So far I have identified three use cases:

- In controllers `app/Http/Controllers/*` for generic JSON responses
- In the exception handler class `app/Exceptions/Handler.php` for model not found errors and etc.
- In the request class `app/Http/Requests/Request.php` for validation errors

Let's start from the end.

### Handling validation errors

The default abstract `Request` class extends `FormRequest` class which has a method called `response`. And what I do here is override that method by placing a `response` method in `Request` abstract class.

Go to: `app/Http/Requests/Request.php` and make it look like this:

```php
<?php namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Syndra;

abstract class Request extends FormRequest {

    /**
     * Get the proper failed validation response for the request (422).
     * This override will always return validation errors in JSON format.
     *
     * @param  array $errors
     * @return \Symfony\Component\HttpFoundation\Response
     */
    public function response(array $errors)
    {
        return Syndra::respondValidationError($errors);
    }
}
```

By replacing the default `response` method we are able to use the Syndra facade to respond with validation error response. *Doesn't this look very clean now :)*

Reference: [Laravel documenation - AJAX requests and validation](http://laravel.com/docs/5.1/validation#quick-ajax-requests-and-validation)

### Handling exceptions and model not found



## API

Coming soon...
