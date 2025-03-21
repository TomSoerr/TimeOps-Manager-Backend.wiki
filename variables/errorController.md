[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / errorController

# Variable: errorController

> `const` **errorController**: `object`

Defined in: [src/controllers/errorController.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/controllers/errorController.ts#L10)

Controller for handling errors.

## Type declaration

### handleError

> **handleError**: `ErrorRequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle application errors.

### notFound

> **notFound**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Middleware to handle 404 Not Found errors.
