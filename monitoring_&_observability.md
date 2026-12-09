---
title: "Monitoring & Observability"
---

# 📈 Monitoring & Observability

The homelab uses a unified monitoring stack built around **[Prometheus](prometheus.md)** and **[Grafana](grafana.md)**, providing full visibility into compute, storage, networking, and application services. This observability layer acts as the telemetry backbone of the environment, enabling early failure detection, performance analysis, and long‑term capacity planning.

This page serves as the central hub for all monitoring‑related documentation.

---

## 📡 Overview

The monitoring pipeline follows a simple, reliable flow:

{% raw %}
```
Services → Exporters → Prometheus → Grafana → Alerts
```
{% endraw %}

- **Services** expose metrics directly or through exporters  
- **Exporters** convert service‑specific data into Prometheus format  
- **Prometheus** scrapes and stores metrics  
- **Grafana** visualizes dashboards and alerts  
- **Alerting** notifies when thresholds or anomalies occur  

Prometheus and Grafana are both deployed and managed using **Ansible**, ensuring consistent, reproducible configuration across the homelab.

---

## 🗺️ Homelab-Wide Metrics Architecture

A complete breakdown of how metrics flow across the environment, including exporters, storage systems, Proxmox, Docker media stack, Plex, Pi‑hole, and network devices.

👉 **See the full architecture:**  **[Homelab-Wide Metrics Architecture](homelab-wide_metrics_architecture.md)**

---

## 🔥 Prometheus

Prometheus is the metrics collection and storage engine for the homelab. It scrapes exporters across compute, storage, networking, and application layers, storing data in a high‑performance time‑series database.

Prometheus documentation includes:

- How Prometheus works  
- Exporters used across the homelab  
- Scrape configuration  
- Deployment via Ansible  
- Integration with Grafana  

To read further details,
👉 See the **[Prometheus](prometheus.md)** page.

---

## 📊 Grafana

Grafana provides dashboards, visualizations, and alerting for all Prometheus metrics. It serves as the primary interface for exploring system health, performance trends, and service‑level insights.

Grafana documentation includes:

- Datasource configuration  
- Dashboard provisioning  
- Alerting setup  
- Authentication and reverse proxy integration  
- Deployment via Ansible  

To read further details,
👉 See the **[Grafana](grafana.md)** page.

---

## 🖥️ Per‑Service Monitoring

Each major subsystem in the homelab has its own monitoring page and Grafana dashboard(s).
Start at the [Observability Landing](https://grafana.refol.us/d/observability-landing) or the
[Homelab Summary](https://grafana.refol.us/d/homelab-summary) for an overall view.

- **Compute**
  - [Proxmox Monitoring](proxmox_monitoring.md): [Proxmox VE Status](https://grafana.refol.us/d/proxmox-ve-status) · [Proxmox VE Guest Detail](https://grafana.refol.us/d/proxmox-ve-guest-detail)
  - [Node Monitoring](node_monitoring.md): [Node Exporter Overview](https://grafana.refol.us/d/node-exporter-overview) · [Node Exporter Node Detail](https://grafana.refol.us/d/node-exporter-node-detail) · [Node Availability Grid](https://grafana.refol.us/d/node-availability-grid) · [Failed Services](https://grafana.refol.us/d/failed-services-overview)
  - [Docker Monitoring](docker_monitoring.md): *no dashboard yet*

- **Storage**
  - [Ceph Monitoring](ceph_monitoring.md): Ceph panels on [Proxmox VE Status](https://grafana.refol.us/d/proxmox-ve-status)
  - [Synology Monitoring](synology_monitoring.md): *no dashboard yet*
  - [TrueNAS Monitoring](truenas_monitoring.md): update status only, on [Application Update Status](https://grafana.refol.us/d/application-update-status)

- **Applications**
  - [Plex Monitoring](plex_monitoring.md): [Plex Media Server](https://grafana.refol.us/d/plex-media-server)
  - [Media Stack Monitoring](media_stack_monitoring.md) (Radarr, Sonarr, Lidarr, Sabnzbd, CalibreWeb, LazyLibrarian): [Web Service Status](https://grafana.refol.us/d/web-service-status) · [Application Update Status](https://grafana.refol.us/d/application-update-status)
    - Request path per service: [Radarr](https://grafana.refol.us/d/service-path?var-service=radarr) · [Sonarr](https://grafana.refol.us/d/service-path?var-service=sonarr) · [Lidarr](https://grafana.refol.us/d/service-path?var-service=lidarr) · [Sabnzbd](https://grafana.refol.us/d/service-path?var-service=sabnzbd) · [CalibreWeb](https://grafana.refol.us/d/service-path?var-service=books) · [LazyLibrarian](https://grafana.refol.us/d/service-path?var-service=lazy)
  - Databases: [PostgreSQL Status](https://grafana.refol.us/d/postgresql-status)

- **Networking**
  - [Pi-hole Monitoring](pi-hole_monitoring.md): [DNS](https://grafana.refol.us/d/pihole-dns)
  - [Network Device Monitoring](network_device_monitoring.md): *no dashboard yet*

- **Reverse Proxy**
  - [Nginx Reverse Proxy Monitoring](nginx_reverse_proxy_monitoring.md): [NGINX](https://grafana.refol.us/d/MsjffzSZz) · [Reverse Proxy & Entra ID Health](https://grafana.refol.us/d/rproxy-entra-id-health) · [Service Path](https://grafana.refol.us/d/service-path) (where a request to a web service stops)

- **Patching**
  - [Linux Update Status](https://grafana.refol.us/d/linux-update-status) · [Linux Release Upgrade Progress](https://grafana.refol.us/d/linux-release-upgrade-progress)

These pages document exporters, dashboards, alerts, and troubleshooting workflows.


## 🚨 Alerting

Alerting is handled through:

- Grafana Unified Alerting  
- Optional Prometheus Alertmanager integration  

Alerts cover:

- Disk failures  
- Container crashes  
- Ceph health  
- Proxmox node issues  
- Network saturation  
- DNS failures  
- Reverse proxy errors  

👉 See: **[Alerting](alerting.md)**