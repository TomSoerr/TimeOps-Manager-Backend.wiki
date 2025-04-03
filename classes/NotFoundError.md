[**timeops-manager-backend**](../README.md)

***

# Class: NotFoundError

Defined in: [src/errors/notFoundError.ts:7](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/notFoundError.ts#L7)

Represents a "Not Found" error (HTTP 404).

## Extends

- [`CustomError`](CustomError.md)

## Constructors

### new NotFoundError()

> **new NotFoundError**(`message`): `NotFoundError`

Defined in: [src/errors/notFoundError.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/notFoundError.ts#L12)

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

Defined in: [src/errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/customError.ts#L10)

The HTTP status code associated with the error.

#### Inherited from

[`CustomError`](CustomError.md).[`statusCode`](CustomError.md#statuscode)
