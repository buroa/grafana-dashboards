# Silo / Transcode

Silo transcoding: playback routes, ffmpeg runs and failures, and GPU, CPU and memory per server and transcode node.

[grafana.com/grafana/dashboards/26154](https://grafana.com/grafana/dashboards/26154) · import ID `26154`

![Overview](1-overview.png)

## Overview

The heavy work behind playback. The top row shows failed ffmpeg runs, rejected routes, transcodes, GPU, CPU and memory. Below it, playback routes per hour and running ffmpeg processes, then GPU, CPU and memory per node.

Collapsed rows:
- **Routes · executors & rejections:** where remux and transcode work runs, and why routes were refused.
- **ffmpeg · runs by kind, failures, CPU time & peak memory:** what ffmpeg was used for and what it cost.
- **Nodes · network, failed node calls, CPU throttling & OOM kills:** traffic, server-to-node call failures and limits hit.

Note: a node is any Silo process, the server included, because the server also remuxes, transcodes and analyzes media. Route counts include theme music and retries, so they run above plays.

Companion dashboards: **Silo / Overview** and **Silo / Server**.

## Requirements
- Silo with its metrics endpoint scraped by Prometheus (`silo_*`, `streamapp_*`, plus the standard `process_*` and `go_*` collectors). Set `SILO_METRICS_LISTEN` on the server; transcode nodes serve `/metrics` on their HTTP port.
- Prometheus 2.33 or later, for negative offsets. VictoriaMetrics works too.
- A `job` label per Silo service and an `instance` label per process; a single server without transcode nodes works too.

## Collapsed rows

### Routes · executors & rejections

![Routes · executors & rejections](2-routes-executors-and-rejections.png)

### ffmpeg · runs by kind, failures, CPU time & peak memory

![ffmpeg · runs by kind, failures, CPU time & peak memory](3-ffmpeg-runs-by-kind-failures-cpu-time-and-peak-memory.png)

### Nodes · network, failed node calls, CPU throttling & OOM kills

![Nodes · network, failed node calls, CPU throttling & OOM kills](4-nodes-network-failed-node-calls-cpu-throttling-and-oom-kills.png)
