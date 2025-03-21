[**timeops-manager-backend**](../README.md)

***

# Class: NotFoundError

Defined in: [errors/notFoundError.ts:7](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/notFoundError.ts#L7)

Represents a "Not Found" error (HTTP 404).

## Extends

- [`CustomError`](CustomError.md)

## Constructors

### new NotFoundError()

> **new NotFoundError**(`message`): `NotFoundError`

Defined in: [errors/notFoundError.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/notFoundError.ts#L12)

Creates a new NotFoundError.

#### Parameters

##### message

`string`

The error message.

#### Returns

`NotFoundError`

#### Overrides

[`CustomError`](CustomError.md).[`constructor`](CustomError.md#constructor)

## Properties

### statusCode

> **statusCode**: `number`

Defined in: [errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/customError.ts#L10)

The HTTP status code associated with the error.

#### Inherited from

[`CustomError`](CustomError.md).[`statusCode`](CustomError.md#statuscode)
