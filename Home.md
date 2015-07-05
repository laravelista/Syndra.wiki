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

Since Syndra is designed for APIs the response will always be in JSON format unlike the default behavior of Laravel which returns a redirect or a JSON response based on the request type.

Reference: [Laravel documenation - AJAX requests and validation](http://laravel.com/docs/5.1/validation#quick-ajax-requests-and-validation)

### Handling exceptions and model not found

We have covered validation errors with Syndra, but how about model not found errors or any type of errors your application can receive.

This is easily solved by placing some code in the `app/Exceptions/Handler.php`->`render` method:

```php
public function render($request, Exception $e)
    {
        if ($e instanceof ModelNotFoundException)
        {
            return Syndra::respondNotFound('model_not_found');
        }

        return parent::render($request, $e);
    }
```

You can catch any type of exceptions here and return appropriate responses.

Reference: [Laravel documentation - The render method](http://laravel.com/docs/5.1/errors#render-method)

### Handling *resource* controllers and Auth

**This is where Syndra shines.** Let me show you how a resource controller would use Syndra:

```php
<?php namespace App\Http\Controllers;

use App\Http\Requests;
use Response;
use Laravelista\Syndra\Syndra;

class PostController extends Controller
{
    protected $syndra;

    function __construct(Syndra $syndra)
    {
        $this->syndra = $syndra;
    }

    public function index()
    {
        // ...
        return $this->syndra->respond($data);
    }

    public function store()
    {
        // ...
        return $this->syndra->respondCreated('post_created');
    }

    public function show($id)
    {
        // ...
        return $this->syndra->respond($data);
    }

    public function update($id)
    {
        // ...
        return $this->syndra->respondUpdated('post_updated');
    }

    public function destroy($id)
    {
        // ...
        return $this->syndra->respondOk('post_deleted');
    }
}

```

Also Syndra is very handy when it comes to the `AuthController`:

```php

```

## API

Coming soon...