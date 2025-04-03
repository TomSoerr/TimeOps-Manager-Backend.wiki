[**timeops-manager-backend**](../README.md)

***

# Variable: dbController

> `const` **dbController**: `object`

Defined in: [src/controllers/dbController.ts:14](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/dbController.ts#L14)

Controller for managing database operations.

This controller provides endpoints for importing and exporting database data.
It supports importing data from JSON or CSV files and exporting data in JSON format.

## Type declaration

### exportDb

> **exportDb**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Export database entries to a JSON file.

This function retrieves all entries for the authenticated user and exports
them in JSON format. The exported file is sent as a downloadable attachment.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

#### Returns

A JSON file containing the exported entries or an error message.

### importDb

> **importDb**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Import data from a CSV or JSON file into the database.

This function validates the uploaded file, parses its content, and processes
the data to create database entries. It supports both JSON and CSV formats.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

#### Returns

A JSON response indicating the success or failure of the import operation.
