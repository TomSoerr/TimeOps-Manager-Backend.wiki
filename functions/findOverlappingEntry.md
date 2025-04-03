[**timeops-manager-backend**](../README.md)

***

# Function: findOverlappingEntry()

> **findOverlappingEntry**(`userId`, `startTimeUtc`, `endTimeUtc`, `excludeEntryId`?): `Promise`\<`null` \| \{\}\>

Defined in: src/models/entryModel.ts:138

Checks if a proposed time entry overlaps with any existing entries for the user.

## Parameters

### userId

`number`

The ID of the user.

### startTimeUtc

`number`

The start time of the proposed entry.

### endTimeUtc

`number`

The end time of the proposed entry.

### excludeEntryId?

`number`

Optional entry ID to exclude from checking (for updates).

## Returns

`Promise`\<`null` \| \{\}\>

The overlapping entry if found, null otherwise.
