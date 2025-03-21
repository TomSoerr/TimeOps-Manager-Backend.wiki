[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / dbController

# Variable: dbController

> `const` **dbController**: `object`

Defined in: [src/controllers/dbController.ts:8](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/controllers/dbController.ts#L8)

Controller for managing database operations.

## Type declaration

### exportDb

> **exportDb**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Export the database to JSON.

#### Param

The Express request object.

#### Param

The Express response object.

### importDb

> **importDb**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Import CSV or JSON file to the database.

#### Param

The Express request object.

#### Param

The Express response object.

### seedDb

> **seedDb**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Seed the database with sample data.

#### Param

The Express request object.

#### Param

The Express response object.
