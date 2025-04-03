[**timeops-manager-backend**](../README.md)

***

# Variable: apiRouter

> `const` **apiRouter**: `Router`

Defined in: [src/routes/apiRouter.ts:22](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/baf1311f92234eba80d8b45d5ff2fbf31c5c2d0d/src/routes/apiRouter.ts#L22)

Main API router for the application.

This router serves as the entry point for all API routes. It mounts
sub-routers for different features, such as entries, tags, analytics,
database operations, user management, and Server-Sent Events (SSE).

The API router itself is mounted to `/api/v1`.
