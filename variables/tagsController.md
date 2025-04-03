[**timeops-manager-backend**](../README.md)

***

# Variable: tagsController

> `const` **tagsController**: `object`

Defined in: [src/controllers/tagsController.ts:18](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/tagsController.ts#L18)

Controller for managing tags.

This controller provides endpoints for managing tags, including
retrieving, creating, and updating tags for the authenticated user.

## Type declaration

### createTag

> **createTag**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Create a new tag for the authenticated user.

This function validates the request body and creates a new tag
for the authenticated user. If validation fails, it returns an error.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

### getTags

> **getTags**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get all tags for the authenticated user.

This function retrieves all tags associated with the authenticated user.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

### updateTag

> **updateTag**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Update an existing tag for the authenticated user.

This function validates the request body and updates an existing tag
for the authenticated user. If the tag does not exist or the user does
not have permission to update it, an error is returned.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.
