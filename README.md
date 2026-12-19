# sonos-exporter

Prometheus exporter for the network health of a Sonos household. It scrapes
the undocumented `/support/review` page that every Sonos player serves on
port 1400 and turns the SonosNet mesh details into metrics: per-interface
traffic counters, WiFi mode and radio state, mesh link quality between
players, STP state, battery levels, and optional ICMP reachability probes.

Point it at one player and it discovers the rest of the household from that
dump. Zone names are used as labels, so a `Kitchen` speaker shows up as
`zone="Kitchen"` instead of a MAC address.

## Running

With the prebuilt image (amd64, arm64, armv7):

```sh
docker run -d --name sonos-exporter -p 9814:9814 \
  --sysctl net.ipv4.ping_group_range="0 65535" \
  ghcr.io/bierchermuesli/sonos-exporter:edge --sonos-ip 192.168.1.50
```

`edge` follows the main branch. Pushing a tag like `v1.0.0` publishes `1.0.0` and `1.0`.

With Docker Compose, built from source:

```sh
SONOS_IP=192.168.1.50 docker compose up -d
```

Directly:

```sh
pip install -r requirements.txt
python sonos_exporter.py --sonos-ip 192.168.1.50
```

Metrics are served on `http://localhost:9814/metrics`, a health check on
`/health`.

| Flag | Default | Meaning |
|---|---|---|
| `--sonos-ip` | required | IP of any player in the household |
| `--interval` | 60 | Scrape interval in seconds |
| `--port` | 9814 | Listen port |
| `--icmp-interval` | 30 | ICMP probe interval in seconds, 0 disables ICMP |
| `--icmp-target` | | Extra IP to ping, repeatable |
| `--log-level` | INFO | Python log level |

## ICMP without root

The exporter prefers unprivileged ICMP datagram sockets and only falls back to
raw sockets when those are unavailable. Unprivileged ICMP needs the kernel to
allow it for the exporter's group:

```sh
sysctl -w net.ipv4.ping_group_range='0 65535'
```

The Compose file sets this sysctl for the container and additionally grants
`NET_RAW` as a fallback. If ping sockets work on your host you can drop the
`cap_add` block. With `--icmp-interval 0` no socket is needed at all and
`sonos_device_up` is derived from the HTTP scrape instead.

## Metrics

All metrics carry a `zone` label. The most useful ones:

| Metric | Labels | Description |
|---|---|---|
| `sonos_device_up` | | 1 if reachable (ICMP when enabled, else HTTP) |
| `sonos_device_info` | serial, versions, ip, mac, ... | Always 1, carries device metadata |
| `sonos_uptime_seconds` | | Seconds since the player booted |
| `sonos_rx_bytes`, `sonos_tx_bytes`, `..._packets`, `..._errors`, `..._dropped` | interface | Interface counters |
| `sonos_wifi_mode` | mode_string | Station, SonosNet satellite, ... |
| `sonos_idle_state`, `sonos_busy_state` | state | Radio idle/busy flags |
| `sonos_operating_channel`, `sonos_ieee_channel`, `sonos_ht_channel`, `sonos_ht_ap_mode` | | Channel details |
| `sonos_ht_satellite_info` | primary_zone | Home theater rear or sub and the soundbar it belongs to |
| `sonos_ht_satellite_attached` | primary_zone | 1 if the satellite is on the soundbar's HT channel, 0 if not; only while the soundbar plays |
| `sonos_rf_chains` | direction | RX/TX chain count |
| `sonos_phy_errors` | | PHY error counter, resets on its own |
| `sonos_noise_floor_dbm`, `sonos_ofdm_ani_level` | | Radio quality, only reported by older Atheros based players |
| `sonos_link_connection` | peer_zone, model, stp, ... | One entry per SonosNet mesh link |
| `sonos_link_quality_from`, `sonos_link_quality_to` | peer_zone, model | Link quality per direction |
| `sonos_bridge_stp_enabled` | | Bridge STP state |
| `sonos_enet_connected`, `sonos_enet_speed_mbps` | port | Ethernet port state |
| `sonos_battery_level_percent`, `sonos_battery_info` | health, temperature, power_source | Portable players only |
| `icmp_loss`, `icmp_latency_ms`, `sonos_icmp_last_success_timestamp` | ip | ICMP probe results |
| `sonos_scrape_success`, `sonos_scrape_duration_seconds`, `sonos_scrape_last_success_timestamp_seconds` | | Exporter health, alert on these first |

## Grafana dashboard

`grafana/sonos-overview-dashboard.json` is a Grafana 12 dashboard (v2 schema)
with reachability, SonosNet topology as a node graph, link quality, radio
state, traffic and inventory. The battery and legacy radio rows render only
when a player actually reports those metrics. Import it via Dashboards, New,
Import, or push it with a tool like gcx. It uses the default datasource.

## Alerts

`alerts/sonos.rules.yaml` holds Prometheus/vmalert rules:

- `SonosExporterScrapeStale`: no successful scrape for 15m.
- `SonosPlayerDown`: a player has been unreachable for 15m. Battery players
  are left out because they sleep.
- `SonosSurroundSatelliteDetached`: while a soundbar plays, a rear or sub is
  not on its HT channel and plays nothing. The Sonos app shows no error for
  this. A power cycle of the soundbar fixes it.

Adjust `job="sonos"` to your scrape job.

## Tests

```sh
python -m unittest discover -s tests -t .
```

The fixtures in `tests/fixtures` are real support dumps with MAC addresses,
IPs and household IDs replaced by documentation ranges.

## License

MIT, see [LICENSE](LICENSE).
