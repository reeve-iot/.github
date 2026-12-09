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

- [reeve-common-plugins](https://github.com/reeve-iot/reeve-common-plugins) – in-process plugins: Google Cast, DLNA, ESPHome, Frigate, Home Assistant MQTT discovery, Midea AC, NUT, RTSP cameras, UniFi, Zigbee2MQTT and notification channels.
- [reeve-plugin-matter](https://github.com/reeve-iot/reeve-plugin-matter) – add Matter devices over Wi-Fi, Ethernet or Thread and control them locally.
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
- [reeve-cluster](https://github.com/reeve-iot/reeve-cluster) – single-replica semantics for a .NET service that runs as several replicas over one PostgreSQL.
- [reeve-pipeline](https://github.com/reeve-iot/reeve-pipeline) – a pipeline of stages with Up/Down compensation.
- [reeve-advisory-locks](https://github.com/reeve-iot/reeve-advisory-locks) – typed PostgreSQL advisory locks for Entity Framework Core and Npgsql.

### Website

- [reeve-website](https://github.com/reeve-iot/reeve-website) – the source of reeve-iot.dev.

## License and contributing

All repositories are released under the MIT License; each one carries its own `LICENSE` file.
To contribute, read [CONTRIBUTING.md](https://github.com/reeve-iot/reeve/blob/main/CONTRIBUTING.md) in the main repository.
