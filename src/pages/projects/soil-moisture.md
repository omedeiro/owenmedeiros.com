---
layout: ../../layouts/Md.astro
title: Soil Moisture Monitoring System
---

A network of ESP8266 sensors that tracks soil moisture in seven house plants and the temperature and humidity in two rooms, stored on a Raspberry Pi 5 and published live.

**Live dashboard**: [soil.owenmedeiros.com](https://soil.owenmedeiros.com) (read-only, no login)

![Live soil moisture dashboard: a card per plant with current moisture and time since its last reading, system status, and a two-week moisture trace for each plant](/projects/soil-moisture/soil-dashboard.jpg)

## Overview

Each plant has its own ESP8266 NodeMCU with a capacitive moisture probe. Every 5 minutes it reads the probe, converts the raw ADC value to a percentage using that probe's air and water calibration, and posts the reading to InfluxDB on the Pi. Two more boards carry a DHT22 instead of a probe and report room temperature and humidity on the same schedule. Every board also sends a heartbeat each minute, so a silent sensor is noticed even when it has no reading to send.

The Pi runs InfluxDB and Grafana. A Cloudflare Tunnel publishes the dashboards at soil.owenmedeiros.com with anonymous, view-only access, so nothing on the home network is opened to the internet.

| Sensor | Plant or room | Measures |
|---|---|---|
| sensor-1 | Rubber Tree | Soil moisture |
| sensor-2 | Monstera | Soil moisture |
| sensor-3 | Avocado | Soil moisture |
| sensor-4 | Micro Greens | Soil moisture |
| sensor-5 | ZZ Plant | Soil moisture |
| sensor-6 | Ficus Elastica Ruby | Soil moisture |
| sensor-7 | Parsley | Soil moisture |
| sensor-8 | Living room | Temperature, humidity |
| sensor-9 | Guest room | Temperature, humidity |

Plants, rooms, colours and "needs water" thresholds all live in one file, `sensors-config.json`. The main dashboard, the Slack alerts and the CI checks are generated from or checked against it, so adding a plant is one entry plus a flash.

## Dashboards

Eight Grafana dashboards. The main one opens with a "Needs water" summary, then a card per plant with its moisture, a sparkline and how long ago it last reported, then a two-week trace per plant drawn against its dry line, and finally the room climate.

![Ambient climate panels: current temperature and humidity in the living room and guest room, with two-week trends](/projects/soil-moisture/soil-climate.jpg)

The others are a sensor explorer, a per-sensor deep-dive (uptime, free heap, WiFi signal), a watering history that detects waterings as sudden rises in moisture, system health, alerts, a phone-sized summary, and the Pi's own CPU, memory, disk and temperature.

A standalone page that answers "does anything need water?" without Grafana, with a watering log and a "dry in N days" estimate per plant, is built and tested in the repository but not yet the public page.

## Firmware

Firmware 2.5.0, C++ on PlatformIO. One codebase serves both board types; a compile-time switch picks the moisture probe or the DHT22.

- **Offline queue**: up to 144 readings (12 hours) are held in RAM while WiFi or InfluxDB is down, then sent with their original timestamps, in batches, once the link is back
- **WiFi recovery**: scan before connecting, exponential back-off from 5 to 60 seconds, and a setup portal of its own (`SoilSensor-Setup`) that lists nearby networks and reports why a join failed
- **Watchdog and diagnostics**: an 8-second hardware watchdog, with the reset reason, WiFi drops and database errors logged to their own measurement
- **Version reporting**: every heartbeat carries the firmware version and build commit, so which build each board runs can be read from the database
- **OTA updates**: `flash-fleet.sh` checks each board's MAC address before flashing, so one plant's identity cannot land on another board, and only counts a flash as done once the board reports the new build
- **Unit tests**: the line protocol, queue, clock and calibration logic compile on a laptop and run as host tests in CI

Wiring for a moisture node is three wires: probe VCC to 3V3, GND to GND, AOUT to A0. Capacitive probes read high when dry and low when wet, so each one is calibrated in open air and in water.

## Server

| Part | Details |
|---|---|
| Hardware | Raspberry Pi 5, InfluxDB data on a USB drive |
| Database | InfluxDB 2.7.12 in Docker, 365-day retention, Flux queries |
| Dashboards | Grafana, anonymous viewer access |
| Public access | Cloudflare Tunnel to soil.owenmedeiros.com |
| Alerts | Slack messages when a sensor or the whole system goes quiet, and when a plant's 30-minute average moisture drops below its alert line |
| Backups | Nightly InfluxDB and Grafana backup, a weekly test restore, and an optional off-device copy with restic |

The alerts are deliberately slow to fire: a sensor has to miss two checks in a row, so a single database restart does not page, and each plant keeps its own reminder clock.

## Data schema

| Measurement | Written | Fields |
|---|---|---|
| `sensor_reading` | every 5 min | `moisture`, `raw_adc`, `rssi`, `uptime`, `free_heap` |
| `climate_reading` | every 5 min | `temperature_c`, `temperature_f`, `humidity`, `rssi`, `uptime`, `free_heap` |
| `sensor_heartbeat` | every 60 s | `uptime`, `free_heap`, `rssi`, `queue_size`, `fw_version` |

Every measurement is tagged with `device_id` and `location`. `influx-schema.json` in the repository is the reference, and CI checks the dashboards' queries against it.

## Hardware

| Component | Per node |
|---|---|
| ESP8266 NodeMCU v2 | 1 |
| Capacitive soil moisture sensor v1.2, or DHT22 / AM2302 | 1 |
| 5 V micro-USB supply | 1 |

The climate nodes have a 3D-printable two-part housing, modelled in CadQuery, in `hardware/enclosure/`.

## Repository

Firmware, Pi setup, dashboards, alerting, backups and tests: [github.com/omedeiro/soil-sensor](https://github.com/omedeiro/soil-sensor)
