[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / CustomError

# Class: CustomError

Defined in: [src/errors/customError.ts:1](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L1)

## Extends

- `Error`

## Extended by

- [`NotFoundError`](NotFoundError.md)
- [`InternalError`](InternalError.md)

## Constructors

### new CustomError()

> **new CustomError**(`message`, `statusCode`): `CustomError`

Defined in: [src/errors/customError.ts:4](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L4)

#### Parameters

##### message

`string`

##### statusCode

`number`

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

Defined in: [src/errors/customError.ts:2](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/errors/customError.ts#L2)
