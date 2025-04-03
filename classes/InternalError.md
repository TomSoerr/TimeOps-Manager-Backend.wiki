[**timeops-manager-backend**](../README.md)

***

# Class: InternalError

Defined in: [src/errors/internalError.ts:7](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/internalError.ts#L7)

Represents an internal server error (HTTP 500).

## Extends

- [`CustomError`](CustomError.md)

## Constructors

### new InternalError()

> **new InternalError**(`message`): `InternalError`

Defined in: [src/errors/internalError.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/internalError.ts#L12)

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

Defined in: [src/errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/errors/customError.ts#L10)

The HTTP status code associated with the error.

#### Inherited from

[`CustomError`](CustomError.md).[`statusCode`](CustomError.md#statuscode)
