[**timeops-manager-backend**](../README.md)

***

# Function: startRunningEntryForUser()

> **startRunningEntryForUser**(`userId`, `entryData`): `Promise`\<`object` & `object`\>

Defined in: [src/models/runningModel.ts:29](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/runningModel.ts#L29)

Starts a new running entry for a user.

This function deletes any existing running entry for the user and creates
a new one with the provided data. The new running entry is associated with
the specified user.

## Parameters

### userId

`number`

The ID of the user.

### entryData

The data for the new running entry.

#### name

`string`

#### startTimeUtc

`number`

#### tagId

`number`

## Returns

`Promise`\<`object` & `object`\>

The created running entry.
