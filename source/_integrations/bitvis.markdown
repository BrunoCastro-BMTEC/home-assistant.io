---
title: Bitvis Power Hub
description: Instructions on how to integrate your Bitvis Power Hub into Home Assistant.
ha_release: '2026.3'
ha_category:
  - Energy
  - Sensor
ha_platforms:
  - sensor
ha_iot_class: Local Push
ha_config_flow: true
ha_zeroconf: true
ha_codeowners:
  - '@MandusBorjesson'
  - '@simontegelid'
ha_domain: bitvis
ha_integration_type: device
---

The **Bitvis Power Hub** {% term integration %} reads real-time electricity data from a [Bitvis Power Hub](https://bitvis.no/) device. The Power Hub connects to the HAN port (Home Area Network) on your smart electricity meter and pushes measurements to Home Assistant over your local network using UDP.

Because data is pushed directly from the device, no cloud connection or polling is required.

{% include integrations/config_flow.md %}

### Configuration parameters

{% configuration_basic %}
Host:
  description: The hostname or IP address of your Bitvis Power Hub on your local network.
Port:
  description: The UDP port Home Assistant listens on for data from the device. Defaults to `58220`.
Name:
  description: A friendly name for this device in Home Assistant.
{% endconfiguration_basic %}

## Prerequisites

Before adding the integration, make sure:

- Your Bitvis Power Hub is connected to your local network and configured to send data to the IP address of your Home Assistant host on the UDP port above (default: `58220`).
- Your router or firewall allows UDP traffic from the Power Hub to Home Assistant on that port.

{% note %}
The Bitvis Power Hub and Home Assistant must be on the same network subnet, or your router/firewall must be configured to forward UDP traffic between them.
{% endnote %}

## Sensors

The following sensors are provided, depending on the capabilities of your smart meter:

### Power

| Sensor | Description |
|---|---|
| Active power import | Total active power consumed from the grid (kW) |
| Active power export | Total active power delivered to the grid (kW) |
| Active power import L1/L2/L3 | Per-phase active power consumed (kW) |
| Active power export L1/L2/L3 | Per-phase active power delivered (kW) |
| Reactive power import | Total reactive power consumed (kvar) |
| Reactive power export | Total reactive power delivered (kvar) |
| Reactive power import L1/L2/L3 | Per-phase reactive power consumed (kvar) |
| Reactive power export L1/L2/L3 | Per-phase reactive power delivered (kvar) |

### Voltage and current

| Sensor | Description |
|---|---|
| Voltage L1/L2/L3 | Phase voltages (V) |
| Current L1/L2/L3 | Phase currents (A) |

### Energy

| Sensor | Description |
|---|---|
| Active energy import | Cumulative active energy consumed from the grid (kWh) |
| Active energy export | Cumulative active energy delivered to the grid (kWh) |
| Reactive energy import | Cumulative reactive energy consumed (kvarh) |
| Reactive energy export | Cumulative reactive energy delivered (kvarh) |

## Diagnostic sensors

The following diagnostic sensors are also available:

| Sensor | Description |
|---|---|
| Uptime | Device uptime (s) |
| WiFi signal strength | Received signal strength (dBm) |
| HAN messages successfully parsed | Counter of successfully parsed HAN port messages |
| HAN buffer overflows | Counter of HAN port buffer overflow events |
| MAC address | Device MAC address |
| Model | Device model name |
| Software version | Installed firmware version |

## Removing the integration

{% include integrations/remove_device_service.md %}
