# AquaConnect Control — Home Assistant integration

Home Assistant custom integration for Hayward **AquaConnect** pool gateways, via the [pool-control API](https://github.com/taylorbird/pool-control).

This integration does **not** talk to the pool gateway directly. It's a thin client for the pool-control REST API, which you run separately on your network (Docker image: [`taylorlbird/pool-control`](https://hub.docker.com/r/taylorlbird/pool-control)). Set that up first.

```
┌──────────────────┐          ┌───────────────────┐          ┌────────────────┐
│ AquaConnect      │ <──────  │ pool-control API  │ <──────  │ this           │
│ gateway          │          │ (Docker, on LAN)  │          │ integration    │
└──────────────────┘          └───────────────────┘          └────────────────┘
```

## Install

### HACS (recommended)

1. HACS → Integrations → ⋮ → **Custom repositories**
2. Add `https://github.com/taylorbird/ha-aquaconnect-control` as type **Integration**
3. Install **AquaConnect Control** and restart Home Assistant

### Manual

Copy `custom_components/aquaconnect_control/` into your HA `config/custom_components/` directory and restart.

## Configure

Settings → Devices & Services → **Add Integration** → "AquaConnect Control"

| Field | Description | Default |
|-------|-------------|---------|
| API URL | Base URL of your pool-control API, e.g. `http://192.168.1.50:3000` | — |
| Update interval | Seconds between status polls | 10 |

The config flow validates connectivity against the API's `/api/health` endpoint.

## Entities

Everything is grouped under one **AquaConnect Control** device.

### Sensors

| Entity | Notes |
|--------|-------|
| Pool / Spa / Air Temperature | °F |
| Salt Level | PPM |
| Pool / Spa Chlorinator | percent, as text |
| Filter Speed | e.g. `95% Valve3` |
| Heater Mode | e.g. `Auto Control` |
| System Message | warning text, e.g. `Inspect Cell` |
| Spa/Pool Heater & Solar Set Points | °F; `Unknown` when that heat source is Off (`enabled` attribute tells you which) |

Sensor values populate as the gateway's LCD cycles (a full cycle takes about a minute after the API starts). Spa readings stay unknown while in pool mode, and vice versa.

### Switches

Pool/Spa Mode, Filter, Lights, Spa Lights, Waterfall, Solar Heater.

The gateway only supports *toggle* keypresses, so turn-on and turn-off send the same command; actual state comes back from the API on the next poll.

### Binary sensor

**Check System** — device class `problem`; on while the gateway reports a system warning. The warning text is in its `message` attribute. Handy for automations:

```yaml
automation:
  - alias: Pool warning
    trigger:
      - platform: state
        entity_id: binary_sensor.check_system
        to: "on"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: Pool needs attention
          message: "{{ state_attr('binary_sensor.check_system', 'message') }}"
```

## Development

```sh
python3 -m venv .venv
.venv/bin/pip install homeassistant pytest pytest-asyncio aiohttp
.venv/bin/python -m pytest tests/ha/
```
