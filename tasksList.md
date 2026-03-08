## 1. Get Tasks List

**Method:** GET  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks`

### Query Parameters

The endpoint accepts the following query parameters:

- **search**  
  (Optional) Search keyword for task title or description.  
  Example: `"survey"`

- **startDate**  
  (Optional) Filter tasks starting from this date (ISO 8601 format).  
  Example: `"2026-02-05T18:00:00.000Z"`

- **endDate**  
  (Optional) Filter tasks ending by this date (ISO 8601 format).  
  Example: `"2026-02-07T18:00:00.000Z"`

- **status**  
  (Optional) Filter by task status. Allowed values: `"PENDING"`, `"COMPLETED"`  
  Example: `"PENDING"`

- **pageLess**  
  (Optional) If `"true"`, disables pagination and returns all results.  
  Example: `"true"`

- **page**  
  (Optional) Page number for paginated results. Default: `1`  
  Example: `2`

- **pageSize**  
  (Optional) Number of tasks per page. Default: `10`  
  Example: `20`

### Example Request

```
GET {{lumen-backend-url}}/api/v1/mobile/tasks?search=survey&status=PENDING&page=1&pageSize=10
```

---

## 2. Get Single Task

**Method:** GET  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks/:uid`

### Path Parameter

- **uid**  
  (Required) Unique identifier of the task.  
  Example: `"abc123xyz"`

---

## 3. Create Task

**Method:** POST  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks/create`

### Request Body Schema

- **assignedToId**  
  (Required) ID of the user to assign the task to.  
  Example: `5`

- **title**  
  (Required) Title of the task.  
  Example: `"Complete Field Survey"`

- **description**  
  (Required) Task description.  
  Example: `"Complete the field survey in assigned territory"`

- **startDate**  
  (Required) Start date in ISO 8601 format.  
  Example: `"2026-02-05T18:00:00.000Z"`

- **endDate**  
  (Required) End date in ISO 8601 format.  
  Example: `"2026-02-07T18:00:00.000Z"`

### Example Payload

```json
{
  "assignedToId": 5,
  "title": "Complete Field Survey",
  "description": "Complete the field survey in assigned territory",
  "startDate": "2026-02-05T18:00:00.000Z",
  "endDate": "2026-02-07T18:00:00.000Z"
}
```

---

## 4. Update Task

**Method:** PUT  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks/update/:uid`

### Path Parameter

- **uid**  
  (Required) Unique identifier of the task to update.

### Request Body

Same as **Create Task**.

---

## 5. Change Task Status

**Method:** PATCH  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks/change-status/:uid`

### Path Parameter

- **uid**  
  (Required) Unique identifier of the task.

### Request Body

- **status**  
  (Required) New status for the task. Allowed values: `"PENDING"`, `"COMPLETED"`  
  Example: `"COMPLETED"`

### Example Payload

```json
{
  "status": "COMPLETED"
}
```

---

## 6. Deactivate Task

**Method:** PATCH  
**URL:** `{{lumen-backend-url}}/api/v1/mobile/tasks/deactivate/:uid`

### Path Parameter

- **uid**  
  (Required) Unique identifier of the task.

---

**Note:**  
All endpoints require Bearer Authentication.  
Dates must be in ISO 8601 format.  
Pagination is enabled by default unless `pageLess=true` is provided.
