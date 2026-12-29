# hm2mqtt

Reads Hame energy storage MQTT data, parses it and exposes it as JSON.

<!-- marstek-family:start -->
**🔋 The Marstek ecosystem.** This repo is part of a family of open-source tools for Marstek batteries (B2500, Venus, Jupiter, …):

| Project | What it does |
|---|---|
| **hm2mqtt** (this repo) | Brings your battery into your smart home, turning its raw data into readable sensors and controls (e.g. in Home Assistant) |
| [hame-relay](https://github.com/tomquist/hame-relay) | Connects the official Marstek cloud/app and your local smart home so both work together, forwarding data whichever way your battery is set up |
| [marsrelay](https://github.com/tomquist/marsrelay) | Runs your battery completely offline, with no internet or Marstek cloud, while still sending all its data to your smart home |
| [AstraMeter](https://github.com/tomquist/astrameter) | Tells your battery your live grid usage (read from your existing meter) so it charges and discharges to avoid buying or selling power |
| [hmjs](https://github.com/tomquist/hmjs) | Sets up and configures Marstek batteries and meters over Bluetooth, right from your web browser, with no app or account needed |
| [esphome-b2500](https://github.com/tomquist/esphome-b2500) | Continuously monitors and controls a B2500 over Bluetooth using a small ESP32 board |
| [marsemu](https://github.com/tomquist/marsemu) | Runs the real firmware of Marstek batteries and meters on your computer, so you can try your smart home setup without touching a real device |
<!-- marstek-family:end -->

## Overview

hm2mqtt is a bridge application that connects Hame energy storage devices (like the B2500 series) to Home Assistant (or other home automation systems) through MQTT. It provides real-time monitoring and control of your energy storage system directly from your Home Assistant dashboard.

## Supported Devices

- B2500 series (e.g. Marstek B2500-D, Greensolar, BluePalm, Plenti SOLAR B2500H, Be Cool BC2500B)
  - First generation without timer support
  - Second and third generation with timer support
- Marstek Venus C
- Marstek Venus E
- Marstek Venus A
- Marstek Venus D
- Marstek Venus E Mini (beta)
- Marstek Jupiter C
- Marstek Jupiter E
- Marstek Jupiter Plus
- Marstek CT002 Smart Meter (including the CT002-CN and the TPM2-100CT)
- Marstek CT003 Smart Meter Reader (device types `HME-3`, `HME-5`, `SMR-0` P1, `SMR-1` Infrared, `SMR-2` TIC)
- Marstek HMI micro inverters (MI800, HMI-2000 with 4 PV inputs)

## Prerequisites

- A local MQTT broker (for example the Home Assistant Mosquitto broker): https://www.home-assistant.io/integrations/mqtt/#setting-up-a-broker
- Access to your device details (device type + Bluetooth MAC address) — how to find these is explained in the setup steps below.

## Step-by-step setup

Choose one of the following variants. Install hm2mqtt using your preferred method from the [Installation](#installation) section, then apply the matching setup flow below.

### Variant A: B2500 configured for local MQTT

Use this **only** for B2500 devices when your B2500 should send data directly to your local MQTT broker. If you have any other Marstek device type, follow **Variant B** instead.

**When to use:** Choose this if you want direct local MQTT communication from B2500 to your broker (for local-first integrations), and you accept that direct cloud connectivity is disabled unless you add hame-relay Mode 1.

```mermaid
flowchart TB
    B2500[B2500 device] <-->|MQTT telemetry + commands| Broker[Local MQTT broker]

    Broker -->|device telemetry / responses| HM2MQTT[hm2mqtt]
    HM2MQTT -->|parsed state + HA discovery + command topics| Broker
    HA[Home Assistant] <-->|MQTT integration| Broker

    Broker -->|local telemetry from device| Relay[hame relay Mode 1 optional]
    Relay -->|commands forwarded from cloud/app| Broker
    Cloud[Marstek Cloud] -->|app/cloud commands + control| Relay
    Relay -->|mirrored local status/telemetry| Cloud
```

> **⚠️ Cloud/app impact (read first):** Enabling local MQTT on the B2500 disables direct cloud connectivity for that device. You can restore app/cloud functionality by running hame-relay in Mode 1 (local broker setup). For more background, see [FAQ: When do I need hm2mqtt, hame-relay, or both?](#1-when-do-i-need-hm2mqtt-hame-relay-or-both).
>
> **⚠️ Important if you want to use multiple B2500 simultaneously:** For firmware `226.5` / `108.7`, you **must** use the hm2mqtt MQTT proxy port (default `1890`) to avoid client-ID conflicts. For newer firmware versions, the recommended approach is to configure different MQTT usernames per B2500. See [MQTT Proxy for B2500 Firmware 226.5/108.7 Client ID Conflict](#mqtt-proxy-for-b2500-firmware-22651087-client-id-conflict) for details.

1. **Enable and configure MQTT on the B2500**
   - Option 1: Contact support and ask them to enable MQTT in the app.
   - Option 2: Use the Bluetooth configuration tool in Chrome: https://tomquist.github.io/hmjs/
2. **Point the B2500 to your local broker**
   - Configure host/port (or proxy port `1890` if needed for multiple devices).
3. **Note the correct device ID**
   - Use the MAC shown in the Bluetooth tool (or app device list).
   - This is the value used by hm2mqtt (`deviceId` / `DEVICE_n`).
   - Do **not** use the Wi-Fi MAC.
4. **Configure hm2mqtt**
   - Add your MQTT broker settings.
   - **Home Assistant App:** add a device entry under `devices`:
     ```yaml
     devices:
       - deviceType: "HMA-1"
         deviceId: "001a2b3c4d5e"
     ```
   - **Docker / .env:** add `DEVICE_n` in format `{deviceType}:{bluetoothMac}` (for example `DEVICE_0=HMA-1:001a2b3c4d5e`).
5. **Start hm2mqtt**
   - After startup, Home Assistant should discover the new device via MQTT Discovery.

### Variant B: Other Marstek devices (and B2500 without local MQTT)

Use this for devices that stay on cloud MQTT (Venus/Jupiter/Jupiter Plus/MI800/CT002), or for B2500 when you do not switch it to local MQTT.

**When to use:** Choose this if your device remains cloud-configured, or if you want to keep the standard cloud setup and bridge data into your local broker via hame-relay.

```mermaid
flowchart TB
    Device[Marstek device in cloud mode] <-->|device MQTT| CloudMQTT[Marstek Cloud MQTT]

    CloudMQTT -->|cloud telemetry + command state| Relay[hame relay]
    Relay -->|mirrored local status/telemetry| CloudMQTT

    Broker[Local MQTT broker] -->|local commands + local state topics| Relay
    Relay -->|commands forwarded from cloud/app| Broker

    Broker -->|device telemetry / responses| HM2MQTT[hm2mqtt]
    HM2MQTT -->|parsed state + HA discovery + command topics| Broker
    HA[Home Assistant] <-->|MQTT integration| Broker
```

1. **Install and configure hame-relay**
   - Follow the hame-relay README: https://github.com/tomquist/hame-relay
   - Enter your account credentials in hame-relay config.
   - Use a separate Marstek account (recommended):
     - Share your devices to that account.
     - Use that account in hame-relay.
     - This avoids logging your primary app account out of the mobile app session.
   - For B2500 in this variant, configure hame-relay inverse forwarding with the 24-character **cloud device ID** in `inverse_forwarding_device_ids` (from hame-relay startup/device output). In hm2mqtt, continue using the **Bluetooth MAC** as `deviceId` (see step 3 above). See hame-relay docs: https://github.com/tomquist/hame-relay#optional-settings

2. **Start hame-relay and check startup output**
   - hame-relay loads your account device list on startup.
   - From the startup logs/output, note:
     - `deviceType`
     - Bluetooth MAC address (used as hm2mqtt `deviceId`)
3. **Configure hm2mqtt**
   - Use `deviceType` + Bluetooth MAC from hame-relay output.
   - **Home Assistant App:** add entries under `devices`:
     ```yaml
     devices:
       - deviceType: "HMG-50"
         deviceId: "001a2b3c4d5e"
     ```
   - **Docker / .env:** add `DEVICE_n={deviceType}:{bluetoothMac}`.
4. **Start hm2mqtt**
   - Home Assistant should discover the devices once data is available on your local broker.

## Installation

### As a Home Assistant App (Recommended)

The easiest way to use hm2mqtt is as a Home Assistant App:

1. Add this repository URL to your Home Assistant App store:
   
   [![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftomquist%2Fhm2mqtt)
2. Install the "hm2mqtt" App
3. Configure your devices in the App configuration
4. Start the App

### Using Docker

#### Pre-built Docker Image

You can run hm2mqtt using the pre-built Docker image from the GitHub package registry:

```bash
docker run -d --name hm2mqtt \
  -e MQTT_BROKER_URL=mqtt://your-broker:1883 \
  -e MQTT_USERNAME=your-username \
  -e MQTT_PASSWORD=your-password \
  -e POLL_CELL_DATA=false \
  -e POLL_EXTRA_BATTERY_DATA=false \
  -e POLL_CALIBRATION_DATA=false \
  -e DEVICE_0=HMA-1:your-device-mac \
  --restart=unless-stopped \
  ghcr.io/tomquist/hm2mqtt:latest
```
**your-device-mac** has to be formatted like this: 001a2b3c4d5e  (no colon and all lowercase). It's the one mentioned before!

Configure multiple devices by adding more environment variables:

```bash
# Example with multiple B2500 devices (requires MQTT proxy):
docker run -d --name hm2mqtt \
  -e MQTT_BROKER_URL=mqtt://your-broker:1883 \
  -e MQTT_PROXY_ENABLED=true \
  -e MQTT_PROXY_PORT=1890 \
  -e DEVICE_0=HMA-1:001a2b3c4d5e \
  -e DEVICE_1=HMA-1:001a2b3c4d5f \
  -p 1890:1890 \
  --restart=unless-stopped \
  ghcr.io/tomquist/hm2mqtt:latest
```

The Docker image is automatically built and published to the GitHub package registry with each release.

### Using Docker Compose

A docker-compose example for multiple B2500 devices:

```yaml
version: '3.7'

services:
  hm2mqtt:
    container_name: hm2mqtt
    image: ghcr.io/tomquist/hm2mqtt:latest
    restart: unless-stopped
    ports:
      - "1890:1890"  # Expose proxy port for B2500 devices
    environment:
      - MQTT_BROKER_URL=mqtt://x.x.x.x:1883
      - MQTT_USERNAME=''
      - MQTT_PASSWORD=''
      - MQTT_PROXY_ENABLED=true  # Enable proxy for multiple B2500s
      - MQTT_PROXY_PORT=1890
      - POLL_CELL_DATA=true
      - POLL_EXTRA_BATTERY_DATA=true
      - POLL_CALIBRATION_DATA=true
      - DEVICE_0=HMA-1:0019aa0d4dcb  # First B2500 device
      - DEVICE_1=HMA-1:0019aa0d4dcc  # Second B2500 device
```

For a single B2500 device, you can omit the proxy configuration:

```yaml
version: '3.7'

services:
  hm2mqtt:
    container_name: hm2mqtt
    image: ghcr.io/tomquist/hm2mqtt:latest
    restart: unless-stopped
    environment:
      - MQTT_BROKER_URL=mqtt://x.x.x.x:1883
      - MQTT_USERNAME=''
      - MQTT_PASSWORD=''
      - POLL_CELL_DATA=true
      - POLL_EXTRA_BATTERY_DATA=true
      - POLL_CALIBRATION_DATA=true
      - DEVICE_0=HMA-1:0019aa0d4dcb  # 12-character MAC address
```

### Manual Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/tomquist/hm2mqtt.git
   cd hm2mqtt
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Build the application:
   ```bash
   npm run build
   ```

4. Create a `.env` file with your configuration:
   ```
   MQTT_BROKER_URL=mqtt://your-broker:1883
   MQTT_USERNAME=your-username
   MQTT_PASSWORD=your-password
   MQTT_POLLING_INTERVAL=60
   MQTT_RESPONSE_TIMEOUT=30
   POLL_CELL_DATA=false
   POLL_EXTRA_BATTERY_DATA=false
   POLL_CALIBRATION_DATA=false
   DEVICE_0=HMA-1:001a2b3c4d5e  # 12-character MAC address
   ```

5. Run the application:
   ```bash
   node dist/index.js
   ```

## Configuration

### Environment Variables

| Variable | Description | Default                 |
|----------|-------------|-------------------------|
| `MQTT_BROKER_URL` | MQTT broker URL | `mqtt://localhost:1883` |
| `MQTT_CLIENT_ID` | MQTT client ID | `hm2mqtt-{random}`      |
| `MQTT_TOPIC_PREFIX` | Base MQTT topic prefix for published data | `hm2mqtt` |
| `AUTODISCOVERY_TOPIC_PREFIX` | Base MQTT topic prefix for Home Assistant auto discovery topics | `homeassistant` |
| `MQTT_USERNAME` | MQTT username | -                       |
| `MQTT_PASSWORD` | MQTT password | -                       |
| `MQTT_POLLING_INTERVAL` | Interval between device polls in seconds | `60`                 |
| `MQTT_RESPONSE_TIMEOUT` | Timeout for device responses in seconds | `15`                 |
| `POLL_CELL_DATA` | Enable cell-level battery data: individual cell voltages and temperatures, plus detailed per-pack BMS data on the Venus A and Venus D. B2500, Greensolar, Venus and Jupiter | false |
| `POLL_EXTRA_BATTERY_DATA` | Enable extra battery data reporting (B2500 and Greensolar storage only) | false |
| `POLL_CALIBRATION_DATA` | Enable calibration data reporting (B2500 and Greensolar storage only) | false |
| `CELL_BALANCING_DIAGNOSTICS` | Enable the cell balancing diagnostics (B2500, Greensolar and Venus; requires `POLL_CELL_DATA`) | false |
| `COMMUNICATION_DIAGNOSTICS` | Enable read-only device communication diagnostics | false |
| `HM2MQTT_DATA_DIR` | Directory for data that must survive a restart: the cell balancing charge-cycle history, and settings a device does not report back, such as the Venus C/E maximum charging power | `/data` |
| `DEVICE_n` | Device configuration in format `{type}:{mac}` | -                       |
| `MQTT_ALLOWED_CONSECUTIVE_TIMEOUTS` | Number of consecutive timeouts before a device is marked offline | `3` |
| `MQTT_PROXY_ENABLED` | Enable MQTT proxy server for B2500 client ID conflict resolution | `false` |
| `MQTT_PROXY_PORT` | Port for the MQTT proxy server | `1890` |

### Communication Diagnostics

Set `COMMUNICATION_DIAGNOSTICS=true` or enable
`enableCommunicationDiagnostics` in the Home Assistant add-on
to expose read-only communication diagnostics for configured devices.

The following diagnostic entities are available:

- **Communication Timeouts:** total response timeout events.
- **Consecutive Timeouts:** timeout events since the last device message.
- **Received Device Messages:** number of received device messages.
- **Last Device Message:** timestamp of the most recent device message.
- **Last Communication Timeout:** timestamp of the most recent timeout.

The entities are disabled by default in Home Assistant and can be
enabled individually in the device's entity settings.

Statistics are reset when hm2mqtt restarts. The diagnostic entities
remain available during device communication failures as long as
hm2mqtt is connected to the MQTT broker.

These diagnostics do not change device polling or control behaviour.
Received message counts are not a measure of successful requests:
unsolicited messages and duplicate messages may also be counted.

Disabling the option removes the retained diagnostic discovery
configurations and state for the currently configured devices.

### App Configuration

```yaml
pollingInterval: 60  # Interval between device polls in seconds
responseTimeout: 30  # Timeout for device responses in seconds
enableCommunicationDiagnostics: false  # Optional communication diagnostics
allowedConsecutiveTimeouts: 3  # Number of consecutive timeouts before a device is marked offline
topicPrefix: hm2mqtt  # Base MQTT topic prefix for published data
autodiscoveryTopicPrefix: homeassistant  # Base MQTT topic prefix for HA auto discovery
devices:
  - deviceType: "HMA-1"
    deviceId: "your-device-mac"
```

The device id is the MAC address of the device in lowercase, without colons.

**Important Note for B2500 Devices:**
- Use the MAC address shown in the Marstek/PowerZero app's device list or in the Bluetooth configuration tool
- **Important:** Do not use the WiFi interface MAC address - it must be the one shown in the app or Bluetooth tool

### MQTT Proxy for B2500 Firmware 226.5/108.7 Client ID Conflict

**🔧 Recommended for Multiple B2500 Devices**

If you run multiple B2500 devices on firmware 226.5/108.7, you **must** use the MQTT proxy to avoid client ID conflicts. In that firmware version, all B2500 devices try to connect with the same client ID (`mst_`). For newer firmware versions, use different MQTT usernames per battery (proxy remains optional).

#### How It Works

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   B2500 #1  │    │   B2500 #2  │    │   B2500 #3  │
│ Client: mst_│    │ Client: mst_│    │ Client: mst_│
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘
       │                  │                  │
       │ Port 1890        │ Port 1890        │ Port 1890
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
                   ┌──────▼──────┐
                   │ MQTT Proxy  │
                   │ Auto-resolve│
                   │ Client IDs: │
                   │ mst_123_abc │
                   │ mst_456_def │
                   │ mst_789_ghi │
                   └──────┬──────┘
                          │ Port 1883
                          │
                   ┌──────▼──────┐
                   │ Main MQTT   │
                   │ Broker      │
                   │ (Mosquitto) │
                   └─────────────┘
```

#### Quick Setup

**Step 1: Enable the proxy in hm2mqtt**
```bash
# Enable the MQTT proxy
MQTT_PROXY_ENABLED=true
MQTT_PROXY_PORT=1890  # Port for B2500 devices to connect to
```

**Step 2: Configure your B2500 devices**
- **Before (problematic):** B2500 devices connect to `your-server:1883`
- **After (working):** B2500 devices connect to `your-server:1890`

#### Environment Variables

```bash
# Main application connects to your MQTT broker
MQTT_BROKER_URL=mqtt://your-broker:1883

# Enable proxy for B2500 devices
MQTT_PROXY_ENABLED=true
MQTT_PROXY_PORT=1890

# Your devices
DEVICE_0=HMA-1:device1mac
DEVICE_1=HMA-1:device2mac
DEVICE_2=HMB-1:device3mac
```

#### Home Assistant App Configuration

```yaml
mqttProxyEnabled: true
topicPrefix: hm2mqtt
autodiscoveryTopicPrefix: homeassistant
devices:
  - deviceType: "HMA-1"
    deviceId: "device1-mac"
  - deviceType: "HMA-1" 
    deviceId: "device2-mac"
  - deviceType: "HMB-1"
    deviceId: "device3-mac"
```

#### Docker Example with Proxy

```yaml
version: '3.7'

services:
  hm2mqtt:
    container_name: hm2mqtt
    image: ghcr.io/tomquist/hm2mqtt:latest
    restart: unless-stopped
    ports:
      - "1890:1890"  # Expose proxy port for B2500 devices
    environment:
      - MQTT_BROKER_URL=mqtt://your-broker:1883
      - MQTT_PROXY_ENABLED=true
      - MQTT_PROXY_PORT=1890
      - DEVICE_0=HMA-1:001a2b3c4d5e
      - DEVICE_1=HMA-1:001a2b3c4d5f
      - DEVICE_2=HMB-1:001a2b3c4d60
```

> **📖 Background**: This issue was first reported in [GitHub Issue #41](https://github.com/tomquist/hm2mqtt/issues/41) where users experienced problems with multiple B2500 devices after firmware update 226.5.

### Cell Balancing Diagnostics (experimental)

**Experimental.** Which sensors exist, and the thresholds behind them, may still change
between releases, so an entity you build a dashboard or automation on could be renamed or
dropped. Feedback on whether the numbers match what your pack actually does is welcome.

B2500, Greensolar storage and Venus. Set `CELL_BALANCING_DIAGNOSTICS=true` and
`POLL_CELL_DATA=true` (add-on: *Enable Cell Balancing Diagnostics* and *Enable Cell Data*).
Without the second one there are no cell readings to work from, so no entities are created
and the log says why. On B2500 and Greensolar, also set `POLL_EXTRA_BATTERY_DATA=true`
(*Enable Extra Battery Data*): that poll carries the pack current, and without it *Rested
Cell Spread* never latches. B2500 V1 does not report a pack current at all.

*Cell Voltage Difference* collapses from tens of millivolts to one or two overnight after a
full charge, which looks like the pack balancing itself. Usually it isn't: at 100% with
nothing to export the unit runs off its own battery, and the whole stack slides off the steep
top of the lithium-iron curve onto the flat middle, where the same imbalance shows a smaller
gap.

| Entity | Meaning |
|---|---|
| *Cell Spread* | Highest cell minus lowest |
| *Cell Voltage Standard Deviation* | Spread that one flaky cell cannot dominate |
| *Mean Cell Voltage* | Where on the curve the pack is sitting |
| *Highest Cell Share of Spread* | The highest cell's share of the spread. Steady while *Cell Spread* falls means the stack is drifting; falling means that cell is being brought back into line |
| *Mean Cell Voltage Drift* | How fast the pack is sagging, in mV/h |
| *Balance Conditions Met* | Cells above 3400 mV with charge still going in |
| *Minutes Above 3400 mV / 3500 mV Today* | How long those conditions held. Counted separately because an hour just over the line achieves far less than an hour well above it |
| *Cell Spread at 3450 mV* | Spread at a fixed point of the charge, so it is comparable between days |
| *Rested Cell Spread* | Spread an hour after charging stopped, with no load skewing it |

Real balancing shows as *Cell Spread at 3450 mV* and *Rested Cell Spread* falling over
successive days. The per-cell vector is published as `normalisedDeviations`, with *Highest
Cell* naming the outlier.

No Marstek device reports whether its balancer is running, so all of this is inferred from
voltage and current.

*Cell Spread at 3450 mV* and *Rested Cell Spread* compare one day against the next, so they
need storage that outlives a container rebuild. The add-on already has it. Under Docker,
mount something at `/data` — without it those two entities are not created at all, and the
log says why at startup:

```yaml
services:
  hm2mqtt:
    volumes:
      - hm2mqtt-data:/data

volumes:
  hm2mqtt-data:
```

With `docker run` that is `-v hm2mqtt-data:/data`. A bind mount to a host directory works
just as well, and `HM2MQTT_DATA_DIR` moves the location if `/data` does not suit.

## Frequently Asked Questions (FAQ)

This FAQ focuses on recurring issues. For one-off edge cases, please search the issue tracker.

### 1) When do I need **hm2mqtt**, **hame-relay**, or both?

**hm2mqtt** is the Home Assistant integration layer (parsing + JSON topics + MQTT Discovery + control topics).

**hame-relay** bridges MQTT between the Hame cloud broker and your local broker. It does **not** create Home Assistant entities. For full Home Assistant discovery + controls, use **hm2mqtt** on top.

**Important nuance for B2500/Saturn (HMA/HMJ/HMK/HMB …):** the storage typically speaks to **either** the cloud **or** a local MQTT broker. If you configure the B2500 for **local MQTT**, **remote/app cloud connectivity stops working** (e.g., remote control and cloud data). However, you can still control the storage **locally via Bluetooth** in the Marstek/PowerZero app (within BLE range), including performing firmware updates.

In that setup, **hame-relay is commonly used to forward local MQTT back to the cloud** so the app can keep working remotely.

**Troubleshooting (quick):**
- Missing HA entities? You’re missing **hm2mqtt**.
- Venus/Jupiter “offline” in hm2mqtt? You’re usually missing **hame-relay** (or it’s misconfigured / not forwarding cloud MQTT into your local broker).

### 2) `No response received within timeout period` — what does it mean?

This message is almost always a **symptom**, not the root cause. It usually means hm2mqtt did not observe the device’s data in the local broker (or it cannot match it to the configured device type / Bluetooth MAC).

#### Troubleshooting: B2500
1. **Verify the B2500 is actually configured for local MQTT**
   - Use the configuration tool: <https://tomquist.github.io/hmjs/>
   - Double-check host/port and the SSL toggle.
2. If you have **multiple B2500s**, ensure you handled client-ID conflicts
   - Either configure **unique MQTT usernames** per storage, or
   - Enable the hm2mqtt **MQTT proxy** and configure the storages to connect to the proxy port (default: 1890).
3. Confirm your hm2mqtt device config uses the **Bluetooth MAC** (see FAQ #3).

#### Troubleshooting: non-B2500 (Venus/Jupiter/Jupiter Plus/MI800/CT…)
1. Ensure **hame-relay is installed and running**.
2. Ensure hame-relay is configured to forward **cloud MQTT → local broker** (this is the standard requirement for these devices).
3. Use the **device type and Bluetooth MAC** from hame-relay (see FAQ #3).

### 3) What exactly do I put into `deviceId` in hm2mqtt?

In hm2mqtt, `deviceId` must be the **Bluetooth MAC** of the device (12 hex chars, lowercase, no `:`).

**Where to find it:**
- **B2500:** via <https://tomquist.github.io/hmjs/>
- **All devices via hame-relay:** check the **hame-relay logs** (they include the mapping).

**Troubleshooting (quick):**
- If you pasted a long/cryptic cloud “device id” into hm2mqtt: replace it with the **Bluetooth MAC**.

### 4) My Venus/Jupiter works in the Marstek app, but hm2mqtt shows it as offline

These devices usually rely on cloud MQTT. hm2mqtt typically needs the MQTT data to be present in your local broker, which is commonly done by **hame-relay**.

**Troubleshooting (quick):**
1. Install/start **hame-relay**.
2. Confirm your local broker receives the forwarded device telemetry.
3. Configure hm2mqtt with the **device type + Bluetooth MAC** from hame-relay.

### 5) Home Assistant App error: `No MQTT URI provided in config and MQTT service is not available.`

This is usually a Home Assistant MQTT service binding/discovery issue.

**Troubleshooting (quick):**
1. Restart the **Mosquitto Broker** App.
2. Restart the **hm2mqtt** App.
3. If it still fails, explicitly set the broker URL in the App configuration (`mqtt_uri`).

### 6) After a Home Assistant update, entities are `Unknown`/`Unavailable` even though MQTT traffic exists

This is typically stale MQTT Discovery state in Home Assistant.

**Troubleshooting (quick):**
1. Stop hm2mqtt.
2. Delete the MQTT-discovered device/entities in Home Assistant.
3. Start hm2mqtt and wait for Discovery to republish.

## Device Types

The device type can be one of the following:
- **HMB-X**: (e.g. HMB-1, HMB-2, ...) B2500 storage v1
- **HMA-X**: (e.g. HMA-1, HMA-2, ...) B2500 storage v2
- **HMF-X**: (e.g. HMF-1, ...) B2500 storage v2
- **HMJ-X**: (e.g. HMJ-2, ...) B2500 storage v2
- **HMK-X**: (e.g. HMK-1, HMK-2, ...) Greensolar storage v3
- **HMG-X**: (e.g. HMG-50) Marstek Venus
- **VNSE3-X**: (e.g. VNSE3-0) Venus E 3.0
- **VNSA-X**: (e.g. VNSA-1) Venus A
- **VNSD-X**: (e.g. VNSD-1) Venus D
- **VNSEMINI-X**: (e.g. VNSEMINI-0) Venus E Mini — **beta**; sensors plus *Depth of Discharge*, *Working Mode*, *Bluetooth Advertising*, *UPS Charge Power*, the six *Schedule Slot* controls, *Feed-in Power Limit*, *Grid Charge Power Limit*, *Phase Mode*, *Status LED*, *Local API*, *Meter Type*, *Meter MAC*, *Meter IP*, *Phase Detection*, *Sync Time*, *Refresh*, *Get CT Power*, *Restart* and *Factory Reset* controls. These share their names with the Venus ones and their options where the two overlap, but the ranges are the model's own: this one has no *Trading* working mode, and takes a depth of discharge of 30-90% against 30-88% on the Venus E 3.0, Venus A and Venus D. The remaining Venus write commands do not apply to it.
- **HMN-X**: (e.g. HMN-1) Marstek Jupiter E
- **HMM-X**: (e.g. HMM-1) Marstek Jupiter C
- **JPLS-X**: (e.g. JPLS-8H) Jupiter Plus
- **HME-2** / **HME-4**: Marstek CT002 Smart Meter
- **HME-3** / **HME-5**: Marstek CT003 Smart Meter Reader (P1 port or infrared head)
- **TPM-CN**: Marstek CT002-CN Smart Meter
- **TPM2-X**: (e.g. TPM2-0) Marstek TPM2-100CT Smart Meter
- **SMR-X**: Marstek CT003 Smart Meter Reader — `SMR-0` P1, `SMR-1` Infrared, `SMR-2` TIC
- **HMI-X**: (e.g. HMI-1) Marstek HMI micro inverters, including the MI800 and the 4-PV HMI-2000

## Using the Development Version

The `next` tag provides access to the version currently in development. It's built from the develop branch and contains the latest features and fixes before they're officially released. Use this if you want to test new features early or need a specific fix that hasn't been released yet.

**Warning:** The development version may be unstable and contain bugs. Only use it if you need bleeding-edge features or fixes.

### Docker

Replace `latest` with `next` in your image tag:

```bash
docker run -d \
  --name hm2mqtt \
  --restart unless-stopped \
  -e MQTT_BROKER_URL=mqtt://your-broker:1883 \
  -e DEVICE_0=HMA-1:your-device-mac \
  ghcr.io/tomquist/hm2mqtt:next
```

Or in `docker-compose.yml`:
```yaml
services:
  hm2mqtt:
    image: ghcr.io/tomquist/hm2mqtt:next
```

### Home Assistant

Add the development branch repository to your Home Assistant App store:
```text
https://github.com/tomquist/hm2mqtt#develop
```

Then install the "hm2mqtt" App from this repository to get the development version.

## Development

### Building

```bash
npm run build
```

### Testing

```bash
npm test
```

### Docker

#### Building Your Own Docker Image

If you prefer to build the Docker image yourself:

```bash
docker build -t hm2mqtt .
```

Run the container:

```bash
docker run -e MQTT_BROKER_URL=mqtt://your-broker:1883 -e DEVICE_0=HMA-1:your-device-mac hm2mqtt
```

## MQTT Topics

### Device Data Topic

Your device data is published to the following MQTT topic (prefix configurable via `MQTT_TOPIC_PREFIX`):

```
hm2mqtt/{device_type}/device/{device_mac}/data
```

This topic contains the current state of your device in JSON format, including battery status, power flow data, and device settings.

### Control Topics

You can control your device by publishing messages to specific MQTT topics. The base topic pattern for commands is (using the same prefix):

```
hm2mqtt/{device_type}/control/{device_mac}/{command}
```

### Home Assistant Discovery Topics

Home Assistant discovery config is published under this prefix (configurable via `AUTODISCOVERY_TOPIC_PREFIX`):

```
homeassistant/{component}/{node_id}/{object_id}/config
```

### Common Commands (All Devices)
- `refresh`: Refreshes the device data
- `factory-reset`: Resets the device to factory settings

### B2500 Commands (All Versions)
- `discharge-depth`: Controls battery discharge depth (0-100%)
- `restart`: Restarts the device
- `use-flash-commands`: Toggles flash command mode. The Home Assistant switch publishes this command as a retained message, so the setting is automatically re-applied after hm2mqtt restarts.

### B2500 V1 Specific Commands
- `charging-mode`: Sets charging mode (`pv2PassThrough` or `chargeThenDischarge`)
- `battery-threshold`: Sets battery output threshold (0-800W)
- `output1`: Enables/disables output port 1 (`on` or `off`)
- `output2`: Enables/disables output port 2 (`on` or `off`)

### B2500 V2/V3 Specific Commands
- `charging-mode`: Sets charging mode (`chargeDischargeSimultaneously` or `chargeThenDischarge`). On HMJ firmware 116 the device goes back to `chargeDischargeSimultaneously` at every restart.
- `adaptive-mode`: Toggles adaptive mode (`on` or `off`). Changing any time period switches adaptive mode off on the device.
- `time-period/[1-5]/enabled`: Enables/disables specific time period (`on` or `off`)
- `time-period/[1-5]/start-time`: Sets start time for period (HH:MM format, 00:00-23:59)
- `time-period/[1-5]/end-time`: Sets end time for period (HH:MM format, 00:00-23:59). The device does not run a period past midnight, so split a period that crosses midnight into two. On HMJ firmware 116 and older, which refuses such a period and keeps the previous times, a time that would make the period end before it starts is not sent: change the end time first when moving a period later.
- `time-period/[1-5]/output-value`: Sets output power for period (0-800W)
- `connected-phase`: Sets the phase the CT meter regulates on (`0`, `1` or `2` for phase 1, 2 and 3, `3`/`all` for all phases, or `255`/`auto` to start phase detection, which only runs in adaptive mode). On HMJ firmware 110, phase 1 cannot be selected.
- `time-zone`: Sets time zone (UTC offset in minutes, e.g. `60` for UTC+1). The device only accepts a multiple of 10 between `-720` and `720`. This is the only command that sets the offset the discharge timers use, so send it again after a daylight-saving change.
- `sync-time`: Synchronizes the device clock with the server. It does not change the device's time zone.
- `surplus-feed-in`: Toggles Surplus Feed-in mode (`on` or `off`). When enabled, surplus PV power is fed into the home grid when the battery is nearly full.
- `full-battery-pass-through`: Sets how a full battery passes PV through to the inverter while Surplus Feed-in is on (`on` or `off`): with `on` through the device's converters, so *Total Input Power* and the output power keep showing it; with `off` the device turns its converters off, the *Input Pass Through* sensors turn on and the power reads 0 (PV most likely goes straight through to the inverter then, which hm2mqtt cannot measure). Only on firmware that reports the setting (HMJ 116 and later); the device stores it in flash.
- `meter-mac`: Sets the MAC address used when configuring an external meter (12 hex digits; `:`/`-` in the input are stripped). The device does not report this back, so the entity shows the last value set.
- `meter-type`: Configures the external meter (`ct001`, `shellyPro3em`, `p1Meter`, `ct002`, `ct003`, `shellyEmGen3`, `shellyProEm50`, `ecoTracker`, `smrP1`, `smrIr`, `smrTic` or `tpm2100ct`). For every meter except the CT001 and the Shelly Pro 3EM, set `meter-mac` first. On HMJ firmware 116 and older, which cannot use them, the SMR and TPM2 meters are not offered, and refused. The *CT Type* sensor shows the meter the device took.
- `recharge-mode`: Sets the grid recharge mode (`singlePhase` or `threePhase`). The device reports the setting back from HMJ firmware 102, and on the other models from firmware 224.3. On older firmware the entity shows the last value set. Not available on HMJ firmware 116 and older, which ignores it.
- `phase-diagnosis`: Starts grid-phase detection. Progress shows up on the *CT Status* sensor, and on the same firmware as above also on the *Phase Detection* sensor. Not available on HMJ firmware 116 and older, which ignores it; there, setting `connected-phase` to `auto` in adaptive mode starts phase detection instead.

### Venus Device Commands
Applies to HMG/VNSE3/VNSA/VNSD. None of the commands below are available on the Venus E Mini (VNSEMINI), which has its own, much smaller command set — see [Venus E Mini Commands](#venus-e-mini-commands).
- `working-mode`: Sets working mode (`automatic`, `manual` or `ai`; `trading` only on the Venus C/E (HMG) up to control firmware 146). The device also reports `passive` while the local API controls it and `modbus` under Modbus control; neither can be set. The `ai` value is sent as `cd=2,md=5,nl=1`, as the Marstek app sends it; the device ignores `nl` there.
- `recharge-mode`: Sets the grid recharge mode (`singlePhase` or `threePhase`)
- `meter-mac`: Sets the MAC address used when configuring an external meter (12 hex digits, no separators; `:`/`-` in the input are stripped). The device does not report this back, so the entity shows the last value set. The MAC is sent with the next `meter-type`. If the meter type was set from Home Assistant since hm2mqtt started and the device is still on it, a new MAC is also sent with that type straight away; so when switching to another meter, choose the new meter type right after setting its MAC.
- `meter-type`: Configures the external meter (`ct001`, `shellyPro3em`, `p1Meter`, `ct002`, `ct003`, `shellyEmGen3`, `shellyProEm50`, `ecoTracker`, `smrP1`, `smrIr`, `smrTic`, `tpm2100ct` or, on the Venus E 3.0, Venus A and Venus D, `stromleser`). The P1 Meter, EcoTracker and Stromleser are found by IP address and need no MAC, but hm2mqtt cannot set that IP address: set it on the device first, for example in the Marstek app. For every other meter except the CT001 and the Shelly Pro 3EM, set `meter-mac` first. Shelly Pro 3EM always uses an all-zero MAC. The entity shows the meter the device is configured for; on the Venus C/E (HMG) before control firmware 149, which does not report it, it shows the last value set. The Venus C/E (HMG) accepts the Shelly EM Gen3 and Pro EM50 from control firmware 147, the EcoTracker from 148, and the SMR and TPM2 meters from 156.
- `auto-switch-working-mode`: Toggles automatic working-mode switching based on the meter (`on` or `off`). Turning it on can also change the working mode at once: Automatic while the meter delivers data, Manual when it does not.
- `time-period/[0-9]/enabled`: Enables/disables time period (`on` or `off`). Any time-period change switches the device to manual mode, even one the device rejects.
- `time-period/[0-9]/start-time`: Sets start time for period (HH:MM format)
- `time-period/[0-9]/end-time`: Sets end time for period (HH:MM format)
- `time-period/[0-9]/power`: Sets power value for period (-2500 to 2500W; negative charges the battery)
- `time-period/[0-9]/weekday`: Sets days of week for period (0-6; 0 is most likely Monday, which is not confirmed)
- `get-ct-power`: Gets current transformer power readings
- `transaction-mode`: Sets transaction mode parameters. Venus C/E (HMG) up to control firmware 146 only.
- `discharge-depth`: Sets the battery depth of discharge (30-88%; 30-90% on the Venus C/E (HMG)). Only available on devices that report it.
- `backup-enabled`: Toggles the backup/EPS ("UPS") power function (`on` or `off`)
- `led-enabled`: Toggles the status LED (`on` or `off`). Only available on firmware that reports the LED state.
- `surplus-feed-in`: Toggles surplus feed-in into the grid (`on` or `off`). Only available on Venus models with PV inputs (Venus A/D).
- `max-charging-power`: Sets the maximum charging power in watts (0-2500; up to 1500 on the Venus A, up to 2200 on the Venus D before control firmware 149). The Venus E 3.0 and Venus A from control firmware 150 and the Venus D from 149.2 need at least 300 W. On the Venus C/E (HMG) from control firmware 153 the device no longer reports the value set, so the control shows the last value set from Home Assistant, which is kept across restarts where `HM2MQTT_DATA_DIR` persists.
- `max-discharge-power`: Sets the maximum discharge power in watts (1-2500; 1-1500 on the Venus A, 1-2200 on the Venus D before control firmware 149). On the 800 W power version the device only accepts up to 800 W, so change *Version Set* first. This is a saved setting: the device writes every accepted value to its non-volatile memory, so do not send it over and over from an automation. On the Venus C/E (HMG) from control firmware 153 the value read back is the momentary limit, which can be lower than the value set.
- `version-set`: Sets the power version (`800W`, `2500W` and so on). Only the versions the model accepts are sent: 800/2500 W on the Venus C/E (HMG); 600/800/2500 W on the Venus E 3.0 (600 W from control firmware 149); 800/1200/1500 W on the Venus A; 800/1200/2200/2500 W on the Venus D (1200 W only before 149, 2500 W from 149). Every model also lists 600 W so that a unit on the 600 W version shows it. While on 600 W, the Venus C/E (HMG) from control firmware 149 and the other models before 149 ignore every change, so hm2mqtt refuses it.
- `local-api-enabled`: Toggles the device's local API (`ON` or `OFF`). Available on firmware that reports the local API state: every Venus E 3.0, Venus A and Venus D, and control firmware 153 or later on the Venus C/E (HMG).
- `local-api-port`: Sets the local API port (1-65535). Same availability as `local-api-enabled`.
- `bluetooth-advertising`: Toggles Bluetooth advertising (`on` enables advertising, `off` disables it / "Bluetooth lock"). Requires control firmware 156 or later on the Venus C/E (HMG), and 144 or later on the other models.
- `phase-diagnosis`: Starts the grid-phase detection routine
- `restart`: Restarts the device (`PRESS`). Available on every Venus E 3.0, Venus A and Venus D, and on the Venus C/E (HMG) from control firmware 151. Disabled by default.
- `peak-shaving`: Toggles peak shaving, which caps the power drawn from the grid (`on` or `off`). Only available on firmware that reports the peak-shaving state: the Venus E 3.0, Venus A and Venus D from control firmware 150.
- `peak-shaving-power`: Sets the peak-shaving power cap in watts. Only takes effect on the device while peak shaving is enabled; while it is off the value is stored and applied the next time you enable it.
- `parallel-mode`: Controls parallel operation (`off`, `wiringCheck` or `on`), which links several units into one group for a higher combined output. **Disabled by default, and best left that way unless you know you need it** — see the warning below.

#### Parallel mode

Parallel operation is a wiring-level change, not a software setting: the units
have to be physically cabled together, and the command only tells them to run in
that configuration. The Marstek app puts it behind a "⚠️ Parallel Connection
Safety Notice" warning that it involves high-voltage output, that improper
operation may damage the devices, that you must not operate under load, and that
it should not be attempted unless you are a qualified professional.

Two things are worth knowing before you touch it:

- **The order differs between on and off.** Enabling comes first and the rewiring
  second (power off, then reconnect). Disabling is the reverse: power off every
  device in the group and remove the wiring *first*, then turn parallel mode off.
- **Parallel mode disables backup power.** While a group runs in off-grid
  parallel mode the backup/EPS function is unavailable, so the *Backup Power*
  switch will not work.

The `wiringCheck` value is the app's own verification step — it runs that before
enabling. The matching *Parallel Mode* entity reports the current state (*Turned
Off*, *Wiring Check*, *Turned On*, or *Unknown* on units that do not support
parallel operation).

Venus devices also report a *Battery Health* sensor (state of health): the Venus
E 3.0 and Venus A from control firmware 150 and the Venus D from 149.2. There is
also a set of raw diagnostic sensors for fields the device sends that have no
confirmed meaning. All of the raw ones are disabled by default. See [docs/venus-generations.md](docs/venus-generations.md). The
*Bluetooth State*, *Meter Error* (0 means OK) and, on the Venus A/D, *MPPT Error
Code* diagnostic sensors are disabled by default as well.

### Venus E Mini Commands

Applies to VNSEMINI. Despite the name this model shares almost nothing with the
Venus commands above.

- `working-mode`: Sets the working mode — `automatic` (follows the meter),
  `ups` (charges from the grid at the UPS charge power), `manual` (follows the
  schedule slots) or `ai` (follows a plan the device fetches from the Marstek
  cloud, and idles without one). The option names match the Venus command above
  where the modes match; this model has no `trading` mode. The *Working Mode*
  entity shows the device's mode.
- `ups-charge-power`: Sets the grid-charge power in UPS mode, 100-1500 W.
- `schedule/[1-6]/enabled`, `schedule/[1-6]/power` (0-1500 W),
  `schedule/[1-6]/start-time` and `schedule/[1-6]/end-time` (HH:MM),
  `schedule/[1-6]/direction` and `schedule/[1-6]/weekday`: Set the six
  schedule slots used in manual mode. While a slot is active the device idles
  (`idle`), charges or discharges at the slot's power (`charge`,
  `discharge`), or follows the meter (`selfConsumption`). `weekday` takes the
  days as digits, 0 = Monday to 6 = Sunday (`0123456` every day). A slot runs
  from its start up to its end; an end of 23:59 runs to midnight, and a slot
  cannot cross midnight. Outside every slot the device follows the meter while
  the enabled slots only idle or charge, and idles as soon as one of them
  discharges or follows the meter. A slot can only be changed once the device
  has reported it.
- `feed-in-power-limit`: `800W` or `1500W`, the app's two feed-in settings.
  With inverter firmware 270 the higher one allows 1250 W.
- `grid-charge-power-limit`: `1250W` or `800W`, how much the device may charge
  from the grid. Only offered by firmware that reports it.
- `phase-mode`: `ownPhase` covers the consumption on the phase the device is
  connected to; `allPhases` covers the sum of all three phases, which is what a
  meter that nets the phases bills.
- `discharge-depth`: Sets the usable-discharge percentage, 30-90%.
- `led-enabled`: Turns the status LED on or off.
- `bluetooth-advertising`: Turns Bluetooth on at once, or off — the app's
  Bluetooth lock, which the device applies about ten minutes later.
- `local-api-enabled` and `local-api-port`: Turn the local API (Marstek's Open
  API, JSON over UDP) on or off and set the port it listens on. Offered once the
  device reports them.
- `meter-type`: Configures the external meter (`ct001`, `shellyPro3em`,
  `p1Meter`, `ct002`, `ct003`, `shellyEmGen3`, `shellyProEm50`, `ecoTracker`,
  `smrP1`, `smrIr`, `smrTic` or `tpm2100ct`) — the same meter codes as the
  other families. Set `meter-mac` first for the CT002, CT003, Shelly EM gen3,
  Shelly Pro EM 50 and the SMR and TPM2 meters, and `meter-ip` for the P1 Meter
  and the EcoTracker; the Shelly Pro 3EM and the CT001 need neither. Run
  `phase-detection` afterwards if the device has not found its phase yet. Shows
  the last value set. Disabled by default.
- `meter-mac`: Sets the MAC address used when configuring an external meter
  (12 hex digits, no separators). Shows the last value set. Disabled by default.
- `meter-ip`: Sets the IP address of a P1 Meter (HomeWizard API) or an
  EcoTracker. Shows the last value set. Disabled by default.
- `phase-detection`: Starts the grid-phase detection, as the app does after
  setting the meter. The device briefly charges or discharges 800 W and reports
  the phase it finds in *CT Phase* (1-3 for phase A-C). Until it has a phase, it
  does not follow the meter. Disabled by default.
- `sync-time`: Sets the device clock to hm2mqtt's local time. The schedule
  slots run on this clock. Disabled by default.
- `refresh`: Refreshes the device data. Disabled by default.
- `get-ct-power`: Gets the meter's per-phase power readings, which hm2mqtt also
  polls on its own. Disabled by default.
- `restart`: Reboots the device. Disabled by default.
- `factory-reset`: Resets the device to factory settings. Disabled by default.

The network information (IP address, gateway, subnet mask and DNS server) is
polled every five minutes.

**Beta.** Only the device's status report has been checked against a real
device. The commands were read out of the Marstek app and then checked against
the Mini's own control firmware (309) running in an emulator, but have not all
been confirmed on hardware.

The Venus E Mini runs a second generation of Marstek's Venus firmware, together
with the Venus X and Venus G. It numbers its commands differently from the
Venus C/D/E — depth of discharge, the LED, setting the time and reading network
info all moved — and uses a different MQTT topic namespace. That is why it has
its own command list here rather than sharing the Venus one. See
[docs/venus-generations.md](docs/venus-generations.md) for the full map.

A few of the firmware's commands are deliberately not exposed: the firmware
update of the device's boards, the cloud region, a custom port for Shelly
meters (which cannot be reset to the default), and the anti-reverse-flow
setting, most of which the inverter ignores. Configuring WiFi carries network
credentials and has no MQTT form.

### Jupiter Device Commands

The following commands are supported by both Jupiter C, Jupiter E and Jupiter Plus devices:

- `refresh`: Refreshes the device data
- `factory-reset`: Resets the device to factory settings
- `sync-time`: Synchronizes device time with server
- `working-mode`: Sets working mode (`automatic`, `manual`, or `ai`). The `ai` value expands to `cd=2,md=5,nl=1` (AI mode requires both `md=5` and `nl=1`).
- `recharge-mode`: Sets the grid recharge mode (`singlePhase` or `threePhase`)
- `meter-mac`: Sets the MAC address used when configuring an external meter (12 hex digits, no separators; `:`/`-` in the input are stripped). The device does not report this back, so the entity shows the last value set.
- `meter-type`: Configures the external meter (`ct001`, `shellyPro3em`, `p1Meter`, `ct002`, `ct003`, `shellyEmGen3`, `shellyProEm50`, `ecoTracker`, `smrP1`, `smrIr`, `smrTic` or `tpm2100ct`). For every meter except the CT001 and the Shelly Pro 3EM, set `meter-mac` first; Shelly Pro 3EM always uses an all-zero MAC. The device does not report this back, so the entity shows the last value set.
- `bluetooth-advertising`: Toggles Bluetooth advertising (`on` enables advertising, `off` disables it / "Bluetooth lock"). Requires firmware 141 or newer.
- `phase-diagnosis`: Starts the grid-phase detection routine
- `battery-pack-recovery`: Reactivates an unresponsive battery pack. Jupiter Plus only, firmware 135 or newer.
- `time-period/[0-4]/enabled`: Enables/disables time period (`on` or `off`)
- `time-period/[0-4]/start-time`: Sets start time for period (HH:MM format)
- `time-period/[0-4]/end-time`: Sets end time for period (HH:MM format)
- `time-period/[0-4]/power`: Sets power value for period (W)
- `time-period/[0-4]/weekday`: Sets days of week for period (0-6, where 0 is Sunday)

> **Note:** The Jupiter does not support trading mode or auto-switch working mode.

### Smart Meter Commands (CT002 and CT003)
- `refresh`: Requests the device data immediately, instead of waiting for the next poll
- `factory-reset`: Resets the meter to factory settings. The `HME-3` and `HME-4` firmware up to 122 and 124 ignores this command
- `hardware-reset`: Restarts the meter. No setting is changed
- `phase1-measurement-reversed` / `phase2-measurement-reversed` / `phase3-measurement-reversed`: Inverts the measurement direction of that phase (`on` or `off`). CT002 device types only (`HME-2`, `HME-4`, `TPM-CN`, `TPM2-X`); the CT003 readers have no measurement-direction setting.

All meter entities are disabled by default. See [docs/meters.md](docs/meters.md) for the underlying MQTT protocol.

### Examples

```
# Refresh data from a B2500 device
mosquitto_pub -t "hm2mqtt/HMA-1/control/abcdef123456/refresh" -m ""

# Set charging mode for B2500
mosquitto_pub -t "hm2mqtt/HMA-1/control/abcdef123456/charging-mode" -m "chargeThenDischarge"

# Enable Surplus Feed-in on B2500 V2
mosquitto_pub -t "hm2mqtt/HMA-1/control/abcdef123456/surplus-feed-in" -m "on"

# Disable Surplus Feed-in on B2500 V2
mosquitto_pub -t "hm2mqtt/HMA-1/control/abcdef123456/surplus-feed-in" -m "off"

# Enable timer period 1 on Venus device
mosquitto_pub -t "hm2mqtt/HMG-50/control/abcdef123456/time-period/1/enabled" -m "on"

# Enable timer period 0 on Jupiter Plus device
mosquitto_pub -t "hm2mqtt/JPLS/control/abcdef123456/time-period/0/enabled" -m "on"

# Reverse the measurement direction of phase 1 on a CT002 smart meter
mosquitto_pub -t "hm2mqtt/HME-4/control/abcdef123456/phase1-measurement-reversed" -m "on"
```

## License

[MIT License](LICENSE)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
