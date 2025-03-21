[**timeops-manager-backend**](../../../README.md)

***

# Class: default

Defined in: [src/errors/internalError.ts:7](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/internalError.ts#L7)

Represents an internal server error (HTTP 500).

## Extends

- [`default`](../../customError/classes/default.md)

## Constructors

### new default()

> **new default**(`message`): `InternalError`

Defined in: [src/errors/internalError.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/internalError.ts#L12)

Creates a new InternalError.

#### Parameters

##### message

`string`

The error message.

#### Returns

`InternalError`

#### Overrides

[`default`](../../customError/classes/default.md).[`constructor`](../../customError/classes/default.md#constructor)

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

[`default`](../../customError/classes/default.md).[`captureStackTrace`](../../customError/classes/default.md#capturestacktrace)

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

[`default`](../../customError/classes/default.md).[`prepareStackTrace`](../../customError/classes/default.md#preparestacktrace)

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/@types/node/globals.d.ts:145

#### Inherited from

[`default`](../../customError/classes/default.md).[`stackTraceLimit`](../../customError/classes/default.md#stacktracelimit)

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

[`default`](../../customError/classes/default.md).[`message`](../../customError/classes/default.md#message)

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`default`](../../customError/classes/default.md).[`name`](../../customError/classes/default.md#name)

***

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

[`default`](../../customError/classes/default.md).[`stack`](../../customError/classes/default.md#stack)

***

### statusCode

> **statusCode**: `number`

Defined in: [src/errors/customError.ts:10](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L10)

The HTTP status code associated with the error.

#### Inherited from

[`default`](../../customError/classes/default.md).[`statusCode`](../../customError/classes/default.md#statuscode)
