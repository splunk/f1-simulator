---
title: "Control Plane"
linkTitle: "Control Plane"
weight: 65
type: "docs"
---

The **Control Plane** is a lightweight web interface for operating **multiple v6 collectors from a single screen**. Instead of switching browser tabs across separate booth NUCs or Raspberry Pis, an operator signs into one page to monitor every collector's health and manage drivers across all rigs.

![Control plane fleet view showing multiple collectors](../images/control-plane/fleet.webp)

## What it is used for

Use the Control Plane when an event runs **two or more v6 collectors** (for example, multiple booths or separate machines hosting rigs 1–4):

- **Fleet-wide status at a glance:** See whether each collector is **Live** or **Offline**, along with its event name, game format, **HEC**, **Observability**, and **Delivery** pills.
- **Centralized driver management:** Assign **Next driver** and select **Ready**, **Stop playback**, or **Reset rig** on any rig across any connected collector.
- **Jump straight to collector tools:** Select **Open collector** on any bay to open that collector's full UI in a new tab for **Configuration**, **Recordings**, **Collector health**, or **Logs**.

The Control Plane is a remote operator board, not a telemetry proxy — UDP traffic still goes directly from each F1 game PC to its v6 collector, and each collector still delivers directly to Splunk.

## Run the Control Plane

The Control Plane is published as a multi-architecture image (`linux/amd64` and `linux/arm64`) at **`ghcr.io/splunk/f1-2025-control-plane:1.0.0`** (with `:latest` tracking the newest release).

Set a strong `CONTROL_PLANE_PASSWORD` before starting — the container refuses to start without it.

{{< tabs >}}
{{< tab name="Docker Compose" >}}

Create a `docker-compose.yml` file:

```yaml
services:
  control-plane:
    image: ghcr.io/splunk/f1-2025-control-plane:1.0.0
    restart: unless-stopped
    ports:
      - "${CONTROL_PLANE_PORT:-8510}:8510"
    environment:
      CONTROL_PLANE_ADDR: ":8510"
      CONTROL_PLANE_FILE: "/data/collectors.json"
      CONTROL_PLANE_PASSWORD: "${CONTROL_PLANE_PASSWORD:?Set CONTROL_PLANE_PASSWORD in .env or your shell}"
      CONTROL_PLANE_COLLECTORS: "${CONTROL_PLANE_COLLECTORS:-}"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - control-plane-data:/data

volumes:
  control-plane-data:
```

Create a `.env` file alongside `docker-compose.yml` (do not commit `.env` to version control):

```bash
CONTROL_PLANE_PASSWORD="choose-a-strong-access-code"
# Optional: pre-seed collectors on startup (Name=URL, comma-separated)
CONTROL_PLANE_COLLECTORS="Booth 1=http://192.168.1.20:8501,Booth 2=http://192.168.1.21:8501"
```

Start the container:

```bash
docker compose up -d
```

{{< /tab >}}
{{< tab name="Docker Run" >}}

```bash
docker volume create f1-control-plane-data >/dev/null

docker run -d \
  --name f1-control-plane \
  --restart unless-stopped \
  --mount type=volume,source=f1-control-plane-data,target=/data \
  --add-host host.docker.internal:host-gateway \
  -p 8510:8510 \
  -e CONTROL_PLANE_PASSWORD="choose-a-strong-access-code" \
  -e CONTROL_PLANE_COLLECTORS="Booth 1=http://192.168.1.20:8501,Booth 2=http://192.168.1.21:8501" \
  ghcr.io/splunk/f1-2025-control-plane:1.0.0
```

{{< /tab >}}
{{< /tabs >}}

Check that the container is healthy:

```bash
curl --fail http://localhost:8510/healthz
```

### Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `CONTROL_PLANE_PASSWORD` | *(required)* | Shared access code required to sign in to the UI and API. |
| `CONTROL_PLANE_ADDR` | `:8510` | Listen address inside the container. |
| `CONTROL_PLANE_FILE` | `/data/collectors.json` | Persistent JSON file storing registered collectors. |
| `CONTROL_PLANE_COLLECTORS` | *(empty)* | Optional comma-separated list of `Name=URL` entries seeded on startup (duplicates are skipped). |

To reach a v6 collector running on the same Docker host, use `http://host.docker.internal:8501`.

## How to use it

### 1. Sign in

Open `http://localhost:8510` (or the host's LAN IP on port `8510`), enter the **Access code** (`CONTROL_PLANE_PASSWORD`), and select **Sign in**.

![Control plane sign-in screen](../images/control-plane/login.webp)

Sessions expire automatically after 24 hours. Repeated failed sign-in attempts from the same IP are rate-limited (`HTTP 429`).

### 2. Add or remove collectors

- Enter a **Collector name** (letters, numbers, spaces, dots, underscores, or hyphens, up to 40 characters) and its base **Address** (for example `http://192.168.1.20:8501`), then select **Add collector**.
- Collectors are saved in `/data/collectors.json` and persist across container restarts when the `/data` volume is mounted.
- Select **Remove** on a collector to remove it from the Control Plane board only — the collector itself keeps running.

### 3. Operate rigs

Each collector panel displays its live status and all configured rig cards using the same states and controls as the v6 Collector page:

- **Assign a driver:** Enter the attendee's name in **Next driver** and select **Ready** before the starting lights.
- **Monitor a race:** The rig card shows live lap, lap time, speed, gear, and fastest lap. During **Awaiting result**, live driving metrics clear to `—` while **Fastest lap** stays visible until the race completes, then all five cells clear when the card returns to **Awaiting driver**.
- **Stop playback:** Select **Stop playback** on a cyan playback card to stop that rig's replay.
- **Reset a rig:** Select **Reset rig** and confirm in the dialog to abandon an active race or clear a **Stopped** / **Start missed** rig.
- **Open full collector UI:** Select **Open collector** to jump directly to that collector's own page for **Configuration**, **Recordings**, **Collector health**, or **Logs**.

## Network and security notes

- Run the Control Plane on your trusted operator/event LAN (or behind an HTTPS reverse proxy). When served over TLS or behind a proxy sending `X-Forwarded-Proto: https`, session cookies automatically include the `Secure` attribute.
- Collector calls bypass `HTTP_PROXY` / `http_proxy` and do not follow HTTP redirects. Link-local (`169.254.0.0/16`, `fe80::`), multicast, and unspecified (`0.0.0.0`, `::`) addresses are rejected.
- Each collector's `/api/status` is polled directly from the Control Plane container, so the Control Plane host must be able to reach every registered collector's HTTP port (typically `8501` or `81`).
