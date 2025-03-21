[**timeops-manager-backend**](../README.md)

***

# Variable: apiRouter

> `const` **apiRouter**: `Router`

Defined in: [routes/apiRouter.ts:23](https://github.com/TomSoerr/TimeOps-Manager-Backend/blob/c4e774f748d4aa92e561f57baf7a4cc047069c3e/src/routes/apiRouter.ts#L23)

Main API router for the application.
Mounts the following sub-routers:
- entries
- tags
- db
- user
- events

The API router itself is mounted to `/api/v1`
