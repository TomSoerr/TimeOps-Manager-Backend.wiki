[**timeops-manager-backend**](../../../README.md)

***

# Class: default

Defined in: [src/errors/customError.ts:6](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L6)

Base class for custom errors in the application.

## Extends

- `Error`

## Extended by

- [`default`](../../internalError/classes/default.md)
- [`default`](../../notFoundError/classes/default.md)

## Constructors

### new default()

> **new default**(`message`, `statusCode`): `CustomError`

Defined in: [src/errors/customError.ts:17](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L17)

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

## Methods

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Defined in: node\_modules/@types/node/globals.d.ts:136

Create .stack property on a target object

#### Parameters

##### targetObject

`object`

##### constructorOpt?

`Function`

#### Returns

`void`

#### Inherited from

`Error.captureStackTrace`

## Properties

### prepareStackTrace()?

> `static` `optional` **prepareStackTrace**: (`err`, `stackTraces`) => `any`

Defined in: node\_modules/@types/node/globals.d.ts:143

Optional override for formatting stack traces

#### Parameters

##### err

`Error`

##### stackTraces

`CallSite`[]

#### Returns

`any`

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

`Error.prepareStackTrace`

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/@types/node/globals.d.ts:145

#### Inherited from

`Error.stackTraceLimit`

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

`Error.message`

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.name`

***

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

`Error.stack`

***

### statusCode

> **statusCode**: `number`

Defined in: [src/errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L10)

The HTTP status code associated with the error.
