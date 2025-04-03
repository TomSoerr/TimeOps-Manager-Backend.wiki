[**timeops-manager-backend**](../README.md)

***

# Variable: authMiddleware

> `const` **authMiddleware**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Defined in: [src/middleware/authMiddleware.ts:32](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/middleware/authMiddleware.ts#L32)

Middleware to authenticate users based on the API token.

This middleware checks the `Authorization` header for a valid API token,
retrieves the associated user ID, and attaches it to the `Request` object.
If the token is invalid or missing, it responds with a 401 Unauthorized error.
The `/user` route is excluded from authentication to allow user creation.

## Param

The HTTP request object.

## Param

The HTTP response object.

## Param

The next middleware function.
