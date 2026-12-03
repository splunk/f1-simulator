---
title: "Monitoring and Troubleshooting"
linkTitle: "Monitoring and Troubleshooting"
weight: 60
type: "docs"
---

Check game reception, race progress and destination delivery separately. An open listener alone does not mean a race is being captured or that Splunk has received it. In **Collector health → Rigs**, check that the packet count increases while the game is sending data.

## Pre-event checklist

- Confirm the expected v6 image/version and a healthy container.
- Confirm **Event**, rig ports and **Listener · On** on every rig.
- Test each saved destination you intend to use.
- Run a complete three-lap race on every rig at normal speed, entering a driver and selecting Ready before the first light.
- Leave the game running through the results screen. Check that the collector saves the correct fastest lap and opens the card for the next driver.
- Verify the race data and driver/event filters in your dashboards.
- Check that **Delivery** shows **Clear** and there are no storage errors.
- If recording is needed, arm it, then download and test a completed file.

## Collector Health

![Collector health overview](../images/v6/health.webp)

**Collector health** refreshes every five seconds and has one row of tabs:

| Tab | What to inspect |
| --- | --- |
| **Overview** | Process uptime, memory, CPU and runtime diagnostics. |
| **Rigs** | Listener state, incoming packet rates, race/filter counters, and recording storage metrics. |
| **HEC** | Delivery attempts, failures, latency, last delivery and errors. |
| **Observability** | Independent metric delivery status, dropped batches and errors. |
| **Delivery** | Splunk's folder and **Advanced diagnostics** (**Catch-up storage**, writer buffer, folder writes, write failures, last write, batches discarded, telemetry dropped at storage limit, and health export status). |

![Delivery & health configuration](../images/v6/queue.webp)

**Filtered** counts data the collector deliberately ignores, such as data received before a driver is ready. It does not measure lost network data. **Health samples skipped** means optional health updates were skipped to preserve space for race data.

Health counters generally reset when the collector or a listener restarts.

### Health data in Splunk

Health export is enabled by default. Configure it and its interval under **Configuration → Delivery & health**. The local health view still works if export is disabled.

## Logs

![Searchable collector activity log](../images/v6/logs.webp)

Open **Logs**, or select a rig status/listener/UDP pill for that rig's history. Filter by rig/destination and severity, or search driver/message text. Use the download icon to export retained entries as JSON.

The latest **1,000 entries** are held in memory for the current run; they reset on restart and are not forwarded to Splunk. Repeated messages can be grouped with a **×N** badge. The red badge tracks unread warnings and errors. Export before restarting when investigating a problem. Container logs are also available with `docker logs -f f1-2025` (substitute your container name).

## Common problems

| Symptom | Action |
| --- | --- |
| **Driver required** or first light missed | Enter the name and select **Ready** before starting. If the lights have passed, use **Abort / reset**, assign the driver and restart the race. |
| **Awaiting result** | Leave the game running through the results screen and wait for the collector to save the result. |
| **Saving result** / storage error | Check free space, volume writability and Delivery health. Let local saving recover; do not force a duplicate heat. |
| Listener failed | Check for another process using the UDP port, correct Configuration → Rigs and save to retry. |
| Delivery retrying | Connection or timeout failure. Check network reachability, URL scheme/port, and destination health/logs. |
| Destination error | Destination rejected the batch (such as an invalid token, 3xx redirect, or HTTP/HTTPS scheme mismatch) or TLS certificate verification failed. Check **Logs** and **Configuration**, or set `SSL_CERT_FILE` for a custom CA bundle. |
| **Delivery · Dropping** | Observability is dropping live metrics during an outage, or Splunk catch-up storage is full (race results are still kept). Restore the destination and wait for catch-up storage to drain below 90%. |
| Status unavailable | Browser cannot confirm the collector's current state. Check the container/network; do not rely on stale card values. |

### Configuration missing after an update

Verify that `f1-v6-data` is mounted at `/data`; creating a replacement without reusing storage starts with fresh settings. See [persistent storage and Watchtower](/f1-2025/docker-setup/#verify-persistence). Do not delete old anonymous volumes before checking whether they contain the missing configuration.

### The collector is not receiving game data {#no-udp-packets}

Confirm F1 25 UDP Telemetry On, Broadcast Off, format 2025, correct collector address and unique rig port. Check Docker UDP publishing, host firewall/cloud security group and any configured source-IP restriction. The public IP pill is not the address to use for a LAN-only collector.

### The game is connected but dashboards are empty {#packets-arrive-but-no-events-are-delivered}

First distinguish reception from capture: select **Ready** before the first starting light. Then check the destination is enabled, **Save and test** succeeds and **Delivery** is clear or catching up. The HEC token selects the index. Check event-name and time-range filters in dashboards.

### Delivery errors while no one is racing

Health updates are sent between races, so delivery errors can appear even when no one is racing. Check the destination settings and network connection; the collector retries Splunk batches and resumes Observability automatically when it recovers.

## Delivery retention and shutdown {#queue-retention-and-shutdown}

Held-up Splunk batches and race results are stored on `/data` and survive container restarts with the volume preserved. New Splunk data is sent first when Splunk returns, followed by held-up batches. Occasionally a retry can result in duplicate data in Splunk. Observability sends live batches from memory and drops them during an outage rather than spooling to disk.

Stop the collector gracefully so it can finish saving data. If storage is unavailable, resolve the problem before forcing it to stop; a forced stop or power loss can lose data that has not yet been saved.

Before terminating a disposable EC2 instance, check that **Delivery** shows **Clear** and export any wanted recordings/logs. A locally saved result or a healthy container is not proof that every held Splunk batch is already in Splunk.
