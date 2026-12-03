---
title: "Collector Configuration"
linkTitle: "Collector Configuration"
weight: 40
type: "docs"
---

Open **Configuration**. The **Event**, **Rigs**, **HEC**, **Observability** and **Delivery & health** tabs share one **Save configuration** button. Settings persist in `/data/config.json`. Use a named Docker volume mounted at `/data` so replacement containers and Watchtower updates reuse them; see [persistent storage](/f1-2025/docker-setup/#verify-persistence).

![v6 Event configuration](../images/v6/config-event.webp)

## General

Under **Event**, set **Event Name** (shown in the collector and Splunk) and **Event ID** (a stable identifier for the event). Keep the ID fixed throughout the event; use a new ID for a new event. **Game** selects the UDP format every rig accepts (**F1 2025** or **F1 2026**). Change it only while every rig is idle and playback is stopped, and set the same UDP format in the game.

Under **Rigs**, add one to four rigs. Give each rig a name and a unique UDP port matching its game settings. Optionally set **Expected source IP (optional)** to accept packets only from that rig's game PC. Standard ports are:

| Rig | UDP port |
| --- | ---: |
| Rig 1 | 20777 |
| Rig 2 | 20778 |
| Rig 3 | 20779 |
| Rig 4 | 20780 |

### Optional rig dash screen

![Rig settings with dash screen and refresh rate controls](../images/v6/config-rigs.webp)

For an ESP32 dash, enter its IPv4 address and UDP port in **Dash screen (optional, IPv4:port)** for the corresponding rig, for example `192.168.1.50:20788` (host names and IPv6 addresses are not supported). Select a **Refresh rate** from **5 to 30 Hz** (default **10 Hz**). That fixed rate drives both the ESP32 dash and the rig's live view on the collector page. Frames stay live while the game is paused, and stop two seconds after game data stops so the board shows **AWAITING DATA**. Leave the address blank when no dash is used. To see what the dash shows, see [ESP32 Dashboard](/esp32/screens/). To install it on a board, see [Set Up a Board](/esp32/setup/).

Save changes before assigning drivers. Settings affecting an assigned rig cannot be changed until its race finishes or is reset. Delivery and health export settings can be changed during a race.

<span id="what-starting-validates"></span>

## Destinations

Enable HEC, Observability, or both. At least one destination must be configured and enabled before assigning a driver. Blank token fields retain saved tokens while the URL's scheme, host and port are unchanged. **Save and test** saves your changes and tests the destination in one step.

### Splunk Enterprise / Cloud

1. Open **HEC** and select **Enable HEC**.
2. Enter the **HEC URL**, such as `https://splunk.example.com:8088`, and token.
3. Select **Save and test** (or **Save configuration**).

The HEC token determines the index; the collector has no index override. Use `http://` only for an endpoint actually serving plain HTTP. For HTTPS, certificate verification is enabled by default. **Allow unverified certificates (private IP addresses only)** supports self-signed endpoints on private IP addresses; host names and public addresses are always verified (point `SSL_CERT_FILE` at a custom CA bundle if needed). Observability always verifies certificates.

Changing a destination URL sends its retained catch-up backlog to the new address with the original event details. Disabling HEC pauses its backlog; it does not discard it.

### Splunk Observability Cloud

![Observability realm and token configuration](../images/v6/config-observability.webp)

Select **Enable Observability**, choose your organization’s realm and enter its token, then select **Save and test** (or **Save configuration**).

### On Splunk Show

Leave the provisioned HEC settings unchanged unless your administrator directs otherwise. Configure your own Observability realm/token if needed. Confirm the installed release using the footer.

### Automation

Both `POST /update_hec` and `POST /api/update_hec` accept the fields `hec_url`, `hec_token`, and `hec_enabled`. Boolean, 0/1 and quoted equivalents such as `"true"` are accepted. Explicit `null` is rejected. Success returns HTTP 200 with `{"message":"HEC configuration updated successfully"}`.

These routes enable the HEC-only unverified-certificate setting. Existing Ansible requests to port 81 work when that port is published. Apply updates before assigning drivers, and restrict configuration API access to the operator/automation network.

## Delivery and health export {#queue-and-health-export}

The **Delivery & health** tab sets **Splunk catch-up storage (MiB)** (default **2048 MiB**) and **Health export** (default every **10 seconds**). Live telemetry is sent from memory. Held-up Splunk batches are kept on disk up to the catch-up limit and sent after new data when Splunk returns; at the storage limit, live catch-up telemetry is dropped (**Delivery · Dropping**), while race results are always kept. Observability drops batches it cannot deliver and does not spool to disk.

Health export continues between races. Disable it here if unwanted; the local health view still works. Optional health samples may be skipped to reserve capacity for race data.

## Playback Mode

Use **Recordings → Playback** to replay a saved race on an idle rig, optionally repeated with **Loop**. See [recording and playback instructions](/f1-2025/managing-collectors/#playback).
