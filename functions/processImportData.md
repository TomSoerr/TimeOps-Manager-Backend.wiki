[**timeops-manager-backend**](../README.md)

***

# Function: processImportData()

> **processImportData**(`userId`, `data`): `Promise`\<\{ `entriesCreated`: `number`; `errors`: `null` \| `string`[]; `tagsCreated`: `number`; \}\>

Defined in: [src/models/dbModel.ts:128](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/dbModel.ts#L128)

Process the imported data by creating tags and entries.

This function processes parsed import data, creates tags if they do not
already exist, and creates time entries for the user. It also checks for
overlapping entries and logs errors for any issues encountered.

## Parameters

### userId

`number`

The ID of the user importing the data.

### data

[`ImportData`](../interfaces/ImportData.md)[]

The parsed import data.

## Returns

`Promise`\<\{ `entriesCreated`: `number`; `errors`: `null` \| `string`[]; `tagsCreated`: `number`; \}\>

A summary of the import operation, including counts of created tags and entries, and any errors.
