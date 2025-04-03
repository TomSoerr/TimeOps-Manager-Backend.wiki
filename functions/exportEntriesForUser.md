[**timeops-manager-backend**](../README.md)

***

# Function: exportEntriesForUser()

> **exportEntriesForUser**(`userId`): `Promise`\<[`ImportData`](../interfaces/ImportData.md)[]\>

Defined in: [src/models/dbModel.ts:236](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/dbModel.ts#L236)

Export all entries for a user in the ImportData format.

This function retrieves all entries for a user, including their associated
tags, and formats them for export.

## Parameters

### userId

`number`

The ID of the user whose entries to export.

## Returns

`Promise`\<[`ImportData`](../interfaces/ImportData.md)[]\>

An array of entries formatted as ImportData.
