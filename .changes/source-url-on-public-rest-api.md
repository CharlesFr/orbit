---
type: added
---
`source_url` on public REST API and MCP task responses and writes

- Tasks returned by the public API and MCP include `source_url`, and `POST /tasks`, `PATCH /tasks/{task}`, `POST /tasks/bulk`, `create_task`, `update_task`, and `bulk_update_tasks` accept, validate, and clear (`null`) it
