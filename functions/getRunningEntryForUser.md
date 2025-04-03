[**timeops-manager-backend**](../README.md)

***

# Function: getRunningEntryForUser()

> **getRunningEntryForUser**(`userId`): `Promise`\<`null` \| \{\}\>

Defined in: [src/models/runningModel.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/runningModel.ts#L12)

Retrieves the currently running entry for a user.

This function fetches the running entry associated with the specified user.
If no running entry exists, it returns `null`.

## Parameters

### userId

`number`

The ID of the user.

## Returns

`Promise`\<`null` \| \{\}\>

The running entry or `null` if there isn't one.
