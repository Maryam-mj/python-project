# API Reference: Create a New Task

## Create Task

### HTTP Method and Endpoint

**POST** `/api/projects/{projectId}/tasks`

### Description

Creates a new task within a specified project. The endpoint requires the user to be authenticated. The task includes a title, optional description, assigned user, due date, and priority level.

---

## Request Parameters

### Path Parameters

| Parameter   | Data Type | Required | Description                                                  |
| ----------- | --------- | -------- | ------------------------------------------------------------ |
| `projectId` | Integer   | Yes      | The unique ID of the project where the task will be created. |

### Request Body Parameters

| Parameter     | Data Type           | Required | Description                                                   |
| ------------- | ------------------- | -------- | ------------------------------------------------------------- |
| `title`       | String              | Yes      | The name or title of the task.                                |
| `description` | String              | No       | Additional information or details about the task.             |
| `assigneeId`  | Integer             | Yes      | The unique ID of the user who will be assigned to the task.   |
| `dueDate`     | String (YYYY-MM-DD) | Yes      | The date by which the task should be completed.               |
| `priority`    | String              | Yes      | The priority of the task. Must be `low`, `medium`, or `high`. |

---

## Request Headers

The following headers are required:

| Header          | Required | Description                                           |
| --------------- | -------- | ----------------------------------------------------- |
| `Authorization` | Yes      | Bearer access token used to authenticate the user.    |
| `Content-Type`  | Yes      | Specifies that the request body is formatted as JSON. |

Example:

```http
Authorization: Bearer <access_token>
Content-Type: application/json
```

---

## Example Request

```http
POST /api/projects/10/tasks
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
```

### Request Body

```json
{
  "title": "Complete project report",
  "description": "Finish the final project documentation and submit it for review.",
  "assigneeId": 25,
  "dueDate": "2026-09-05",
  "priority": "high"
}
```

---

## Response Codes

| HTTP Status Code            | Description                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------ |
| `201 Created`               | The task was successfully created.                                                         |
| `400 Bad Request`           | The request contains missing, invalid, or incorrectly formatted data.                      |
| `401 Unauthorized`          | Authentication is missing or the access token is invalid or expired.                       |
| `403 Forbidden`             | The authenticated user does not have permission to create a task in the specified project. |
| `404 Not Found`             | The specified project or assignee does not exist.                                          |
| `409 Conflict`              | The task cannot be created because it conflicts with an existing resource or project rule. |
| `500 Internal Server Error` | An unexpected error occurred on the server.                                                |

---

## Successful Response

### Status

**201 Created**

### Response Body

```json
{
  "id": 142,
  "projectId": 10,
  "title": "Complete project report",
  "description": "Finish the final project documentation and submit it for review.",
  "assigneeId": 25,
  "dueDate": "2026-09-05",
  "priority": "high",
  "status": "todo",
  "createdAt": "2026-08-24T20:45:00Z"
}
```

### Response Fields

| Field         | Data Type         | Description                                                           |
| ------------- | ----------------- | --------------------------------------------------------------------- |
| `id`          | Integer           | Unique ID assigned to the newly created task.                         |
| `projectId`   | Integer           | ID of the project containing the task.                                |
| `title`       | String            | Title of the task.                                                    |
| `description` | String            | Additional details about the task.                                    |
| `assigneeId`  | Integer           | ID of the user assigned to the task.                                  |
| `dueDate`     | String            | Task deadline in `YYYY-MM-DD` format.                                 |
| `priority`    | String            | Task priority: `low`, `medium`, or `high`.                            |
| `status`      | String            | Initial status of the task. New tasks are created with `todo` status. |
| `createdAt`   | String (ISO 8601) | Date and time when the task was created.                              |

---

## Example Error Response

If required information is missing or invalid, the API may return:

```json
{
  "error": "Invalid request",
  "message": "The priority must be low, medium, or high."
}
```

---

## Summary

This endpoint allows an authenticated user to create a new task within a project. The client must provide the project ID, task title, assignee ID, due date, and priority. The description is optional. A successful request returns the newly created task with its unique ID and other task details.
