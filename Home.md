| HTTP Method            | Endpoint                      | Description                                                   |
| ---------------------- | ----------------------------- | ------------------------------------------------------------- |
| **Entries Management** |                               |                                                               |
| GET                    | `/api/v1/entries`             | Get entries for last 3 months                                 |
| POST                   | `/api/v1/entries`             | Create a new entry                                            |
| PUT                    | `/api/v1/entries/:id`         | Update an entry                                               |
| DELETE                 | `/api/v1/entries`             | Delete all entries for the user                               |
| **Running Entry**      |                               |                                                               |
| GET                    | `/api/v1/entries/running`     | Get running entry if available                                |
| POST                   | `/api/v1/entries/running`     | Start running entry                                           |
| DELETE                 | `/api/v1/entries/running`     | Delete running entry without completing it                    |
| **Tags Management**    |                               |                                                               |
| GET                    | `/api/v1/tags`                | Get list with all tags                                        |
| POST                   | `/api/v1/tags`                | Create a new tag                                              |
| PUT                    | `/api/v1/tags/:id`            | Update a tag                                                  |
| **Analytics**          |                               |                                                               |
| GET                    | `/api/v1/analytics`           | Get analytics data grouped by day, week, month, and tags      |
| **Database**           |                               |                                                               |
| POST                   | `/api/v1/db`                  | Import CSV file from Toggl or JSON file from Time Ops Manager |
| GET                    | `/api/v1/db`                  | Export database to JSON                                       |
| **User Management**    |                               |                                                               |
| GET                    | `/api/v1/user`                | Create a new user with API token                              |
| **Server-Sent Events** |                               |                                                               |
| GET                    | `/api/v1/events`              | Establish SSE connection for real-time updates                |



# API Documentation for TimeOps Manager Backend

This documentation provides examples for each API endpoint using curl commands, along with details about request parameters and response formats.

## Entries Management

### GET `/api/v1/entries`
Retrieves all time entries for the authenticated user from the last 3 months.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/entries" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Response:**
```json
{
  "message": "Entries fetched successfully",
  "entries": [
    {
      "id": 1,
      "name": "Project Work",
      "startTimeUtc": 1715437200,
      "endTimeUtc": 1715440800,
      "tagId": 1,
      "createdAt": "2025-05-11T15:30:00.000Z",
      "editedAt": "2025-05-11T15:30:00.000Z",
      "userId": 123
    }
  ]
}
```

### POST `/api/v1/entries`
Creates a new time entry for the user.

**Headers:**
- `Authorization`: Bearer token with API key
- `Content-Type`: application/json

**Request Body:**
```json
{
  "name": "Project Work",
  "startTimeUtc": 1715437200,
  "endTimeUtc": 1715440800,
  "tagId": 1
}
```

**Example:**
```bash
curl -X POST "https://your-api-domain.com/api/v1/entries" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Project Work", 
       "startTimeUtc": 1715437200, 
       "endTimeUtc": 1715440800, 
       "tagId": 1
     }'
```

**Response:**
```json
{
  "message": "Entry created"
}
```

**Validation Requirements:**
- `name`: String, 2-20 characters
- `startTimeUtc`: Numeric timestamp
- `endTimeUtc`: Numeric timestamp (must be greater than startTimeUtc)
- `tagId`: Numeric tag identifier

### PUT `/api/v1/entries/:id`
Updates an existing time entry.

**Headers:**
- `Authorization`: Bearer token with API key
- `Content-Type`: application/json

**URL Parameters:**
- `id`: ID of the entry to update

**Request Body:**
```json
{
  "name": "Updated Project Work",
  "startTimeUtc": 1715437200,
  "endTimeUtc": 1715440800,
  "tagId": 1
}
```

**Example:**
```bash
curl -X PUT "https://your-api-domain.com/api/v1/entries/1" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Updated Project Work", 
       "startTimeUtc": 1715437200, 
       "endTimeUtc": 1715440800, 
       "tagId": 1
     }'
```

**Response:**
```json
{
  "message": "Entry updated"
}
```

### DELETE `/api/v1/entries`
Deletes all entries for the authenticated user.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X DELETE "https://your-api-domain.com/api/v1/entries" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Response:**
```json
{
  "message": "Entries deleted successfully"
}
```

## Running Entry

### GET `/api/v1/entries/running`
Retrieves the currently running entry for the user.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/entries/running" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Response (with running entry):**
```json
{
  "message": "Running entry fetched successfully",
  "runningEntry": {
    "userId": 123,
    "name": "Current Work",
    "startTimeUtc": 1715437200,
    "tagId": 1,
    "tag": {
      "id": 1,
      "name": "Project A",
      "color": "blue",
      "userId": 123
    }
  }
}
```

**Response (without running entry):**
```json
{
  "message": "No running entry found",
  "runningEntry": null
}
```

### POST `/api/v1/entries/running`
Starts a new running entry (replacing any existing one).

**Headers:**
- `Authorization`: Bearer token with API key
- `Content-Type`: application/json

**Request Body:**
```json
{
  "name": "Current Work",
  "startTimeUtc": 1715437200,
  "tagId": 1
}
```

**Example:**
```bash
curl -X POST "https://your-api-domain.com/api/v1/entries/running" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Current Work", 
       "startTimeUtc": 1715437200, 
       "tagId": 1
     }'
```

