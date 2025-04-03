[**timeops-manager-backend**](../README.md)

***

# Variable: validateEntry

> `const` **validateEntry**: `ValidationChain`[]

Defined in: [src/middleware/entryValidator.ts:13](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/middleware/entryValidator.ts#L13)

Array of Express Validator middleware to validate the request body
when creating or updating a time entry.

This middleware ensures that the required fields are present, properly formatted,
and meet the application's validation rules. It checks for valid IDs, names,
timestamps, and ensures that `endTimeUtc` is greater than `startTimeUtc`.
