[**timeops-manager-backend**](../README.md)

***

# Class: InternalError

Defined in: [errors/internalError.ts:7](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/internalError.ts#L7)

Represents an internal server error (HTTP 500).

## Extends

- [`CustomError`](CustomError.md)

## Constructors

### new InternalError()

> **new InternalError**(`message`): `InternalError`

Defined in: [errors/internalError.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/internalError.ts#L12)

Creates a new InternalError.

#### Parameters

##### message

`string`

The error message.

#### Returns

`InternalError`

#### Overrides

[`CustomError`](CustomError.md).[`constructor`](CustomError.md#constructor)

## Properties

### statusCode

> **statusCode**: `number`

Defined in: [errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/errors/customError.ts#L10)

The HTTP status code associated with the error.

#### Inherited from

[`CustomError`](CustomError.md).[`statusCode`](CustomError.md#statuscode)
