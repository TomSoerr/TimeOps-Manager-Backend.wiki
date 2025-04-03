[**timeops-manager-backend**](../README.md)

***

# Function: getAnalyticsData()

> **getAnalyticsData**(`userId`, `utcOffset`): `Promise`\<\{ `day`: `Row`[]; `month`: `Row`[]; `tags`: `Row`[]; `week`: `Row`[]; \}\>

Defined in: [src/models/analyticsModel.ts:135](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/models/analyticsModel.ts#L135)

Retrieves analytics data for a user, including daily, weekly, monthly, and tag-based summaries.

## Parameters

### userId

`number`

The ID of the user for whom analytics data is being retrieved.

### utcOffset

`number`

The UTC offset in seconds.

## Returns

`Promise`\<\{ `day`: `Row`[]; `month`: `Row`[]; `tags`: `Row`[]; `week`: `Row`[]; \}\>

An object containing analytics data grouped by day, week, month, and tags.
