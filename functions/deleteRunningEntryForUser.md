[**timeops-manager-backend**](../README.md)

***

# Function: deleteRunningEntryForUser()

> **deleteRunningEntryForUser**(`userId`): `Promise`\<`number`\>

Defined in: [src/models/runningModel.ts:61](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/runningModel.ts#L61)

Deletes the running entry for a user without creating a completed entry.

This function removes the running entry associated with the specified user
from the database. It does not create a completed entry.

## Parameters

### userId

`number`

The ID of the user.

## Returns

`Promise`\<`number`\>

The number of deleted items (0 or 1).
