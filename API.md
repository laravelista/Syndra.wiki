There are two way of working with Syndra. As a facade `Syndra::respond([])` or as a injected dependency `$this->syndra->respond([])`.

## Common responses

#### `respond($data)`

Responds with JSON, status code and headers.

#### `respondWithMessage($message)`

Use this for responding with messages.

#### `respondWithError($message)`

Use this for responding with error messages.

#### `respondOk($message)`

Use this to respond with a message **(200)**.

#### `respondCreated($message)`

Use this when a resource has been created **(201)**.

#### `respondUpdated($message)`

Use this when a resource has been updated **(202)**.

#### `respondNotFound($message)`

Use this when a resource is not found **(404)**.

#### `respondInternalError($message)`

Use this for general server errors **(500)**.

#### `respondValidationError($message)`

Use this when the validation fails **(422)**.

#### `respondForbidden($message)`

Use this when the user does not have permission to do something **(403)**.

#### `respondUnauthorized($message)`

Use this when the user needs to be authorized to do something **(401)**.

## Manipulating the status code

This method can be chained (combined) with other methods. 

```
Syndra::setStatusCode(200)->respond([]);
```

#### `setStatusCode($statusCode)`

## Manipulating headers

This method can be chained (combined) with other methods. 

```
Syndra::setHeaders([])->respond([]);
```

#### `setHeaders($headers)`