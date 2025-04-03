[**timeops-manager-backend**](../README.md)

***

# Variable: validateRunningEntry

> `const` **validateRunningEntry**: `ValidationChain`[]

Defined in: [src/middleware/runningEntryValidator.ts:13](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/middleware/runningEntryValidator.ts#L13)

Array of Express Validator middleware to validate the request body
when creating or updating a running entry.

This middleware ensures that the required fields are present, properly formatted,
and meet the application's validation rules. It checks for valid names, timestamps,
and tag IDs.
