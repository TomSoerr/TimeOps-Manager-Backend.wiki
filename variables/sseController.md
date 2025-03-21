[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / sseController

# Variable: sseController

> `const` **sseController**: `object`

Defined in: src/controllers/sseController.ts:12

Controller for managing Server-Sent Events (SSE).

## Type declaration

### sse

> **sse**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

SSE endpoint for establishing a connection.

#### Param

The Express request object.

#### Param

The Express response object.

### triggerEventForUser()

Trigger an event for a specific user.

#### Parameters

##### userId

`number`

The ID of the user to notify.

#### Returns

`void`
