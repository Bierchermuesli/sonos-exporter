# sonos-exporter

Metrics exporter for the network health of a Sonos household, for
VictoriaMetrics, Prometheus or anything else that scrapes the Prometheus text
format. It reads the undocumented `/support/review` page that every Sonos
player serves on port 1400 and turns it into metrics: per-interface traffic,
WiFi mode and radio state, SonosNet mesh link quality between players, the
home theater link between a soundbar and its rears and sub, STP state,
battery levels, and ICMP reachability.

Point it at one player and it discovers the rest of the household from that
dump. Zone names are used as labels, so a `Kitchen` speaker shows up as
`zone="Kitchen"` instead of a MAC address.

## What it catches

Things it has found in practice:

- **Silent rears or sub.** The soundbar runs its own 5 GHz link to them. When
  a satellite fails to join it, it can stay silent for weeks while the Sonos
  app shows nothing. `sonos_ht_satellite_attached` drops to 0, and the history
  shows the exact minute it happened.
- **Skipping tracks traced to one access point.** The operating channel shows
  which AP each player is on. Switching that AP off moved the player to
  another one and playback was clean again. A soundbar with surrounds can
  end up on 2.4 GHz, because its 5 GHz radio carries the home theater link.
- **Connectivity problems.** Every player is pinged every 30 s, so packet
  loss and latency spikes show up per player, long before a player drops
  out completely. Correlate them with the channel or AP it was on at the
  time.
- **Reboots and long uptimes.** A crash shows up as an uptime reset, and the
  dashboard marks reboots and firmware changes as annotations. A player that
  has run for months without a restart is a good first suspect.
- **Mixed firmware** across the household, from `sonos_device_info`.
- **Mesh and topology:** which players use SonosNet and which use WiFi, link
  quality between them and STP state. Worth a look before wiring a player,
  because a wired player becomes the SonosNet root.
- **Traffic:** how much a coordinator sends when rooms are grouped, PHY error
  bursts, battery health and temperature of portable players.

## Running

With the prebuilt image (amd64, arm64, armv7):

```sh
docker run -d --name sonos-exporter -p 9814:9814 \
  --sysctl net.ipv4.ping_group_range="0 65535" \
  ghcr.io/bierchermuesli/sonos-exporter:edge --sonos-ip 192.168.1.50
```

`edge` follows the main branch. Pushing a tag like `v1.0.0` publishes `1.0.0`
and `1.0`.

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
| `--sonos-ip` | required | IP of a player in the household, repeat for fallbacks |
| `--interval` | 60 | Seconds between `/support/review` scrapes |
| `--port` | 9814 | Listen port |
| `--icmp-interval` | 30 | Seconds between ICMP probes, 0 turns ICMP off |
| `--icmp-target` | | Extra IP to ping, repeatable |
| `--log-level` | INFO | Python log level |

One exporter covers the whole household. A `/support/review` dump takes the
player a few seconds to build, so keep `--interval` at 60 s or more.

### Which player to point it at

Give the exporter a fixed IP (a DHCP reservation) of a player that is always
powered, not a portable one. Every player serves the dump of the whole
household, so any of them works.

If that player does not answer, the exporter tries the next `--sonos-ip`, then
every player it saw in the last successful dump, and uses the first one that
answers. One player being down or rebooting does not stop the metrics.
`sonos_scrape_target_info` shows which player served the last scrape. A
second `--sonos-ip` also covers the case where the exporter restarts while the
first player is down:

```sh
python sonos_exporter.py --sonos-ip 192.168.1.50 --sonos-ip 192.168.1.51
```

There is deliberately no SSDP/multicast discovery. It does not pass Docker's
default bridge network, so it would need host networking, and it does not
cross VLANs, where many people keep their Sonos players. Fixed IPs plus the
fallback work everywhere.

## Scraping

The scrape config is the same for vmagent, single-node VictoriaMetrics
(`-promscrape.config`) and Prometheus (`prometheus.yml`):

```yaml
scrape_configs:
  - job_name: sonos
    scrape_interval: 60s
    static_configs:
      - targets: ["sonos-exporter:9814"]
```

Match `scrape_interval` to `--interval`; scraping more often only returns the
same values.

## ICMP

