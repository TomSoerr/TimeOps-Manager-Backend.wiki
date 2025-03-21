[**timeops-manager-backend**](../README.md)

***

# Variable: errorController

> `const` **errorController**: `object`

Defined in: [controllers/errorController.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/controllers/errorController.ts#L10)

Controller for handling errors.

## Type declaration

### handleError

> **handleError**: `ErrorRequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle application errors.

### notFound

> **notFound**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle 404 Not Found errors.
