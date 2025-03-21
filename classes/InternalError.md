[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / InternalError

# Class: InternalError

Defined in: [src/errors/internalError.ts:3](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/internalError.ts#L3)

## Extends

- [`CustomError`](CustomError.md)

## Constructors

### new InternalError()

> **new InternalError**(`message`): `InternalError`

Defined in: [src/errors/internalError.ts:4](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/internalError.ts#L4)

#### Parameters

##### message

`string`

#### Returns

`InternalError`

#### Overrides

[`CustomError`](CustomError.md).[`constructor`](CustomError.md#constructor)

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

[`CustomError`](CustomError.md).[`captureStackTrace`](CustomError.md#capturestacktrace)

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

[`CustomError`](CustomError.md).[`prepareStackTrace`](CustomError.md#preparestacktrace)

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/@types/node/globals.d.ts:145

#### Inherited from

[`CustomError`](CustomError.md).[`stackTraceLimit`](CustomError.md#stacktracelimit)

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

[`CustomError`](CustomError.md).[`message`](CustomError.md#message)

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`CustomError`](CustomError.md).[`name`](CustomError.md#name)

***

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

[`CustomError`](CustomError.md).[`stack`](CustomError.md#stack)

***

### statusCode

> **statusCode**: `number`

Defined in: [src/errors/customError.ts:2](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L2)

#### Inherited from

[`CustomError`](CustomError.md).[`statusCode`](CustomError.md#statuscode)
