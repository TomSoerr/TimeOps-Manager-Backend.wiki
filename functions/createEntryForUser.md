[**timeops-manager-backend**](../README.md)

***

# Function: createEntryForUser()

> **createEntryForUser**(`userId`, `entryData`): `Promise`\<`boolean`\>

Defined in: src/models/entryModel.ts:39

Creates a new entry for the specified user.

## Parameters

### userId

`number`

The ID of the user creating the entry.

### entryData

The data for the new entry.

#### endTimeUtc

`number`

#### name

`string`

#### startTimeUtc

`number`

#### tagId

`number`

## Returns

`Promise`\<`boolean`\>

A boolean indicating whether the entry overlaps with existing entries.
