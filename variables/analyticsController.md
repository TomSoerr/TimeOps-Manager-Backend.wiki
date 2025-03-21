[**timeops-manager-backend**](../README.md)

***

[timeops-manager-backend](../globals.md) / analyticsController

# Variable: analyticsController

> `const` **analyticsController**: `object`

Defined in: [src/controllers/analyticsController.ts:9](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/main/src/controllers/analyticsController.ts#L9)

Controller for managing analytics.

## Type declaration

### getAnalytics

> **getAnalytics**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get analytics data as JSON.

#### Param

The Express request object.

#### Param

The Express response object.

### getAnalyticsPdf

> **getAnalyticsPdf**: `RequestHandler`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

Get analytics data as a PDF report.

#### Param

The Express request object.

#### Param

The Express response object.
