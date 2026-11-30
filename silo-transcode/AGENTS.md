# Silo / Transcode

Adds to the root AGENTS.md and to `silo-overview/AGENTS.md`, which holds the counter and cache traps for the trio. Verified metric traps (silo-server build 3163, revision `bc17dc0`, 2026-11-30):

- The page covers every Silo process, not only `MODE=transcode` nodes: a default single server remuxes, transcodes and analyzes media itself.
- `silo_playback_routing_decisions_total` also counts theme music, retries and failovers, so it runs above plays. A rejection has `outcome` `route_capacity_unavailable` or `routing_policy_unsatisfied`; `reason="route_client_unsupported"` marks the ones the app could not use.
- `silo_subprocess_exits_total` covers ffmpeg, ffprobe and plugin processes (`workload="plugin"` is left out); `outcome` is `success`, `error`, `start_error` or `canceled`. Analysis runs outnumber transcodes by thousands.
- `silo_resource_children_sampled{workload="ffmpeg"}` includes analysis runs, not only transcodes. `silo_subprocess_peak_rss_bytes` is a per-run peak; never sum it as live memory.
- `silo_cgroup_*` covers the whole cgroup, child processes included. `streamapp_node_cpu_percent` and `streamapp_node_load1` are host-wide and not used.
- `streamapp_node_gpu_video_busy_percent` exists only while the GPU is in use and counts only this process's own work.
- `streamapp_node_network_*_bps` are bits per second for the whole network namespace, S3 and database traffic included.
- Proxy-node, rejected-route and node-side ffmpeg series had no data when this was built; their label values come from the source (`internal/noderouting`, `internal/processmetrics`).
