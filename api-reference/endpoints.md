# API Reference

## GET /tasks

Returns a list of all tasks. Supports optional filtering.

### Query Parameters
| Param    | Type   | Required | Description                          |
|----------|--------|----------|--------------------------------------|
| status   | string | No       | Filter by status: open, in-progress, done, cancelled |
| priority | string | No       | Filter by priority: low, medium, high, critical |

### Response
`json
[
  {
    "id": 1,
    "title": "Set up CI pipeline",
    "status": "done",
    "priority": "high",
    "project_id": 1
  }
]
`

---

## GET /tasks/{id}

Returns a single task by ID.

### Response
`json
{
  "id": 1,
  "title": "Set up CI pipeline",
  "status": "done",
  "priority": "high",
  "project_id": 1
}
`

---

## GET /projects

Returns all projects.

---

## GET /health

Returns API health status.
