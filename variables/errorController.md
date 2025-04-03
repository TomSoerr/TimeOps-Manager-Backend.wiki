[**timeops-manager-backend**](../README.md)

***

# Variable: errorController

> `const` **errorController**: `object`

Defined in: [src/controllers/errorController.ts:14](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/errorController.ts#L14)

Controller for handling errors.

This controller provides middleware for handling 404 Not Found errors
and general application errors. It ensures consistent error responses
and logs errors for debugging purposes.

## Type declaration

### handleError

> **handleError**: `ErrorRequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle application errors.

This middleware catches errors thrown in the application and sends
a JSON response with the error details. If the error is an instance
of `CustomError`, its status code is used; otherwise, a 500 Internal
Server Error is returned. In development mode, the stack trace is
included in the response for debugging purposes.

#### Param

The error object.

#### Param

The Express request object.

#### Param

The Express response object.

#### Param

The next middleware function.

### notFound

> **notFound**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle 404 Not Found errors.

This middleware is triggered when no matching route is found.
It throws a `NotFoundError` to indicate that the requested resource
could not be found.

#### Param

The Express request object.

#### Param

The Express response object.
