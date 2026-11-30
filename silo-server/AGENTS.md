# Silo / Server

Adds to the root AGENTS.md and to `silo-overview/AGENTS.md`, which holds the counter and cache traps for the trio. Verified metric traps (silo-server build 3163, revision `bc17dc0`, 2026-11-30):

- Servers are the jobs that export `silo_queue_sample_available`; transcode nodes do not sample queues.
- `streamapp_apiv2_request_duration_seconds` times sockets and media bodies for as long as they stay open. Averages leave out `connect.*Socket`, `getPlaybackMedia` and `downloadFile`.
- API `status_class` is `2xx` to `5xx`, `hijacked` (WebSocket upgrade), `abandoned` (no response written, client gone) and `aborted` (handler broke the response; counted as a server error).
- `silo_work_attempts_total` counts attempts, not media items; `outcome="unknown"` means no confirmed result and is not success.
- `silo_queue_items` and `silo_queue_oldest_requested_timestamp_seconds` are sampled by every server from the same database: `max` and `min` across replicas, never `sum`. Queued items include delayed retries, so an old item is not always stuck.
- `silo_dependency_operations_total{dependency="s3",operation="HeadObject",outcome="error"}` is mostly existence checks answered 404. Left out of failures.
- `silo_download_storage_bytes` is set by the replica that last ran storage maintenance: `max by (location, state)`, then sum locations.
- `process_cpu_seconds_total` and `process_resident_memory_bytes` cover the Go process only; ffmpeg and plugins are children and show in `silo_cgroup_*`.
