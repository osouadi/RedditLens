# Gateway Service

## Description

`gateway-svc` (NestJS) is the API entry point behind nginx. It checks who is calling, sends the work to the right service and pushes live job updates to the browser.

- **Authentication:** checks the JWT of signed-in users, or the API key of an organization for the public API (with its own rate limit). Roles are checked with guards.
- **Jobs:** creates, lists, updates and deletes analysis jobs, always filtered by the `org_id` of the caller, and puts new jobs on the `scrape-job` BullMQ queue.
- **Live status:** a Socket.IO gateway puts each user in the room of their organization and relays the `job-events` messages from Redis, so a job's status changes on screen without a reload.
- **Proxy:** forwards auth requests to `auth-svc` and RAG questions to `analysis-svc`.
- **Metrics:** `/metrics` for Prometheus.

## Routes

| Method | Path | What |
| --- | --- | --- |
| `GET` | `/api/health` | health check |
| `POST` | `/api/jobs` | start an analysis (Admin, Analyst) |
| `GET` | `/api/jobs`, `/api/jobs/:id` | list jobs, read one job |
| `PUT` | `/api/jobs/:id` | update a job |
| `DELETE` | `/api/jobs/:id` | delete a job (Admin) |
| `POST` | `/api/jobs/requeue` | put a job back on the queue |
| `GET` | `/api/reports/:id` | read a report |
| `POST` | `/api/rag/query` | ask a question about the comments of a job |
| `GET` | `/metrics` | Prometheus metrics |

The full, generated documentation is at `https://localhost:8080/api/docs` (Swagger).

## Run

The service listens on port `3001` inside the Docker network and reads its secrets from Vault at start.

```bash
docker compose up -d --build gateway-svc
docker compose logs -f gateway-svc
```
