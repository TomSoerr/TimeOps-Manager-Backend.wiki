[**timeops-manager-backend**](../README.md)

***

# Variable: userController

> `const` **userController**: `object`

Defined in: [src/controllers/userController.ts:13](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/userController.ts#L13)

Controller for managing users.

This controller provides endpoints for user-related operations,
such as creating a new user.

## Type declaration

### newUser

> **newUser**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Create a new user.

This function generates a unique API token for the user, creates a new user
in the database, and assigns a default "No Project" tag to the user.

#### Param

The Express request object.

#### Param

The Express response object.

#### Returns

A JSON response containing the created user's ID and API token.
