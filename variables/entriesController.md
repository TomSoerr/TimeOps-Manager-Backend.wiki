[**timeops-manager-backend**](../README.md)

***

# Variable: entriesController

> `const` **entriesController**: `object`

Defined in: [src/controllers/entriesController.ts:19](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/entriesController.ts#L19)

Controller for managing entries.

This controller provides endpoints for managing time entries, including
creating, updating, deleting, and retrieving entries.

## Type declaration

### createEntry

> **createEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Create a new entry.

This function validates the request body, checks for overlapping entries,
and creates a new time entry for the authenticated user.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

### deleteAllEntries

> **deleteAllEntries**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Delete all entries for the authenticated user.

This function deletes all time entries for the authenticated user.
It also triggers an SSE event to notify clients of the change.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

### getEntries

> **getEntries**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get entries for the last 3 months.

This function retrieves all time entries for the authenticated user
within the last 3 months. The entries are sorted in descending order
by their start time.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

### updateEntry

> **updateEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Update an entry.

This function validates the request body, checks for overlapping entries,
and updates an existing time entry for the authenticated user.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.
