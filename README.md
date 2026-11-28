# Homelab Cards for Home Assistant

[Français](README.fr.md) · [Website](https://kenny3231.github.io/ha-homelab-cards/) · [![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)

Lovelace cards for Home Assistant homelabs: UniFi, Proxmox, Synology, Transmission, Technitium DNS, Android TV and more. Zero dependency, visual editor included, one HACS install, pick the cards you want.

<p align="center"><img src="docs/img/unifi-gateway.png" width="240" alt="UniFi Gateway"> <img src="docs/img/unifi-switch.png" width="240" alt="UniFi Switch"> <img src="docs/img/unifi-ap.png" width="240" alt="UniFi Access Points"> <img src="docs/img/unifi-wifi.png" width="240" alt="UniFi WiFi networks"> <img src="docs/img/dns.png" width="240" alt="Technitium DNS"> <img src="docs/img/proxmox-node.png" width="240" alt="Proxmox – Node"></p>

## Installation (HACS)

1. In HACS, open the menu (⋮) → **Custom repositories**.
2. Add `https://github.com/Kenny3231/ha-homelab-cards` with type **Integration**.
3. Search for **Homelab Cards**, click **Download**, then **restart Home Assistant**.
4. Settings → Devices & services → **Add integration** → **Homelab Cards**, tick the cards you want.
5. Reload your browser (Ctrl+Shift+R). Edit a dashboard → **Add card** → search the card name (e.g. “UniFi Gateway”).

The setup screen groups the cards by category (Network, Virtualization, Storage, Media, Home) with readable names. Everything is ticked by default; change the selection later in *Settings → Devices & services → Homelab Cards → Configure*, then reload the browser.

<p align="center"><img src="docs/img/config-flow.png" width="380" alt="Homelab Cards"></p>

**No resource to declare**: the integration loads the cards by itself, including with YAML-mode dashboards. Change the selection later in the integration options.

Manual install: copy `custom_components/homelab_cards` to `/config/custom_components/` and restart.

## Required integrations

| | |
|---|---|
| [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | built-in |
| [Proxmox VE Custom](https://github.com/dougiteixeira/proxmoxve) | HACS custom integration |
| [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm/) | built-in |
| [Transmission](https://www.home-assistant.io/integrations/transmission/) | built-in |
| [Technitium DNS](https://github.com/Amateur-God/home-assistant-technitiumdns) | HACS custom integration |
| [Android TV Remote](https://www.home-assistant.io/integrations/androidtv_remote/) | built-in |
| [Intex Spa](https://github.com/mathieu-mp/homeassistant-intex-spa) | HACS custom integration |
| [Portainer](https://www.home-assistant.io/integrations/portainer/) | built-in |
| [Battery entities (any integration)](https://www.home-assistant.io/integrations/sensor/#device-class) | built-in |
| [Climate entities (Netatmo, HomeKit, Tado, Zigbee…)](https://www.home-assistant.io/integrations/climate/) | built-in |

“HACS” integrations must be installed first; “built-in” ones ship with Home Assistant.

## Cards

### Network

| Card | Requires | |
|---|---|---|
| `custom:unifi-gateway-card` | [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | UniFi gateway (UCG / UDM / USG): status, clients, uptime, WAN latency, ports and updates. |
| `custom:unifi-switch-card` | [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | UniFi switch: port grid with link speed and status. |
| `custom:unifi-ap-card` | [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | UniFi access points: several APs in one card. |
| `custom:unifi-clients-card` | [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | Connected devices: manual list or auto-discovery filterable by IP range. ⚠️ The IP range filter requires your device_tracker entities to expose an IP attribute (configurable via auto.ip_attribute). |
| `custom:unifi-wifi-card` | [UniFi Network](https://www.home-assistant.io/integrations/unifi/) | Enable / disable each WiFi network (SSID) and show connected clients. ⚠️ WiFi network switches are only created by the UniFi integration when the matching option is enabled. |
| `custom:dns-status-card` | [Technitium DNS](https://github.com/Amateur-God/home-assistant-technitiumdns) | Technitium DNS status: queries, ad blocking (timed pause) and history sparkline. |

### Virtualization

| Card | Requires | |
|---|---|---|
| `custom:proxmox-node-card` | [Proxmox VE Custom](https://github.com/dougiteixeira/proxmoxve) | PVE node: CPU, memory, disk, swap and actions (start/stop all, reboot, shutdown). |
| `custom:proxmox-guests-card` | [Proxmox VE Custom](https://github.com/dougiteixeira/proxmoxve) | VMs (QEMU) and containers (LXC) with contextual start / shutdown / force stop / reboot buttons. |
| `custom:proxmox-storage-card` | [Proxmox VE Custom](https://github.com/dougiteixeira/proxmoxve) | Proxmox storage volumes: usage and status. |
| `custom:proxmox-disks-card` | [Proxmox VE Custom](https://github.com/dougiteixeira/proxmoxve) | Physical disks: S.M.A.R.T. health, temperature and SSD wear. ⚠️ SSD wearout is ambiguous depending on firmware: set wearout_mode per disk (used = wear, remaining = life left). |

### Storage

| Card | Requires | |
|---|---|---|
| `custom:synology-nas-card` | [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm/) | DSM system: CPU, memory, load, throughput, update and actions (reboot / shutdown). |
| `custom:synology-volumes-card` | [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm/) | DSM volumes: used space and status. |
| `custom:synology-drives-card` | [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm/) | DSM drives: status, temperature and S.M.A.R.T. alarms (bad sectors, remaining life). |

### Media & downloads

| Card | Requires | |
|---|---|---|
| `custom:transmission-status-card` | [Transmission](https://www.home-assistant.io/integrations/transmission/) | Transmission client: speeds, active torrents, turtle mode, detailed torrent list. ⚠️ Reads the torrent_info attribute of the *_torrents sensors. power_entity is required. |
| `custom:perso-remote-card` | [Android TV Remote](https://www.home-assistant.io/integrations/androidtv_remote/) | “Physical” remote: circular D-pad, embossed keys, volume through a media_player. |
| `custom:perso-apps-card` | [Android TV Remote](https://www.home-assistant.io/integrations/androidtv_remote/) | App launcher grid for a remote entity (Android TV / Shield). ⚠️ Put your logos in /config/www/apps/ (e.g. netflix.webp); they are not bundled. |

### Home

| Card | Requires | |
|---|---|---|
| `custom:intex-spa-card` | [Intex Spa](https://github.com/mathieu-mp/homeassistant-intex-spa) | Intex spa: temperature, heating, filtration, bubbles, jets, bubble and steam animations. |
| `custom:battery-inventory-card` | [Battery entities (any integration)](https://www.home-assistant.io/integrations/sensor/#device-class) | Batteries grouped by battery type (CR2032, AA, 2xAAA…): levels, alert thresholds, sorting and a “to buy” summary. ⚠️ Works without configuration: every detected battery entity is shown, then sort them into types from the editor. |
| `custom:thermostat-control-card` | [Climate entities (Netatmo, HomeKit, Tado, Zigbee…)](https://www.home-assistant.io/integrations/climate/) | Thermostat: temperature gauge, −/+ setpoint, modes, presets, humidity, active schedule and built-in history. ⚠️ Works with any climate entity; a fallback entity can take over when the main one is unavailable. |
| `custom:valve-control-card` | [Climate entities (Netatmo, HomeKit, Tado, Zigbee…)](https://www.home-assistant.io/integrations/climate/) | Thermostatic radiator valve: temperature gauge, opening / heating demand, −/+ setpoint, presets, battery, room valves and built-in history. ⚠️ Works with any climate entity; the opening is read from an attribute (heating_power_request by default, configurable via power_attribute). |

### Containers

| Card | Requires | |
|---|---|---|
| `custom:portainer-containers-card` | [Portainer](https://www.home-assistant.io/integrations/portainer/) | Docker containers: state, health, CPU, memory, uptime, image updates, search, filters, sorting, grouping by stack and actions (start, stop, restart, pause, kill, recreate). ⚠️ Auto-discovers every container; narrow it down by endpoint or stack in the editor. Some sensors (CPU, memory) may be disabled by default in the integration. |
| `custom:portainer-stacks-card` | [Portainer](https://www.home-assistant.io/integrations/portainer/) | Portainer stacks: type, container count, start / stop, update (redeploy) and container summary. |
| `custom:portainer-endpoint-card` | [Portainer](https://www.home-assistant.io/integrations/portainer/) | Docker endpoint: version, OS, architecture, CPU / memory, container counters, images, disk usage and prunes (images, volumes, build cache, networks). |

## Example

```yaml
type: custom:unifi-gateway-card
title: Gateway
```

Every card has a visual editor: use it to pick your entities.

## Contributing

Issues and pull requests are welcome. Cards live in `custom_components/homelab_cards/cards/<category>/` (picked up automatically); run `npm run check` then `npm run docs` for the READMEs.

## License

MIT
