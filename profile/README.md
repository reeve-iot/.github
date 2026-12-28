# Reeve

Reeve is a self-hosted home automation platform: devices, automations, scenes, dashboards and the people
who use them. It is built like a backend service, with typed contracts, real access control and
multi-replica deployment.

Start at **[reeve-iot.dev](https://reeve-iot.dev)** for the product overview and the documentation.
To write a plugin, start at **[reeve-sdk](https://github.com/reeve-iot/reeve-sdk)**.

## Repositories

### Core

- [reeve](https://github.com/reeve-iot/reeve) – the Reeve platform: backend, web app, Android companion app and Helm chart.

### Plugins

- [reeve-common-plugins](https://github.com/reeve-iot/reeve-common-plugins) – plugins in .NET: Zigbee2MQTT, Home Assistant MQTT discovery, ESPHome, HomeKit accessories, Android TV, Apple TV, Samsung TV, Google Cast, Sonos, Denon and Marantz, DLNA, ONVIF, RTSP and Reolink cameras, Frigate, UniFi, Home Connect, LG ThinQ, Midea AC, Meross, Broadlink, Bambu Lab, NUT, C# scripts and notification channels.
- [reeve-python-plugins](https://github.com/reeve-iot/reeve-python-plugins) – plugins in Python, most of them ports of Home Assistant integrations: Philips Hue, Shelly, WLED, WiZ, BleBox, HomeWizard, FRITZ!Box, LG webOS TV, Roborock and Synology NAS.
- [reeve-plugin-matter](https://github.com/reeve-iot/reeve-plugin-matter) – add Matter devices over Wi-Fi, Ethernet or Thread and control them locally.
- [reeve-plugin-zha](https://github.com/reeve-iot/reeve-plugin-zha) – run a Zigbee network with a coordinator on USB or in the network, without MQTT.
- [reeve-plugin-z-wave](https://github.com/reeve-iot/reeve-plugin-z-wave) – pair Z-Wave devices with a USB controller, control switches, locks and thermostats, and read sensors.
- [reeve-plugin-sonoff](https://github.com/reeve-iot/reeve-plugin-sonoff) – control Sonoff and other eWeLink devices over the local network.
- [reeve-plugin-kasa](https://github.com/reeve-iot/reeve-plugin-kasa) – control TP-Link Kasa plugs, switches, lights and hubs over the local network.
- [reeve-plugin-tapo](https://github.com/reeve-iot/reeve-plugin-tapo) – control TP-Link Tapo plugs, switches, lights and hubs over the local network.
- [reeve-plugin-tuya](https://github.com/reeve-iot/reeve-plugin-tuya) – control Tuya Wi-Fi plugs, switches and lights over the local network.
- [reeve-plugin-bt](https://github.com/reeve-iot/reeve-plugin-bt) – read Bluetooth Low Energy sensors through a local radio.
- [reeve-plugin-discovery-host](https://github.com/reeve-iot/reeve-plugin-discovery-host) – a per-node scanner that finds UPnP and USB devices for adoption.
- [reeve-plugin-virtual-devices](https://github.com/reeve-iot/reeve-plugin-virtual-devices) – simulated devices for demos, manual testing and end-to-end tests.

### Catalogues

- [reeve-index](https://github.com/reeve-iot/reeve-index) – the official index of plugins, widgets and blueprints that every Reeve installation reads.
- [reeve-blueprints](https://github.com/reeve-iot/reeve-blueprints) – workflow templates with typed inputs.
- [reeve-widgets](https://github.com/reeve-iot/reeve-widgets) – dashboard widgets that run in a sandboxed iframe and use the Widget SDK.

### SDK and libraries

- [reeve-sdk](https://github.com/reeve-iot/reeve-sdk) – the plugin SDK: the plugin ABI and contracts, the `reeve-plugindev` tool, the plugin template, the WebAssembly guest SDKs and the TestKit for plugin tests.
- [reeve-workflow](https://github.com/reeve-iot/reeve-workflow) – workflow-graph engine (NuGet) and editor (npm).
- [reeve-workloads](https://github.com/reeve-iot/reeve-workloads) – reconciles plugin workloads onto Docker, Kubernetes or hand-applied manifests.
- [reeve-pipeline](https://github.com/reeve-iot/reeve-pipeline) – a pipeline of stages with Up/Down compensation.
- [reeve-advisory-locks](https://github.com/reeve-iot/reeve-advisory-locks) – typed PostgreSQL advisory locks for Entity Framework Core and Npgsql.

### Website

- [reeve-website](https://github.com/reeve-iot/reeve-website) – the source of reeve-iot.dev.

## License and contributing

All repositories are released under the MIT License; each one carries its own `LICENSE` file.
To contribute, read [CONTRIBUTING.md](https://github.com/reeve-iot/reeve/blob/main/CONTRIBUTING.md) in the main repository.
