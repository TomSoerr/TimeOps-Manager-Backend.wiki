[**timeops-manager-backend**](../README.md)

***

# Variable: analyticsController

> `const` **analyticsController**: `object`

Defined in: [src/controllers/analyticsController.ts:12](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/controllers/analyticsController.ts#L12)

Controller for managing analytics-related operations.

This controller provides endpoints for retrieving analytics data
such as daily, weekly, and monthly summaries, as well as tag-based summaries.

## Type declaration

### getAnalytics

> **getAnalytics**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Retrieves analytics data for the authenticated user.

This function extracts the UTC offset from the request headers,
validates it, and fetches analytics data for the user. The analytics
data includes summaries of time entries grouped by day, week, month,
and tags.

#### Param

The Express request object. Assumes `userId` is set by the authentication middleware.

#### Param

The Express response object.

#### Returns

A JSON response containing the analytics data or an error message.
