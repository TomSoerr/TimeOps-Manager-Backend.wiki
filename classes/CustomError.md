[**timeops-manager-backend**](../README.md)

***

# Class: CustomError

Defined in: [errors/customError.ts:6](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/customError.ts#L6)

Base class for custom errors in the application.

## Extends

- `Error`

## Extended by

- [`InternalError`](InternalError.md)
- [`NotFoundError`](NotFoundError.md)

## Constructors

### new CustomError()

> **new CustomError**(`message`, `statusCode`): `CustomError`

Defined in: [errors/customError.ts:17](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/customError.ts#L17)

Creates a new CustomError.

#### Parameters

##### message

`string`

The error message.

##### statusCode

`number`

The HTTP status code.

#### Returns

`CustomError`

#### Overrides

`Error.constructor`

## Properties

### statusCode

> **statusCode**: `number`

Defined in: [errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/customError.ts#L10)

The HTTP status code associated with the error.
