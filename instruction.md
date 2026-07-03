You have an Apache-style access log at `/app/access.log`. Parse every line and produce a JSON report at `/app/report.json`.

The report must be a single JSON object with exactly these three keys:

- `total_requests` — integer, the total number of log entries.
- `unique_ips` — integer, the count of distinct client IP addresses.
- `top_path` — string, the request path that appears most often.

Success criteria:

1. `total_requests` equals the number of log lines (6).
2. `unique_ips` equals the number of distinct source IPs (3).
3. `top_path` is the single most-requested path (`/index.html`).
