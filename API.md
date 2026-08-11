# CRUD-servlet API Documentation

This document describes the HTTP API exposed by the CRUD-servlet project.

## Base URL

When deployed to a servlet container (Tomcat, Jetty, etc.), the base path will be the application context. In examples below we use:

    http://localhost:8080/crud-servlet

Adjust the base URL to match your deployment.

## Resources

The primary resource is `items` (generic name). Replace with the actual resource name used by the application if different.

### List items

- Endpoint: `GET /items`
- Description: Returns a list of items.
- Query parameters:
  - `page` (optional) - page number (integer)
  - `size` (optional) - items per page (integer)
  - `q` (optional) - full-text or filter query
- Response: 200 OK

Example response body (application/json):

```json
[
  {
    "id": 1,
    "name": "Item A",
    "description": "Description for Item A",
    "createdAt": "2026-01-01T12:00:00Z"
  },
  {
    "id": 2,
    "name": "Item B",
    "description": "Description for Item B",
    "createdAt": "2026-01-02T08:30:00Z"
  }
]
```

### Get item by id

- Endpoint: `GET /items/{id}`
- Description: Returns a single item identified by `id`.
- Path parameters:
  - `id` (required) - numeric identifier
- Responses:
  - 200 OK - item found
  - 404 Not Found - no item with given id

Example response body:

```json
{
  "id": 1,
  "name": "Item A",
  "description": "Description for Item A",
  "createdAt": "2026-01-01T12:00:00Z"
}
```

### Create item

- Endpoint: `POST /items`
- Description: Creates a new item.
- Request body (application/json):

```json
{
  "name": "New item",
  "description": "A short description"
}
```

- Responses:
  - 201 Created - item created; Location header points to `GET /items/{id}`
  - 400 Bad Request - validation failed

Example success response headers:

    HTTP/1.1 201 Created
    Location: /crud-servlet/items/123

### Update item

- Endpoint: `PUT /items/{id}`
- Description: Replaces/updates the item with the given `id`.
- Path parameters:
  - `id` (required)
- Request body (application/json) — same shape as create:

```json
{
  "name": "Updated name",
  "description": "Updated description"
}
```

- Responses:
  - 200 OK - update succeeded
  - 400 Bad Request - validation failed
  - 404 Not Found - no item with given id

### Delete item

- Endpoint: `DELETE /items/{id}`
- Description: Removes the item identified by `id`.
- Responses:
  - 204 No Content - deletion succeeded
  - 404 Not Found - no item with given id

## Error format

Errors are returned in JSON with a simple structure:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed: name is required"
}
```

## Content types

- Request bodies: `application/json`
- Response bodies: `application/json`

## Authentication & Authorization

If the application requires authentication, configure the servlet container or the application security filter accordingly. This documentation assumes no authentication; if auth is added, update endpoints below with required headers (e.g., `Authorization: Bearer <token>`).

## Running locally

Typical steps to build and run the servlet locally (adjust to your build system):

1. Build the WAR (Maven example):

       mvn clean package

2. Deploy the generated WAR (target/*.war) to a servlet container such as Apache Tomcat (copy to `tomcat/webapps/`).

3. Start Tomcat and visit: `http://localhost:8080/<context>`

If the project uses an embedded server (Jetty/embedded Tomcat), run the `main`/run task or the jar produced by the build.

## Health and readiness

- `GET /health` — returns 200 OK if the app is running
- `GET /metrics` — optional; expose runtime or application metrics if implemented

## Logging & debugging

- Check servlet container logs (catalina.out for Tomcat) for runtime errors.
- Enable debug logging in `log4j` / `java.util.logging` / your logger configuration if needed.

## Contributing updates to this documentation

If you change endpoints, payloads, or error shapes, update this file. Prefer adding examples and response codes.

---

Document created by repository automation.
