[**timeops-manager-backend**](../README.md)

***

# Function: parseCSV()

> **parseCSV**(`content`, `timezoneOffset`): `Promise`\<`any`[]\>

Defined in: [src/models/dbModel.ts:29](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/dbModel.ts#L29)

Parse CSV content into structured data.

This function reads CSV content, extracts relevant fields, and converts
them into a structured format suitable for database import. It also
calculates UTC timestamps for start and end times based on the provided
timezone offset.

## Parameters

### content

`string`

The CSV content as a string.

### timezoneOffset

`number`

The timezone offset in minutes.

## Returns

`Promise`\<`any`[]\>

A promise that resolves to an array of parsed entries with tag information.
