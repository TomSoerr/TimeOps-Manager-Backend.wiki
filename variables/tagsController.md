[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / tagsController

# Variable: tagsController

> `const` **tagsController**: `object`

Defined in: [src/controllers/tagsController.ts:8](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/controllers/tagsController.ts#L8)

Controller for managing tags.

## Type declaration

### createTag

> **createTag**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Create a new tag.

#### Param

The Express request object.

#### Param

The Express response object.

### getTags

> **getTags**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get all tags.

#### Param

The Express request object.

#### Param

The Express response object.

### updateTag

> **updateTag**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Update a tag.

#### Param

The Express request object.

#### Param

The Express response object.
