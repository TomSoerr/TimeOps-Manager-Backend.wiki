[**timeops-manager-backend**](../README.md)

***

# Variable: sseController

> `const` **sseController**: `object`

Defined in: [src/controllers/sseController.ts:17](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/sseController.ts#L17)

Controller for handling Server-Sent Events (SSE) connections and events.

This controller provides methods to establish SSE connections and trigger events
for specific users. It ensures that active clients are managed efficiently and
disconnected clients are cleaned up.

## Type declaration

### sse

> **sse**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Handles the establishment of an SSE connection for a client.

This method authenticates the client using the provided API token, sets up the SSE headers,
and adds the client's response object to the active clients map. It also handles client
disconnection by removing the response object from the map.

#### Param

The HTTP request object. Assumes `userId` is set by the authentication middleware.

#### Param

The HTTP response object.

### triggerEventForUser()

Triggers an SSE event for a specific user.

This method sends an `event: data-update` message to all active SSE clients
associated with the specified user ID. If no clients are connected for the user,
the method does nothing.

#### Parameters

##### userId

`number`

The ID of the user for whom the event should be triggered.

#### Returns

`void`
