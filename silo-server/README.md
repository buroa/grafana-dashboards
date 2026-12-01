# Silo / Server

The Silo server: API requests and response time, background jobs and queues, dependencies, storage and runtime.

[grafana.com/grafana/dashboards/26153](https://grafana.com/grafana/dashboards/26153) · import ID `26153`

![Overview](1-overview.png)

## Overview

What the Silo server is doing. The top row shows API error share, response time, requests, failed jobs, jobs and queued items. Below it, API requests per hour by outcome with response time, then background jobs per hour with the items waiting in each queue.

Collapsed rows:
- **API · operations, response time by operation, media response time, server & client errors:** busiest and slowest operations, response time of media and download requests, server errors by operation and refusals by reason.
- **Jobs · kinds, duration, failures, queue age & scanned files:** job attempts and duration by kind, failures, the oldest queued item and scanner activity.
- **Dependencies · response time, failures & Postgres pool:** Postgres, Redis, S3, plugin and transcode node calls, plus pool use and wait.
- **Storage · disk usage & prepared downloads:** space per mount and prepared offline downloads.
- **Runtime · CPU, memory & goroutines:** the server process itself.

The `operation` variable filters the API panels, and clicking an operation selects it.

Note: response time leaves out media streams, file downloads and sockets, which stay open by design. Job counts are attempts, not media items.

Companion dashboards: **Silo / Overview** and **Silo / Transcode**.

## Requirements
- Silo with its metrics endpoint scraped by Prometheus (`silo_*`, `streamapp_*`, plus the standard `process_*` and `go_*` collectors). Set `SILO_METRICS_LISTEN` on the server; transcode nodes serve `/metrics` on their HTTP port.
- Prometheus 2.33 or later, for negative offsets. VictoriaMetrics works too.
- A `job` label per Silo service; servers are discovered from `silo_queue_sample_available`.

## Collapsed rows

### API · operations, response time by operation, media response time, server & client errors

![API · operations, response time by operation, media response time, server & client errors](2-api-operations-response-time-by-operation-server-and-client-errors.png)

### Jobs · kinds, duration, failures, queue age & scanned files

![Jobs · kinds, duration, failures, queue age & scanned files](3-jobs-kinds-duration-failures-queue-age-and-scanned-files.png)

### Dependencies · response time, failures & Postgres pool

![Dependencies · response time, failures & Postgres pool](4-dependencies-response-time-failures-and-postgres-pool.png)

### Storage · disk usage & prepared downloads

![Storage · disk usage & prepared downloads](5-storage-disk-usage-and-prepared-downloads.png)

### Runtime · CPU, memory & goroutines

![Runtime · CPU, memory & goroutines](6-runtime-cpu-memory-and-goroutines.png)
