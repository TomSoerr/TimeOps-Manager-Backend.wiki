[**timeops-manager-backend**](../README.md)

***

# Function: updateTagForUser()

> **updateTagForUser**(`userId`, `tagId`, `tagData`): `Promise`\<`null` \| \{\}\>

Defined in: src/models/tagModel.ts:47

Updates an existing tag for the specified user.
Only allows updating tags that belong to the user.

## Parameters

### userId

`number`

The ID of the user updating the tag.

### tagId

`number`

The ID of the tag to update.

### tagData

The updated data for the tag.

#### color?

`Color`

#### name?

`string`

## Returns

`Promise`\<`null` \| \{\}\>

The updated tag or null if the tag doesn't exist or doesn't belong to the user.
