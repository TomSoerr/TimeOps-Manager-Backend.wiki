[**timeops-manager-backend**](../README.md)

***

# Function: updateEntryForUser()

> **updateEntryForUser**(`userId`, `entryId`, `entryData`): `Promise`\<`boolean`\>

Defined in: src/models/entryModel.ts:79

Updates an existing entry for the specified user.
Only allows updating entries that belong to the user.

## Parameters

### userId

`number`

The ID of the user updating the entry.

### entryId

`number`

The ID of the entry to update.

### entryData

The updated data for the entry.

#### endTimeUtc?

`number`

#### name?

`string`

#### startTimeUtc?

`number`

#### tagId?

`number`

## Returns

`Promise`\<`boolean`\>

A boolean indicating whether the update overlaps with existing entries.
