# Silo / Overview

Silo media server at a glance: status, playback start time, stalls, plays by delivery and streaming throughput.

[grafana.com/grafana/dashboards/26152](https://grafana.com/grafana/dashboards/26152) · import ID `26152`

![Overview](1-overview.png)

## Overview

What watching Silo is like. The top row shows server status, playback start time, stalled share, plays, direct play share and bytes streamed. Below it, start time and stalls per hour, then streaming throughput and plays per hour by delivery.

Collapsed rows:
- **Quality · start time by client, stalls by client & delivery:** which app family starts slowly, and which apps and delivery methods stall.
- **Playback · clients & dropped streams:** plays by app family and streams the server closed on an unresponsive player.

The `client` variable filters start time, stalls and plays, and clicking an app family selects it.

Note: start time, stalls and plays come from what the Silo apps report after playback. Jellyfin-compatible clients do not report them, and Throughput counts original-file streams only.

Companion dashboards: **Silo / Server** and **Silo / Transcode**.

## Requirements
- Silo with its metrics endpoint scraped by Prometheus (`silo_*`, `streamapp_*`, plus the standard `process_*` and `go_*` collectors). Set `SILO_METRICS_LISTEN` on the server; transcode nodes serve `/metrics` on their HTTP port.
- Prometheus 2.33 or later, for negative offsets. VictoriaMetrics works too.
- A `job` label per Silo service; servers and transcode nodes are discovered from `silo_build_info`.

## Collapsed rows

### Quality · start time by client, stalls by client & delivery

![Quality · start time by client, stalls by client & delivery](2-quality-start-time-by-client-stalls-by-client-and-delivery.png)

### Playback · clients & dropped streams

![Playback · clients & dropped streams](3-playback-clients-and-dropped-streams.png)