**Response:**
```json
{
  "message": "Running entry started",
  "runningEntry": {
    "userId": 123,
    "name": "Current Work",
    "startTimeUtc": 1715437200,
    "tagId": 1,
    "tag": {
      "id": 1,
      "name": "Project A",
      "color": "blue",
      "userId": 123
    }
  }
}
```

### DELETE `/api/v1/entries/running`
Deletes the currently running entry without completing it.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X DELETE "https://your-api-domain.com/api/v1/entries/running" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Response (with running entry deleted):**
```json
{
  "message": "Running entry deleted successfully",
  "count": 1
}
```

**Response (no running entry found):**
```json
{
  "message": "No running entry found",
  "count": 0
}
```

## Tags Management

### GET `/api/v1/tags`
Retrieves all tags for the authenticated user.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/tags" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
```

**Response:**
```json
{
  "message": "Tags fetched successfully",
  "tags": [
    {
      "id": 1,
      "name": "Project A",
      "color": "blue",
      "userId": 123
    },
    {
      "id": 2,
      "name": "No Project",
      "color": "slate",
      "userId": 123
    }
  ]
}
```

### POST `/api/v1/tags`
Creates a new tag for the authenticated user.

**Headers:**
- `Authorization`: Bearer token with API key
- `Content-Type`: application/json

**Request Body:**
```json
{
  "name": "Project B",
  "color": "red"
}
```

**Example:**
```bash
curl -X POST "https://your-api-domain.com/api/v1/tags" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Project B", 
       "color": "red"
     }'
```

**Response:**
```json
{
  "message": "Tag created successfully",
  "tag": {
    "id": 3,
    "name": "Project B",
    "color": "red",
    "userId": 123
  }
}
```

**Validation Requirements:**
- `name`: String, 2-20 characters
- `color`: One of: "slate", "red", "amber", "lime", "emerald", "cyan", "blue", "violet", "fuchsia" (optional, defaults to "slate")

### PUT `/api/v1/tags/:id`
Updates an existing tag.

**Headers:**
- `Authorization`: Bearer token with API key
- `Content-Type`: application/json

**URL Parameters:**
- `id`: ID of the tag to update

**Request Body:**
```json
{
  "name": "Updated Project B",
  "color": "violet"
}
```

**Example:**
```bash
curl -X PUT "https://your-api-domain.com/api/v1/tags/3" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Updated Project B", 
       "color": "violet"
     }'
```

**Response:**
```json
{
  "message": "Tag updated successfully",
  "tag": {
    "id": 3,
    "name": "Updated Project B",
    "color": "violet",
    "userId": 123
  }
}
```

## Analytics

### GET `/api/v1/analytics`
Retrieves analytics data grouped by day, week, month, and tags.

**Headers:**
- `Authorization`: Bearer token with API key
- `X-UTC-Offset`: UTC offset in seconds (optional, defaults to 0)

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/analytics" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "X-UTC-Offset: 7200"
```

**Response:**
```json
{
  "day": [
    { "label": "Mon", "value": "02:30" },
    { "label": "Tue", "value": "03:15" }
  ],
  "week": [
    { "label": "May. 8", "value": "14:30" },
    { "label": "May. 1", "value": "12:45" }
  ],
  "month": [
    { "label": "May. 2025", "value": "58:20" },
    { "label": "Apr. 2025", "value": "62:10" }
  ],
  "tags": [
    { "label": "Project A", "value": "32:45" },
    { "label": "No Project", "value": "08:15" }
  ]
}
```

## Database

### POST `/api/v1/db`
Imports data from a CSV file (Toggl format) or JSON file (TimeOps Manager format).

**Headers:**
- `Authorization`: Bearer token with API key
- `X-UTC-Offset`: UTC offset in seconds (required for CSV import)

**Form Data:**
- `file`: The file to upload (CSV or JSON)

**Example (CSV import):**
```bash
curl -X POST "https://your-api-domain.com/api/v1/db" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "X-UTC-Offset: 7200" \
     -F "file=@/path/to/toggl_export.csv"
```

**Example (JSON import):**
```bash
curl -X POST "https://your-api-domain.com/api/v1/db" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -F "file=@/path/to/timeops_export.json"
```

**Response:**
```json
{
  "message": "Database import successful",
  "entriesImported": 42
}
```

### GET `/api/v1/db`
Exports all entries for the authenticated user in JSON format.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/db" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -o "timeops-export.json"
```

**Response:**
A JSON file download containing entries in the following format:
```json
[
  {
    "name": "Project Work",
    "startTimeUtc": 1715437200,
    "endTimeUtc": 1715440800,
    "tag": {
      "name": "Project A",
      "color": "blue"
    }
  }
]
```

## User Management

### GET `/api/v1/user`
Creates a new user with an API token.

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/user"
```

**Response:**
```json
{
  "message": "User created successfully",
  "user": {
    "id": 123,
    "apiToken": "8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d8f7d"
  }
}
```

## Server-Sent Events

### GET `/api/v1/events`
Establishes an SSE connection for receiving real-time updates.

**Headers:**
- `Authorization`: Bearer token with API key

**Example:**
```bash
curl -X GET "https://your-api-domain.com/api/v1/events" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     -H "Accept: text/event-stream"
```

**Response:**
An event stream with data updates in the following format:
```
event: data-update
data: {}

```

**Notes:**
- SSE connections are long-lived and will send events when data changes
- Frontend clients should use the EventSource API to connect to this endpoint
- The connection will automatically reconnect if disconnected
- Events are triggered whenever entries or tags are created, updated, or deleted