ICMP probes are on by default: every player found in the dump is pinged
every 30 s, and `sonos_device_up`, `icmp_loss` and `icmp_latency_ms` come from
those probes. If you already probe your network with blackbox_exporter,
ping_exporter or similar, turn it off with `--icmp-interval 0`. No socket or
capability is needed then, and `sonos_device_up` is derived from the HTTP
scrape instead.

The exporter prefers unprivileged ICMP datagram sockets and only falls back to
raw sockets when those are unavailable. Unprivileged ICMP needs the kernel to
allow it for the exporter's group:

```sh
sysctl -w net.ipv4.ping_group_range='0 65535'
```

The Compose file sets this sysctl for the container and also grants `NET_RAW`
as a fallback. If ping sockets work on your host you can drop the `cap_add`
block. Some Docker hosts reject the commonly seen `0 2147483647`; `0 65535`
works.

## Metrics

All metrics carry a `zone` label. The most useful ones:

| Metric | Labels | Description |
|---|---|---|
| `sonos_device_up` | | 1 if reachable (ICMP when enabled, else HTTP) |
| `sonos_device_info` | serial, versions, ip, mac, ... | Always 1, carries device metadata |
| `sonos_uptime_seconds` | | Estimated seconds since boot, see below |
| `sonos_rx_bytes`, `sonos_tx_bytes`, `..._packets`, `..._errors`, `..._dropped` | interface | Interface counters |
| `sonos_wifi_mode` | mode_string | Station, SonosNet satellite, ... |
| `sonos_idle_state`, `sonos_busy_state` | state | Idle/busy flags. IdleState is an undocumented bit field; seen so far: 0 playing, 4 satellite idle, 20 idle, 28 satellite detached from its soundbar |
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
| `sonos_scrape_target_info` | ip | Player that served the last successful scrape |

`sonos_uptime_seconds` is an estimate. It comes from a kernel tick counter in
the radio status, not from a real uptime value. Some players start it at a
large offset after boot (a Beam starts around 17.18 million) and it wraps on
others, so the absolute value can be off by months. It does drop on every
reboot, which makes it reliable for detecting reboots, not for reading uptime.

## Grafana dashboard

`grafana/sonos-overview-dashboard.json` is a Grafana 12 dashboard (v2 schema)
with reachability, SonosNet topology as a node graph, link quality, radio
state, traffic and inventory. The battery and legacy radio rows render only
when a player actually reports those metrics. Import it via Dashboards, New,
Import, or push it with a tool like gcx. It uses the default datasource and
works with both the VictoriaMetrics and the Prometheus datasource.

## Alerts

`alerts/sonos.rules.yaml` is a standard rule file that vmalert and Prometheus
both load:

```sh
vmalert -rule=alerts/sonos.rules.yaml \
  -datasource.url=http://victoriametrics:8428 \
  -notifier.url=http://alertmanager:9093
```

For Prometheus, add it under `rule_files`.

- `SonosExporterScrapeStale`: no successful scrape for 15m.
- `SonosPlayerDown`: a player has been unreachable for 15m. Battery players
  are left out because they sleep.
- `SonosSurroundSatelliteDetached`: a rear or sub has lost its home theater
  link and plays nothing. It fires on either signal, once per satellite: the
  satellite is not on the soundbar's HT channel while it plays, or its
  IdleState is something other than 0 (playing) or 4 (idle, attached), which
  also catches it while nothing plays. A power cycle of the soundbar fixes it.

Adjust `job="sonos"` to your scrape job.

## Compatibility

`/support/review` is undocumented, and Sonos may change or trim it with any
firmware update. Tested with S2 firmware 94.x and 98.x on Beam, Era 100,
Era 100 SL, One SL, Sub Mini and Roam SL. These are all newer MediaTek based
players, so the Atheros-only fields (noise floor, OFDM ANI) are untested on
real hardware.

If your players are missing metrics or the exporter fails on them, please
open an issue with an anonymized dump: `http://<player-ip>:1400/support/review`,
with MAC addresses, IPs and household IDs replaced.

## Tests

```sh
python -m unittest discover -s tests -t .
```

The fixtures in `tests/fixtures` are real support dumps with MAC addresses,
IPs and household IDs replaced by documentation ranges.

## License

MIT, see [LICENSE](LICENSE).
