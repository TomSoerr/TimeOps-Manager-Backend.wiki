[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / entriesController

# Variable: entriesController

> `const` **entriesController**: `object`

Defined in: [src/controllers/entriesController.ts:9](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/controllers/entriesController.ts#L9)

Controller for managing entries.

## Type declaration

### createEntry

> **createEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Create a new entry.

#### Param

The Express request object.

#### Param

The Express response object.

### endRunningEntry

> **endRunningEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

End the currently running entry.

#### Param

The Express request object.

#### Param

The Express response object.

### getEntries

> **getEntries**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get entries for the last 3 months.

#### Param

The Express request object.

#### Param

The Express response object.

### getNfcPage

> **getNfcPage**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Serve the NFC webpage.

#### Param

The Express request object.

#### Param

The Express response object.

### getRunningEntry

> **getRunningEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get the currently running entry, if available.

#### Param

The Express request object.

#### Param

The Express response object.

### startRunningEntry

> **startRunningEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Start a new running entry.

#### Param

The Express request object.

#### Param

The Express response object.

### updateEntry

> **updateEntry**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Update an entry.

#### Param

The Express request object.

#### Param

The Express response object.
