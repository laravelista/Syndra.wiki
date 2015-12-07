There are two way of working with Syndra. As a facade `Syndra::respond([])` or as a injected dependency `$this->syndra->respond([])`.

## Common responses

#### `respond(array $data)`

This is useful for `index` and `show` method. Use this when you want to return custom JSON output like the one you get from [Fractal](http://fractal.thephpleague.com/).

#### `respondWithMessage($message='OK')`

Use this for responding with messages. This returns a predefined *message* JSON template which contains the message and the status code. 

**The default status code is *200*.**

Use `setStatusCode($statusCode)->respondWithMessage($message)` to set a custom status code with a message.

#### `respondWithError($message='Error')`

Use this for responding with error messages. This returns a predefined *error* JSON template which contains the message and the status code wrapped in *error*.

**The default status code is *200*.**

Use `setStatusCode($statusCode)->respondWithError($message)` to set a custom status code with a message.

## HTTP Status Codes 2xx

#### `respondOk($message='OK')`

Use this to respond with a message **(200)**.

#### `respondCreated($message='Created')`

Use this when a resource has been created **(201)**.

#### `respondUpdated($message='Updated')`

Use this when a resource has been updated **(202)**.

## HTTP Status Codes 4xx

#### `respondUnauthorized($message='Unauthorized')`

Use this when the user needs to be authorized to do something **(401)**.

#### `respondForbidden($message='Forbidden')`

Use this when the user does not have permission to do something **(403)**.

#### `respondNotFound($message='Not Found')`

Use this when a resource is not found **(404)**.

#### `respondValidationError($message='Validation Error')`

Use this when the validation fails **(422)**.

## HTTP Status Codes 5xx

#### `respondInternalError($message='Internal Error')`

Use this for general server errors **(500)**.

#### `respondNotImplemented($message='Not Implemented')`

Use this for HTTP not implemented errors **(501)**.

## Manipulating the status code

#### `setStatusCode($statusCode)`

This method can be chained (combined) with other methods. 

```
Syndra::setStatusCode(200)->respond([]);
```

## Manipulating headers

#### `setHeaders(array $headers)`

This method can be chained (combined) with other methods. 

```
Syndra::setHeaders([])->respondWithMessage('Hello World!');
```